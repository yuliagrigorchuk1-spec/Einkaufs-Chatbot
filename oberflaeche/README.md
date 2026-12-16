# Chat-Oberfläche und Dashboard

Datei: [`Einkaufs-Chat-v4.html`](Einkaufs-Chat-v4.html)

Eine einzelne HTML-Seite ohne Installation. Sie ist die Oberfläche des Einkaufs-Chatbots und enthält drei Reiter:

| Reiter | Inhalt | Wer sieht ihn |
|---|---|---|
| **Chat** | Fragen an den Chatbot stellen, Antwort mit Quelle, Bewertung per 👍/👎 | alle angemeldeten Nutzer |
| **Statistik** | Dashboard im Betrieb: Nutzung, Antwortzeit, Fehler, Feedback, Sicherheit, Kosten | Rollen `leitung` und `admin` |
| **Evaluation** | Ergebnis der 22 Tests: Gesamtergebnis, Konfusionsmatrix, Präzision/Recall/F1, Befunde | nur Rolle `admin` |

Ein Screenshot der Evaluation: [`../demo/Dashboard-Evaluation-14.12.2026.png`](../demo/Dashboard-Evaluation-14.12.2026.png). Das Demo-Video liegt ebenfalls in [`../demo/`](../demo/).

## Öffnen

1. Datei herunterladen (auf GitHub: **Raw** bzw. **Download raw file**).
2. Mit einem Doppelklick im Browser öffnen.
3. Voraussetzung: n8n läuft lokal unter `http://localhost:5678`, die Workflows aus [`../workflows/`](../workflows/) sind importiert und aktiv (Anleitung im [README](../README.md#import-und-review-in-n8n)).
4. Mit einem Konto aus der n8n-Tabelle „Benutzer“ anmelden. Zugangsdaten stehen nicht im Repository.

Ohne laufendes n8n startet die Seite, zeigt aber keine Antworten und keine Daten.

## Verbindung

- Voreingestellt ist der Chat-Webhook `http://localhost:5678/webhook/cf08901a-516c-4732-9717-916203946a6f`. Die Adresse lässt sich oben unter **Verbindung** (oder bei der Anmeldung unter „Server-Adresse“) ändern.
- Anmeldung und Feedback laufen über `…/webhook/einkaufs-login` und `…/webhook/einkauf-feedback`, die Daten für Statistik und Evaluation über `…/webhook/einkaufs-dashboard-daten`. Diese Adressen werden aus dem Chat-Webhook abgeleitet.
- Jede Anfrage sendet das Anmelde-Token im Header `Authorization`. Passwörter werden nicht gespeichert.
