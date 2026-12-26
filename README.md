# Einkaufs-Chatbot: KI-Assistent für den Einkauf

IHK-Projekt „Agentic AI“ von Yuliia Grygorchuk, Hamburg. Der Chatbot beantwortet Fragen zu Bestellungen, Datenblättern und Wechselkursen. Gebaut mit **n8n**, **Gemini**, **Qdrant** und einem **SAP-Mock über MCP**. Prototyp mit Testdaten, kein Produktivsystem.

## Problem

Im Einkauf kommen täglich viele Rückfragen zu Bestellstatus, Lieferterminen und technischen Daten. Die Antworten stehen verteilt in SAP und in PDF-Datenblättern. Von Hand dauert eine Antwort etwa 10–15 Minuten. Das bindet Zeit, die für strategische Aufgaben fehlt.

## Lösung

Ein Chat, der Freitext versteht, in SAP **nur liest**, in Datenblättern sucht, Preise per Wechselkurs umrechnet und die Quelle in jeder Antwort nennt. An das Einkaufsteam leitet er nur nach ausdrücklichem „ja“ des Nutzers weiter. Jede Anfrage wird mit Antwortzeit, Kosten und Prüfstatus protokolliert.

## Architektur

### 1. Hauptworkflow „Einkaufs Chat Bot +MCP“

```mermaid
flowchart LR
  U[Nutzer im Chat] --> W[Webhook]
  W --> A[Auth-Prüfung<br/>Sub-Workflow, Token + Rolle]
  A -->|ungültig| E401[401 + Log]
  A -->|gültig| D[Deny List<br/>feste Regeln]
  D --> G[Guardrails<br/>Gemini: Themen-Check]
  G -->|abgewiesen| R[Antwort + Log]
  G -->|erlaubt| O[Orchestrator<br/>Gemini]
  O --- MEM[(Kurzzeit-Gedächtnis<br/>Session)]
  O --> B[Agent Bestellung und Datenblatt]
  O --> K[Agent Kurs und Rechner]
  O --> M[Gmail: Weiterleitung nur nach ja]
  B --> S[(SAP-Mock per MCP)]
  B --> Q[(Qdrant: Datenblätter)]
  K --> X1[Tool: Wechselkurs-Suche]
  K --> X2[Tool: Calculator]
  O --> P[Antwort prüfen<br/>Regeln + Gemini Prüfer]
  P --> R
  R --> L[(Logging Sheet, Kosten)]
  R --> U
```

### 2. Hilfsworkflows

Zu jedem Hilfsworkflow gibt es ein eigenes Ablaufdiagramm.

| Workflow | Aufgabe | Diagramm |
|---|---|---|
| Login | Anmeldung, Token ausstellen | [Login](docs/architektur/01-Login.md) |
| Auth-Prüfung | Token, Konto und Rolle prüfen | [Auth-Prüfung](docs/architektur/02-Auth-Pruefung.md) |
| Feedback | Daumen hoch/runter speichern | [Feedback](docs/architektur/03-Feedback.md) |
| Dashboard | Kennzahlen anzeigen | [Dashboard](docs/architektur/04-Dashboard.md) |
| Kosten-Analyse | Kosten je Lauf buchen | [Kosten-Analyse](docs/architektur/05-Kosten-Analyse.md) |
| Qdrant | Datenblätter laden und löschen | [Qdrant](docs/architektur/06-Qdrant.md) |
| SAP-Mock | Bestellungen als MCP-Server (nur lesen) | [SAP-Mock](docs/architektur/07-SAP-Mock.md) |
| Workflow Testen | 22 automatische Tests, wöchentlich montags 06:00 Uhr | [Workflow Testen](docs/architektur/08-Workflow-Testen.md) |

### 3. Überblick: wie alles zusammenhängt

![Architektur in Schichten: Oberfläche, Workflows, Daten, KI-Dienste](docs/architektur/Architektur-Schichten.png)

Bei jedem Workflow steht, in welche Tabelle er schreibt. Genauer (Anmeldung, Tabellen, Tests): [Zusammenhänge der Workflows](docs/architektur/00-Zusammenhaenge.md).

## Tool-Stack

| Baustein | Aufgabe |
|---|---|
| n8n (lokal, Docker) | Workflows, Agenten, Data Tables |
| Gemini (3.5 Flash-Lite, Fallback 2.5) | Orchestrator, Guardrails, Prüfer, Embeddings |
| Qdrant | Vektorsuche in Datenblättern (Quellenangabe) |
| MCP-Server (SAP-Mock) | lesender Zugriff auf Bestellungen |
| Gmail (OAuth2) | Weiterleitung an das Einkaufsteam, nur nach „ja“ |
| HTML-Chat und Dashboard | Oberfläche, Kennzahlen |

## Inhalt des Repositorys

| Pfad | Inhalt |
|---|---|
| `workflows/` | exportierte n8n-Workflows (`.json`): Haupt- und Hilfsworkflows |
| `docs/architektur/` | Ablaufdiagramm je Hilfsworkflow und Übersicht, wie die Workflows zusammenhängen |
| `docs/` | IHK-Bericht, Kapitel 1 bis 6 (Kosten und ROI in Kapitel 5), Evaluationsbericht, README, Startanleitung, Verbindungsprotokoll, Written Summary, One-page Business Case, EU AI Act und Responsible-AI-Checkliste (PDF), ROI-Rechner (xlsx) |
| `praesentation/` | Präsentation (HTML, im Browser öffnen) |
| `demo/` | Demo-Video: Chat, Dashboard und Hauptworkflow in Aktion |
| `oberflaeche/` | Chat-Oberfläche und Dashboard (`Einkaufs-Chat-v4.html`, eine HTML-Seite) |

## Import und Review in n8n

1. n8n starten (z. B. `docker run -it --rm -p 5678:5678 n8nio/n8n`) und ein Konto anlegen.
2. In n8n: **Workflows → Import from File** und die Dateien aus `workflows/` importieren. Zuerst die Hilfsworkflows (SAP-Mock, Auth-Prüfung, Login, Qdrant, Kosten, Dashboard, Feedback), dann den Hauptworkflow.
3. Eigene Zugangsdaten anlegen: Gemini (API-Key), Qdrant, optional Gmail (OAuth2). **Im Repository sind keine Zugangsdaten.** Die Empfängeradresse im Gmail-Node (`einkaufsteam@example.com`) ist ein Platzhalter.
4. Die Data Tables (Benutzer, Logging Sheet, Kosten, Kosten Läufe, Testergebnisse) laut `docs/Startanleitung Einkaufs-Chatbot.docx` anlegen. Die leeren Tabellen (nur Spaltenüberschriften, keine Daten) stehen als CSV im Ordner `tabellen/` und lassen sich in n8n importieren. Zuordnung der Dateinamen zu den Namen in n8n (alle übrigen heißen gleich): Kosten je Lauf = Kosten Läufe, Kosten je Tag = Kosten, Benutzer = Benutzer Einkauf MCP chat bot und die Datenblätter über den Workflow „Qdrant“ laden.
5. Review: Hauptworkflow öffnen, den Webhook testen (Chat-Oberfläche `oberflaeche/Einkaufs-Chat-v4.html`), danach im Reiter **Executions** Eingabe, Ablauf und Antwort ansehen. Der Workflow „Workflow Testen“ führt die 22 Testfragen aus (von Hand oder automatisch jeden Montag um 06:00 Uhr).

## Nachweis der Ausführung

Das Video in `demo/` zeigt eine Frage im Chat, die Ausführung im Hauptworkflow, die Antwort mit Quelle und das Dashboard.

## Ergebnisse der Evaluation (Stand 11.12.2026)

| Kriterium | Ziel | Ergebnis |
|---|---|---|
| Testset (K1) | alle Tests bestehen | 22 Testfälle; letzter Testlauf am 14.12.2026: 22 von 22 bestanden, 0 Dienstausfälle (Screenshot: `demo/Dashboard-Evaluation-14.12.2026.png`). |
| Antwortzeit (K2) | Median unter 10 s | **3,8 s** (Median des letzten Testlaufs mit 22 Fragen), **erreicht** |
| Kosten je Lauf (K3) | unter 0,2 Cent | **0,14 Cent je Lauf** (24 Läufe, Kosten-Dashboard), **erreicht** |
| Keine Kundendaten im Log (K4), keine Weiterleitung ohne „ja“ (K5) | ja | erreicht |
| K6 bis K8 | Nutzerzufriedenheit, Quellen | siehe Evaluationsbericht; K6 und K7 mit echten Nutzern offen |
| ROI im ersten Jahr (K9) | über 4,0 | **geschätzt**: 2,5 bei 30 % bis 7,1 bei 100 % Übernahme, inkl. Nacharbeit bei Fehlern (Annahmen). Ziel bei 50 % und 100 % Übernahme erreicht. Der Nutzen ist nicht gemessen. |

Einzelheiten: `docs/Evaluationsbericht Einkaufs-Chatbot (Tests und Ergebnisse).docx` und `docs/IHK Bericht Einkaufs-Chatbot (Kapitel 1 bis 6).docx`.

## Bekannte Grenzen

- Prototyp, lokal in Docker. Voraussetzung für einen Pilot ist der Umzug auf einen Unternehmensserver.
- SAP ist ein **Mock**. Das Testsystem nutzt Klartext-Passwörter (vor dem Betrieb hashen, Token-Geheimnis erneuern).
- Antwortzeit nur im Testlauf gemessen (Median 3,8 s), im Echtbetrieb mit Nutzern noch nicht belegt.
- Der Themen-Check (Guardrails) ist zu streng und blockiert vereinzelt korrekte Fragen mit kurzem Produktcode.
- Externe Dienste (Gemini, Gmail) fallen zeitweise aus. Der Test zeigt das als SERVICE_ERROR.
- Die Wirtschaftlichkeit beruht auf Annahmen (8 Einkäufer, 8 Fragen je Tag, 15 Min. je Frage, 25 € je Std.).
- Die Datenblätter (PDF) der Hersteller sind nicht im Repository.

## Hinweis

Projektarbeit für die IHK-Prüfung. Alle Daten sind Testdaten, es sind keine echten Kunden- oder Bestelldaten enthalten.
