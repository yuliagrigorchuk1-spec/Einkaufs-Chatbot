# Zusammenhänge der Workflows

Der Einkaufs-Chatbot besteht aus **neun n8n-Workflows**: dem Hauptworkflow und acht Hilfsworkflows. Diese Seite zeigt die Zusammenhänge **in fünf kleinen Schritten**. Jede Grafik beantwortet eine Frage. Den Ablauf jedes einzelnen Workflows zeigt die Seite in der Tabelle am Ende.

## 1. Überblick: Schichten, Workflows und Tabellen

![Architektur in Schichten](Architektur-Schichten.png)

Die Grafik zeigt vier Schichten: Oberfläche, n8n-Workflows, Daten und KI-Dienste. Bei jedem Workflow steht, **in welche Tabelle er schreibt** (orange), bei jeder Tabelle, **wer in sie schreibt**. Das Dashboard liest alle fünf Tabellen des Chatbots. Qdrant ist keine Tabelle, sondern die Vektordatenbank für die Datenblätter.

## 2. Anmeldung und Sicherheit: Wer prüft den Nutzer?

Der Nutzer meldet sich einmal an (Login) und bekommt ein Token, das er bei jedem weiteren Zugriff mitschickt. Danach prüft der Workflow **Auth-Prüfung** bei jedem Zugriff Token, Konto und Rolle.

```mermaid
---
title: "Anmeldung und Token-Prüfung"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  N[Nutzer im Chat] -->|1 anmelden| L[Login]
  N -->|2 Frage| HW[Hauptworkflow]
  N -->|2 Daumen| FB[Feedback]
  N -->|2 Zahlen| DA[Dashboard]
  HW --> A[Auth-Prüfung]
  FB --> A
  DA --> A
  A -->|ok oder Fehler| R[Weiter oder 401]
  classDef s fill:#DCE6F7,stroke:#233F6B,stroke-width:3px;
  class A s
```

## 3. Eine Frage im Chat: Was passiert nach der Anmeldung?

```mermaid
---
title: "Eine Frage im Chat"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
sequenceDiagram
  actor N as Nutzer
  participant H as Hauptworkflow
  participant A as Auth-Prüfung
  participant S as SAP-Mock
  participant Q as Qdrant
  participant K as Kosten-Analyse
  N->>H: Frage + Token
  H->>A: Token prüfen
  A-->>H: ok
  H->>S: Bestellung lesen
  S-->>H: Liefertermin
  H->>Q: Datenblatt suchen
  Q-->>H: Textstelle mit Quelle
  H-->>N: Antwort mit Quelle
  H-)K: Kosten buchen (ohne Warten)
```

Qdrant wird vorher mit dem Workflow **Qdrant** gefüllt (Datenblätter hochladen). Der **SAP-Mock** ist nur ein lesender Server mit Testdaten.

## 4. Zahlen und Tests: Woher kommt das Dashboard?

Das Dashboard rechnet nichts selbst. Es liest nur Tabellen, die andere Workflows füllen.

```mermaid
---
title: "Wer füllt die Tabellen, die das Dashboard zeigt"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart LR
  HW[Hauptworkflow] -->|jede Anfrage| LS[(Logging Sheet)]
  FB[Feedback] -->|Daumen| LS
  KO[Kosten-Analyse] --> K[(Kosten)]
  KO --> KL[(Kosten Läufe)]
  TE[Workflow Testen] --> TR[(Testergebnisse)]
  LS --> DA[Dashboard]
  K --> DA
  KL --> DA
  TR --> DA
  DA --> B[Dashboard-Seite<br/>im Browser]
```

## 5. Workflow Testen: Wie wird alles geprüft?

Der Workflow **Workflow Testen** meldet sich als Testbenutzer an und stellt dem Hauptworkflow 22 Testfragen, genau wie ein Nutzer im Chat. Er startet per Aufruf oder automatisch jeden Montag um 06:00 Uhr.

```mermaid
---
title: "Workflow Testen"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  TE[Workflow Testen] -->|1 Test-Login| L[Login]
  L -->|Token| TE
  TE -->|2 22 Fragen| HW[Hauptworkflow]
  HW -->|Antwort + Log| LS[(Logging Sheet)]
  TE -->|3 Log lesen| LS
  TE -->|4 Ergebnis| TR[(Testergebnisse)]
  TR --> DA[Dashboard zeigt bestanden / nicht bestanden]
```

## Wer ruft wen auf (Tabelle)

| Von | Nach | Art | Wofür |
|---|---|---|---|
| Chat-Oberfläche | Login | Webhook POST `/einkaufs-login` | Anmeldung, Token holen |
| Chat-Oberfläche | Hauptworkflow | Webhook POST, Token im Header | Frage stellen |
| Chat-Oberfläche | Feedback | Webhook POST `/einkauf-feedback` | Daumen hoch/runter |
| Dashboard-Seite | Dashboard | Webhook GET `/einkaufs-dashboard` und `-daten` | Seite und Zahlen laden |
| Hauptworkflow, Feedback, Dashboard | Auth-Prüfung | Execute Workflow (wartet) | Token, Konto, Rolle prüfen |
| Hauptworkflow | Kosten-Analyse | Execute Workflow (wartet nicht) | Kosten des Laufs buchen |
| Hauptworkflow | SAP-Mock | MCP-Client auf `/mcp/sap-orders-mock` | Bestellungen lesen |
| Hauptworkflow | Qdrant | Vector-Store-Werkzeug | Datenblätter durchsuchen |
| Workflow Qdrant | Qdrant | Vector Store, HTTP | Datenblätter laden und löschen |
| Workflow Testen | Login, Hauptworkflow | HTTP-Anfragen | Testbenutzer anmelden, 22 Fragen stellen |

## Wer liest oder schreibt welche Tabelle

| Tabelle | Schreibt | Liest |
|---|---|---|
| Benutzer | Login (Fehlversuche, Sperre) | Login, Auth-Prüfung, Dashboard (nur Name und Rolle), Workflow Testen |
| Logging Sheet | Hauptworkflow, Auth-Prüfung, Login, Feedback | Dashboard, Workflow Testen |
| Testergebnisse | Workflow Testen | Dashboard |
| Kosten | Kosten-Analyse (eine Zeile je Tag) | Kosten-Analyse, Dashboard |
| Kosten Läufe | Kosten-Analyse (eine Zeile je Lauf) | Dashboard |
| Bestellungen (Testdaten) | – | SAP-Mock |

## Die Ablaufdiagramme der einzelnen Workflows

| Workflow | Seite | Datei im Repository |
|---|---|---|
| Hauptworkflow Einkaufs-Chatbot | [README](../../README.md#architektur) | `workflows/Hauptworkflow Einkaufs-Chatbot.json` |
| Login | [01-Login.md](01-Login.md) | `workflows/Hilfsworkflow Login.json` |
| Auth-Prüfung | [02-Auth-Pruefung.md](02-Auth-Pruefung.md) | `workflows/Hilfsworkflow Auth-Pruefung.json` |
| Feedback | [03-Feedback.md](03-Feedback.md) | `workflows/Hilfsworkflow Feedback.json` |
| Dashboard | [04-Dashboard.md](04-Dashboard.md) | `workflows/Hilfsworkflow Dashboard.json` |
| Kosten-Analyse | [05-Kosten-Analyse.md](05-Kosten-Analyse.md) | `workflows/Hilfsworkflow Kosten-Analyse.json` |
| Qdrant | [06-Qdrant.md](06-Qdrant.md) | `workflows/Hilfsworkflow Qdrant.json` |
| SAP-Mock | [07-SAP-Mock.md](07-SAP-Mock.md) | `workflows/Hilfsworkflow SAP-Mock.json` |
| Workflow Testen | [08-Workflow-Testen.md](08-Workflow-Testen.md) | `workflows/Hilfsworkflow Workflow Testen.json` |
