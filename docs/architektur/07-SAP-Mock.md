# SAP-Mock (MCP-Server)

**Datei:** `workflows/Hilfsworkflow SAP-Mock.json`  
**Auslöser:** MCP-Trigger `/mcp/sap-orders-mock`, aufgerufen vom SAP-MCP-Client im Hauptworkflow.  
**Aufgabe:** Stellt dem Chatbot Bestellungen als lesendes Werkzeug bereit. Das Backend ist eine Data Table, kein echtes SAP.

```mermaid
---
title: "Workflow: SAP-Mock (MCP-Server)"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  AG[Hauptworkflow<br/>Agent Bestellung + Datenblatt] -->|MCP| TR[MCP-Server<br/>sap-orders-mock]
  TR --> T1[Werkzeug 1<br/>Bestellung per Artikelnummer<br/>HG-XXXX]
  TR --> T2[Werkzeug 2<br/>Suche nach Produktname<br/>max. 10 Treffer]
  T1 --> D[(Data Table<br/>Bestellungen)]
  T2 --> D
```

| | |
|---|---|
| **Liest** | Data Table mit den Bestellungen (Testdaten) |
| **Schreibt** | nichts, der Zugriff ist rein lesend |
| **Wird aufgerufen von** | Hauptworkflow über den MCP-Client |

- Jede Bestellung hat Produktname, Artikelnummer, Menge in Stück und Liefertermin. Ein leeres Ergebnis bedeutet: keine Bestellung gefunden.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
