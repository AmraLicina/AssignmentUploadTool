# Assignment Upload Tool

Ein klickbarer Prototyp für eine Abgabeplattform an Hochschulen, entstanden im Rahmen eines Kurses zu **Mensch-Computer-Interaktion (HCI)**. Studierende geben Aufgaben ab und sehen ihre Ergebnisse, Tutor:innen bewerten die Abgaben. Ein Katzen-Assistent unterstützt Studierende bei der Bedienung.

![Login](Screenshots/login.png)

## Hintergrund

Das Projekt ist ein reiner **Frontend-Prototyp** ohne Backend. Schwerpunkt war die Gestaltung der Benutzeroberfläche und der Nutzerführung: Wie finden sich Studierende und Tutor:innen schnell zurecht, und wie lässt sich eine Abgabeplattform freundlicher und verständlicher gestalten?

## Features

- **Rollenbasierter Login:** Anmeldung als Student:in oder Tutor:in
- **Studierende:** Aufgaben abgeben, vergangene Abgaben ansehen, erreichte Punktzahl und Korrektur einsehen
- **Tutor:innen:** Abgaben ansehen und bewerten
- **Katzen-Assistent:** Hilfspartner mit Schnellaktionen, z. B. Punktestand abfragen, zurück zur letzten Seite, ausloggen, aufmunternde Worte
- **Übersichtliche Abgabenliste:** Tabelle mit Dateiname, Punktzahl und Download der Korrektur

## Screenshots

| Login | Vergangene Abgaben mit Assistent |
|---|---|
| ![Login](Screenshots/login.png) | ![Abgaben](Screenshots/previous_assignments.png) |

## Ausprobieren

1. Repository herunterladen oder klonen:
   ```bash
   git clone https://github.com/AmraLicina/AssignmentUploadTool.git
   ```
2. `index.html` im Browser öffnen (kein Server nötig).

Da es kein Backend gibt, sind alle Daten und Benutzer **Beispieldaten**. Die Anmeldung dient nur zur Demonstration der Abläufe.

## Technik

- HTML, CSS, JavaScript
- Kein Backend, keine Datenbank, alle Inhalte sind statisch bzw. simuliert

## HCI-Aspekte

- **Rollenbasierte Oberflächen:** Jede Nutzergruppe sieht nur, was sie braucht
- **Hilfe im Kontext:** Der Assistent ist auf jeder Seite erreichbar und bietet häufige Aktionen als Schnellauswahl
- **Klare, reduzierte Gestaltung:** Ruhige Farbpalette, gut lesbare Tabellen, eindeutige Buttons
- **Emotionale Gestaltung:** Der Katzen-Assistent macht die Plattform zugänglicher und motiviert mit aufmunternden Nachrichten

## Mein Beitrag

Entstanden in einer Gruppe mit drei weiteren Personen. Alle waren an Konzeption und Gestaltung der UI/UX beteiligt. Mein Anteil: Login-Seite, Previous-Assignments-Seite, Grafiken, Farbpalette.

## Team

- [Amra Licina]
- [Matthias Ehmann]
- [Elisa Hoyer]
- [Sinem Öztürk]

*Grafiken: Amra Licina*
