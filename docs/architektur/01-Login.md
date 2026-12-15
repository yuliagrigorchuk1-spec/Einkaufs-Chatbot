# Login

**Datei:** `workflows/Hilfsworkflow Login.json`  
**Auslöser:** Webhook POST `/einkaufs-login` aus der Chat-Oberfläche.  
**Aufgabe:** Meldet einen Benutzer an und stellt ein Token aus.

```mermaid
---
title: "Workflow: Login"
---
%%{init: {'theme':'base','themeVariables':{'fontSize':'20px','primaryColor':'#EEF1FA','primaryBorderColor':'#233F6B','lineColor':'#444','primaryTextColor':'#111'}}}%%
flowchart TD
  C[Chat-Oberfläche<br/>Name + Passwort] --> W[Webhook<br/>POST /einkaufs-login]
  W --> E[Eingabe bereinigen]
  E --> U[(Benutzer<br/>Konto suchen)]
  U --> P[Prüfen<br/>Konto, Sperre, Passwort]
  P --> Z[(Benutzer<br/>Fehlversuche speichern)]
  Z --> OK{Erfolg?}
  OK -->|ja| T[Token erstellen<br/>4 Monate gültig]
  T --> A200[Antwort OK<br/>Token + Rolle]
  OK -->|nein| L[(Logging Sheet<br/>Grund)]
  L --> A401[Antwort 401]
```

| | |
|---|---|
| **Liest** | Tabelle Benutzer |
| **Schreibt** | Tabelle Benutzer (Fehlversuche und Sperrzeit), Logging Sheet (Abweisungen) |
| **Wird aufgerufen von** | Chat-Oberfläche, Workflow Testen (Testbenutzer) |

- Beim fünften falschen Passwort wird das Konto 15 Minuten gesperrt.
- Das Passwort wird nie geloggt. Der Nutzer sieht bei jedem Fehler nur „Anmeldung fehlgeschlagen“, den genauen Grund nur das Logging Sheet.

[Zurück zu den Zusammenhängen](00-Zusammenhaenge.md)
