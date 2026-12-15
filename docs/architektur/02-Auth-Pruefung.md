# Auth-Prüfung (Sub-Workflow)

**Datei:** `workflows/Hilfsworkflow Auth-Pruefung.json`  
**Auslöser:** Aufruf durch Hauptworkflow, Feedback und Dashboard (Execute Workflow).  
**Aufgabe:** Prüft Token, Konto und Rolle, bevor eine Anfrage bearbeitet wird.

```mermaid
---
title: "Workflow: Auth-Prüfung (Sub-Workflow)"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  S[Start<br/>Token, Rollen, Bereich] --> TL[Token lesen]
  TL --> TP[Token prüfen<br/>Signatur + Ablauf]
  TP --> BH[(Benutzer holen)]
  BH --> EN[Entscheiden<br/>Konto aktiv, Version, Rolle]
  EN --> ER{Erlaubt?}
  ER -->|ja| OK[Ergebnis ok]
  ER -->|nein| FL[(Logging Sheet<br/>Abgewiesen)]
  FL --> EF[Ergebnis Fehler]
```

| | |
|---|---|
| **Liest** | Tabelle Benutzer |
| **Schreibt** | Logging Sheet (nur bei Ablehnung) |
| **Wird aufgerufen von** | Hauptworkflow (Bereich Chat), Feedback, Dashboard (Bereich Statistik) |

- Der Aufrufer bekommt „ok ja/nein“ mit Grund und zeigt dem Nutzer nur den Fehler 401, nie den Grund.
- Abgelehnt wird bei: kein Token, abgelaufen oder manipuliert, Konto unbekannt oder deaktiviert, Token widerrufen (Token-Version) oder Rolle nicht erlaubt.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
