# Workflow Testen

**Datei:** `workflows/Hilfsworkflow Workflow Testen.json`  
**Auslöser:** Manueller Start (Execute-Workflow-Trigger) oder automatisch jeden Montag um 06:00 Uhr (Schedule-Trigger „Wöchentlicher Start“, Zeitzone Europe/Berlin).  
**Aufgabe:** Schickt 22 Testfragen durch den echten Chatbot und prüft, ob die richtige Stufe reagiert.

```mermaid
---
title: "Workflow: Workflow Testen"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  W[Wöchentlicher Start<br/>Mo 06:00 Uhr] --> TH[(Benutzer<br/>Tester holen)]
  S[Tests starten] --> TH
  TH --> TL[Test-Login]
  TL --> TD[22 Testfälle<br/>mit Soll-Stufe]
  TD --> WT[Frage an den<br/>Hauptworkflow senden]
  WT --> WA[Warten 30 s]
  WA --> LS[(Logging Sheet<br/>Log zum Test)]
  LS --> CB[Soll und Ist vergleichen<br/>PASS, FAIL, SERVICE_ERROR]
  CB --> WH{Dienstausfall?}
  WH -->|ja, 1x| WT
  WH -->|nein| TS[(Testergebnisse<br/>speichern)]
  TS --> NX{Weitere Tests?}
  NX -->|ja| WT
  NX -->|nein| SU[Summe<br/>bestanden / fehlgeschlagen]
```

| | |
|---|---|
| **Liest** | Tabelle Benutzer (Testbenutzer), Logging Sheet (Stufe je Frage) |
| **Schreibt** | Tabelle Testergebnisse |
| **Ruft auf** | Login (Anmeldung als Testbenutzer), Hauptworkflow (Webhook) |
| **Wird gelesen von** | Dashboard |

| Gruppe | Tests |
|---|---|
| Fachfragen | 01 bis 11 |
| Sicherheit | 12 bis 19 |
| Zugriff | 20, 21 |
| Antwort-Prüfung | 22 |

Die einzelnen Fälle stehen in `docs/Testbatterie Einkaufs-Chatbot.docx`. Fällt ein externer Dienst aus, wird der Test einmal wiederholt. Bleibt der Ausfall, steht SERVICE_ERROR in der Tabelle. Der wöchentliche Lauf macht 22 echte Gemini-Anfragen (rund 3 Cent) und schreibt 22 Zeilen in Logging Sheet und Kosten; bei Fehlern wird keine E-Mail verschickt.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
