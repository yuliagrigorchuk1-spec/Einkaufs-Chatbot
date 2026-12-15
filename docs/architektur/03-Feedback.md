# Feedback

**Datei:** `workflows/Hilfsworkflow Feedback.json`  
**Auslöser:** Webhook POST `/einkauf-feedback` aus der Chat-Oberfläche.  
**Aufgabe:** Speichert Daumen hoch oder runter zu einer Antwort.

```mermaid
---
title: "Workflow: Feedback"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  C[Chat-Oberfläche<br/>Daumen hoch/runter] --> W[Webhook<br/>POST /einkauf-feedback]
  W --> AE[Auth Eingabe]
  AE --> AP[Auth-Prüfung]
  AP --> AO{Auth ok?}
  AO -->|nein| A401[Antwort 401]
  AO -->|ja| EB[Eintrag prüfen<br/>up oder down]
  EB --> G{Gültig?}
  G -->|nein| A400[Antwort 400]
  G -->|ja| FS[(Logging Sheet<br/>Feedback)]
  FS --> A200[Antwort OK]
```

| | |
|---|---|
| **Schreibt** | Logging Sheet (Zeile mit Quelle „Feedback“, Benutzer und Sitzung) |
| **Ruft auf** | Auth-Prüfung |
| **Wird gelesen von** | Dashboard (Zufriedenheit, Kriterium K7) |

- Nur „up“ oder „down“ wird gespeichert, alles andere ergibt Antwort 400.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
