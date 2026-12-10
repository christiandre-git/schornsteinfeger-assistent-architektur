# Schornsteinfeger Assistent – Architektur & Entscheidungen

KI-Assistent für Schornsteinfeger: Fragen zu Gesetzen in normalen Worten stellen und eine Antwort bekommen, in der **jede Aussage mit einer geprüften Fundstelle** belegt ist, z. B. „zweimal im Kalenderjahr [Anlage 1 KÜO, Nr. 1.3]“, mit Link zum amtlichen Text.

Live unter [schornsteinfeger.cdsoftware.de](https://schornsteinfeger.cdsoftware.de), als Web-App und für Android und iOS, seit November 2026.

> Der Produktcode ist privat. Dieses Repository beschreibt Architektur, Entscheidungen und Tests und zeigt ausgewählte Ausschnitte.

<!-- Screenshot oder GIF hier einfügen: Frage → Antwort mit Fundstellen → Klick auf Gesetzestext -->

## Das Problem

Ein LLM beantwortet Rechtsfragen flüssig und klingt dabei sicher, **erfindet aber gern Paragraphen**. Für Schornsteinfeger, die auf dieser Grundlage Bescheide schreiben, ist das inakzeptabel. Deshalb gilt: **Die KI schlägt eine Antwort vor, das System prüft sie, der Mensch sieht, was belegt ist.**

## Ablauf einer Frage

```mermaid
flowchart LR
    U[Nutzer: „Wie oft muss eine Pelletheizung gekehrt werden?“] --> A
    A[1. Umschreiben<br/>Alltagssprache → Gesetzessprache<br/>Nachfragen auflösen] --> S
    S[2. Hybride Suche<br/>Vektor + Volltext + §-Direkttreffer] --> L
    L[3. Antwort<br/>LLM antwortet NUR aus den Treffern,<br/>Fundstelle hinter jeder Aussage] --> P
    P[4. Fundstellen prüfen<br/>Steht jede genannte Stelle<br/>wirklich in den Treffern?] --> R
    R[Antwort mit Quellen-Links<br/>+ Warnung bei nicht belegten Stellen]
```

1. **Umschreiben:** „Kaminofen“ steht so in keinem Gesetz, dort heißt es „Einzelraumfeuerungsanlage für feste Brennstoffe“. Ein erster LLM-Aufruf übersetzt die Frage in Gesetzessprache und macht aus Nachfragen („Und bei Gas?“) eigenständige Fragen.
2. **Hybride Suche** in PostgreSQL (siehe unten): 8 Treffer.
3. **Antwort:** Das LLM darf nur die gefundenen Abschnitte verwenden und muss hinter jede Aussage die Fundstelle schreiben. Findet es nichts, sagt es das, statt zu raten.
4. **Fundstellenprüfung:** Jede Fundstelle aus der Antwort wird gegen die tatsächlich gefundenen Abschnitte geprüft. Was nicht belegt ist, zeigt die App als Warnung an.

## Architektur

```mermaid
flowchart TB
    subgraph Client
      W[Web-App / PWA<br/>HTML + JS ohne Build]
      M[Android & iOS<br/>Capacitor]
    end
    subgraph Supabase["Supabase (Frankfurt)"]
      Auth[Auth<br/>Login per E-Mail-Code, nur Einladung]
      EF[Edge Functions · Deno/TypeScript<br/>frage · unterlagen · feedback · konto-loeschen]
      DB[(PostgreSQL + pgvector<br/>Row-Level-Security)]
    end
    LLM[Mistral AI · EU<br/>Chat + Embeddings]
    GH[GitHub Actions<br/>Tests · Deployment · monatlicher Gesetzes-Import]
    W & M --> Auth
    W & M --> EF
    EF --> DB
    EF --> LLM
    GH --> DB
```

## Wichtige Entscheidungen

**1. Fundstellen werden geprüft, nicht nur angefordert.**
Ein Prompt allein („nenne Fundstellen“) verhindert keine Halluzinationen. Deshalb parst der Server alle `[Fundstellen]` aus der Antwort, normalisiert sie (`§1 Abs.4 KÜO` = `§ 1 Abs. 4 KÜO`, Satz- und Nummernangaben werden abgetrennt) und gleicht sie mit den Suchtreffern ab:

```ts
/** Alle [Fundstellen] einer Antwort prüfen. (gekürzt) */
export function pruefeAntwort<T extends Abschnitt>(antwort: string, treffer: T[]) {
  const quellen: T[] = [];
  const nichtBelegt: string[] = [];
  for (const m of antwort.matchAll(/\[([^\]]+)\]/g)) {
    for (const teil of teileEinerKlammer(m[1], bekannte)) {
      const t = finde(teil, treffer);
      if (t) quellen.push(t);           // belegt → Link zum Gesetzestext
      else nichtBelegt.push(kern(teil)); // nicht belegt → Warnung in der App
    }
  }
  return { quellen, nichtBelegt };
}
```
Die Prüfung ist mit Deno-Tests abgedeckt, z. B. Sammelklammern wie `[§ 1 Abs. 4, Anlage 1 KÜO]`, Satz- und Nummernangaben und Landesrecht.

**2. Hybride Suche statt reiner Vektorsuche.**
Reine Vektorsuche hat in Tests die **direkt genannten Paragraphen** („Was steht in § 4 KÜO?“) oft verfehlt, reine Volltextsuche dagegen Alltagsbegriffe wie „Ölheizung“. Deshalb kombiniert eine SQL-Funktion drei Ranglisten per **Reciprocal Rank Fusion**: Vektorähnlichkeit (pgvector, HNSW), deutsche Volltextsuche (`tsvector`) und Direkttreffer auf Paragraphen, die stark gewichtet werden:

```sql
select x.id, sum(x.gewicht / (60 + x.rang)) as score
from (
  select v.id, v.rang, 1.0  as gewicht from vek v      -- Bedeutung
  union all select w.id, w.rang, 1.0  from voll w      -- Stichworte
  union all select d.id, d.rang, 60.0 from direkt d    -- „§ 4 KÜO“ genannt
) x group by x.id
```

**3. Mandantentrennung in der Datenbank, nicht im Code.**
Jeder Betrieb sieht nur seine eigenen Fragen und hochgeladenen Unterlagen sowie das Landesrecht seines Bundeslands. Das erzwingt **Row-Level-Security** in PostgreSQL. Ein Fehler in einer Edge Function kann deshalb keine fremden Daten offenlegen:

```sql
alter policy regelwerk_lesen on public.regelwerk_abschnitte
  using ((select public.mein_betrieb()) is not null
         and (betrieb_id is null or betrieb_id = (select public.mein_betrieb()))
         and (land is null or land = (select public.mein_bundesland())));
```
Weil die Policy viele Zeilen herausfiltert, läuft die HNSW-Suche mit `iterative_scan`, sonst blieben nach dem Filter zu wenige Kandidaten übrig.

**4. Testbarer Ablauf ohne Netz.**
LLM und Suche werden in den Ablauf hereingereicht (`frageBeantworten(frage, ki, suche, verlauf)`). So lässt sich der komplette Ablauf mit Fakes testen, ohne API-Kosten.

**5. Datenschutz und Recht als Architekturvorgabe.**
Hosting in Frankfurt, KI-Anbieter aus der EU (Mistral) mit AV-Vertrag, Konto-Löschung per Edge Function. Als Wissensbasis dienen **nur frei nutzbare amtliche Werke** (§ 5 UrhG): SchfHwG, KÜO, 1. BImSchV, GEG und Landesrecht aller 16 Bundesländer, keine lizenzpflichtigen Normen.

## Qualität & Automatisierung

| Was | Wie |
| --- | --- |
| Fundstellenprüfung, Textzerlegung | Deno-Tests, bei jedem Pull Request |
| Zugriffsregeln (Betrieb A sieht nichts von Betrieb B, Bundesland-Filter, Rollen) | SQL-Tests gegen PostgreSQL 16 + pgvector in GitHub Actions, mit nachgebauten Supabase-Rollen |
| Gebührenrechner (Anlage 3 KÜO) | Node-Tests |
| Gesetzesstand | GitHub Action am 2. jedes Monats: amtliche Texte laden, nur Änderungen übernehmen, bei Änderungen automatisch ein Issue anlegen |
| Mobile Builds | Codemagic (iOS) und GitHub Actions (Android) |

## Vorgehen

Ich habe die Suche mit echten Schornsteinfeger-Fragen getestet und daraus verbessert. In einer Testrunde mit 14 typischen Fragen fiel zum Beispiel auf, dass Alltagsbegriffe wie „Kaminofen“ schlecht gefunden wurden. Daraus entstand Schritt 1, das Umschreiben in Gesetzessprache.

## Tech-Stack

TypeScript (Deno Edge Functions) · JavaScript (Web-App ohne Build) · PostgreSQL + pgvector · Supabase (Auth, Edge Functions) · Mistral AI · Capacitor · GitHub Actions · Codemagic · Python (Import-Werkzeuge)

---

Christian Dreblow · [cdsoftware.de](https://cdsoftware.de) · [GitHub](https://github.com/christiandre-git)
