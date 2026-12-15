# Dashboard

**Datei:** `workflows/Hilfsworkflow Dashboard.json`  
**Auslöser:** Zwei Webhooks (GET): die Seite `/einkaufs-dashboard` und die Daten `/einkaufs-dashboard-daten`.  
**Aufgabe:** Liefert die Statistikseite aus und die Zahlen, die sie anzeigt.

```mermaid
---
title: "Workflow: Dashboard"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  B1[Browser] -->|Seite| W1[Webhook GET<br/>/einkaufs-dashboard]
  W1 --> S[HTML-Seite ausliefern<br/>ohne Anmeldung]
  B2[Dashboard-Seite] -->|Zahlen| W2[Webhook GET<br/>/einkaufs-dashboard-daten]
  W2 --> AP[Auth-Prüfung]
  AP --> AO{Auth ok?}
  AO -->|nein| A401[Antwort 401]
  AO -->|ja| T[(5 Tabellen lesen<br/>Tests, Logging, Kosten,<br/>Läufe, Benutzer)]
  T --> Z[Zu einem JSON<br/>zusammenstellen]
  Z --> A[Daten ausliefern]
```

| | |
|---|---|
| **Liest** | Testergebnisse, Logging Sheet, Kosten, Kosten Läufe, Benutzer (nur Name und Rolle, nie das Passwort) |
| **Schreibt** | nichts |
| **Ruft auf** | Auth-Prüfung (nur für die Daten) |

- Die Seite selbst ist ohne Anmeldung erreichbar, die Zahlen nicht. Die Diagramme entstehen im Browser.
- Aus Benutzer und Logging Sheet zählt die Statistik die Anfragen je Rolle.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
