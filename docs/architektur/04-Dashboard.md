# Dashboard

**Datei:** `workflows/Hilfsworkflow Dashboard.json`  
**Auslöser:** zwei Webhooks (GET): die Seite `/einkaufs-dashboard` und die Daten `/einkaufs-dashboard-daten`.  
**Aufgabe:** Liefert eine Seite mit zwei Teilen aus: **Evaluierung** (Testergebnisse) und **Dashboard** (Betrieb: Nutzung, Dauer, Fehler, Kosten).

## Ablauf

```mermaid
---
title: "Workflow: Dashboard"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  B[Browser öffnet die Seite] --> S[Seite ausliefern<br/>ohne Anmeldung]
  S --> D[Seite holt die Zahlen<br/>mit Token]
  D --> AP[Auth-Prüfung]
  AP --> AO{Auth ok?}
  AO -->|nein| A401[Antwort 401]
  AO -->|ja| Z[Daten zusammenstellen<br/>ein JSON]
  Z --> A[Daten ausliefern]
```

## Welche Daten erscheinen wo?

```mermaid
---
title: "Dashboard: Daten und Anzeige"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart LR
  TE[(Testergebnisse)] --> EV
  LO[(Logging Sheet)] --> DB
  KO[(Kosten)] --> DB
  KL[(Kosten Läufe)] --> DB
  BE[(Benutzer<br/>nur Name und Rolle)] --> DB
  subgraph EV[Evaluierung: Abschnitte 1 bis 6]
    E1[Gesamtergebnis und<br/>Verlauf der Testläufe]
    E2[Konfusionsmatrix]
    E3[Präzision, Recall, F1]
    E4[Sicherheitssicht]
    E5[Alle Tests im Detail]
    E6[Befunde]
  end
  subgraph DB[Dashboard Betrieb: Abschnitte 7 bis 10]
    D1[Nutzung: wer fragt wann]
    D2[Dauer der Anfragen]
    D3[Fehler-Ranking]
    D4[Kosten der KI-Nutzung]
  end
```

Die Seite beginnt mit **Abschnitt 0 „Aufbau: der Weg einer Frage“**. Er erklärt die Stufen und zeigt keine Messdaten.

## Evaluierung (Tests)

Die Testdaten bekommt nur die Rolle **admin**. Alle anderen Rollen sehen diesen Teil ohne Daten.

| Abschnitt | Was wird gezeigt | Datenquelle |
|---|---|---|
| 1 Gesamtergebnis | bestanden/nicht bestanden, Verlauf der Testläufe | Testergebnisse |
| 2 Konfusionsmatrix | Soll gegen Ist je Stufe | Testergebnisse |
| 3 Präzision, Recall, F1 | Güte je Stufe | Testergebnisse |
| 4 Sicherheitssicht | Angriff oder normale Frage: blockiert oder durchgelassen, Schwere der Fehler | Testergebnisse |
| 5 Alle Tests im Detail | jeder der 22 Tests einzeln | Testergebnisse |
| 6 Befunde | Auffälligkeiten aus den Tests | Testergebnisse |

## Dashboard (Betrieb)

Einstellbar: Zeitraum (7, 30, 90 Tage, alles) und ob Testfragen in der Nutzung mitzählen.

| Abschnitt | Was wird gezeigt | Datenquelle |
|---|---|---|
| 7 Nutzung | Anfragen pro Tag, Nutzung nach Benutzer und Rolle | Logging Sheet, Benutzer (Name, Rolle) |
| 8 Dauer | Antwortzeit pro Tag, Verteilung, Dauer je Stufe | Logging Sheet |
| 9 Fehler | Fehler pro Tag nach Stufe, häufigste Fehlermeldungen | Logging Sheet |
| 10 Kosten | Kosten pro Tag in Euro, Kosten je Baustein | Kosten, Kosten Läufe |

| | |
|---|---|
| **Liest** | Testergebnisse, Logging Sheet, Kosten, Kosten Läufe, Benutzer (nur Name und Rolle, nie das Passwort) |
| **Schreibt** | nichts |
| **Ruft auf** | Auth-Prüfung (nur für die Daten) |

- Die Seite selbst ist ohne Anmeldung erreichbar, die Zahlen nicht. Die Diagramme entstehen im Browser.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
