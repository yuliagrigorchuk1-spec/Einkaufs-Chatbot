# Qdrant: Datenblätter laden und löschen

**Datei:** `workflows/Hilfsworkflow Qdrant.json`  
**Auslöser:** Zwei Formulare: Datenblätter hochladen und Datenblätter zum Löschen auswählen.  
**Aufgabe:** Füllt und pflegt die Vektordatenbank, aus der der Chatbot Datenblätter liest.

```mermaid
---
title: "Workflow: Qdrant: Datenblätter laden und löschen"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  F1[Formular<br/>PDF hochladen] --> DA[Dateien aufteilen]
  DA --> PE[PDF-Text extrahieren]
  PE --> TB[Text bereinigen]
  TB --> VS[Embeddings Gemini<br/>Quelle = Dateiname]
  VS --> Q[(Qdrant<br/>product_datasheets)]
  F2[Formular<br/>Datenblätter löschen] --> DL[Dateiliste bauen]
  DL --> DEL[In Qdrant löschen]
  DEL --> Q
  DEL --> CNT[Rest prüfen<br/>0 = weg]
```

| | |
|---|---|
| **Schreibt** | Qdrant-Collection `product_datasheets` |
| **Wird gelesen von** | Hauptworkflow (Agent Bestellung und Datenblatt, mit Quellenangabe) |
| **Startet** | von Hand über die Formulare |

- Löschen gibt es in drei Varianten: ausgewählte Dateien, alte Einträge ohne Quelle, alles. Ohne Auswahl wird nichts gelöscht.
- Der Dateiname als `metadata.source` ist die Quelle, die der Chatbot in der Antwort nennt.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
