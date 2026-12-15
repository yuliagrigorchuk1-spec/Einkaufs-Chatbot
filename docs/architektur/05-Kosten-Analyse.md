# Kosten-Analyse (Sub-Workflow)

**Datei:** `workflows/Hilfsworkflow Kosten-Analyse.json`  
**Auslöser:** Aufruf durch den Hauptworkflow am Ende jedes Laufs (Execute Workflow, ohne zu warten).  
**Aufgabe:** Berechnet die Modellkosten eines Chat-Laufs und bucht sie.

```mermaid
---
title: "Workflow: Kosten-Analyse (Sub-Workflow)"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  HW[Hauptworkflow<br/>nach jedem Lauf] --> S[Start<br/>executionId]
  S --> WA[Warten 15 s]
  WA --> LH[Lauf holen<br/>n8n-API]
  LH --> KB[Kosten berechnen<br/>Tokens je Modell]
  KB --> LS[(Kosten Läufe<br/>Lauf speichern)]
  KB --> TS[(Kosten<br/>Tageszeile suchen)]
  TS --> TZ[Kosten addieren]
  TZ --> TP[(Kosten<br/>Tageszeile speichern)]
```

| | |
|---|---|
| **Liest** | Ausführungsdaten des Chat-Laufs (n8n-API), Tabelle Kosten |
| **Schreibt** | Tabelle Kosten (eine Zeile je Tag), Tabelle Kosten Läufe (eine Zeile je Lauf) |
| **Wird gelesen von** | Dashboard |

- Die Wartezeit von 15 Sekunden ist nötig, weil die Daten eines Laufs erst nach seinem Ende lesbar sind. Ein manueller Aufruf ist nicht mehr nötig.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
