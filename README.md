# KleinBusiness AI

## Worum es geht
KleinBusiness AI ist ein digitales Büro für Selbstständige und kleine Unternehmen in Deutschland. Die App ist für das Handy gebaut. Sie hilft bei Aufgaben, Kunden, Textvorlagen und mit einem KI-Assistenten. Alle Texte in der App sind auf Deutsch, mit "du".

## Regeln für jede KI, die hier mitarbeitet
1. Lies zuerst diese Datei ganz.
2. Die gesamte App steckt in einer einzigen Datei: `index.html`. Es gibt kein Build-System und keine Abhängigkeiten.
3. Ändere nur diese eine Datei. Lege keine neuen Dateien oder neue Versionen der App an.
4. Gib immer die komplette, lauffähige `index.html` zurück, nicht nur Ausschnitte.
5. Schreibe am Ende eine Zeile für das Änderungsprotokoll unten.
6. Halte den Stil bei: ruhiges Grün, einfache Sprache, große Tippflächen fürs Handy, Hell- und Dunkelmodus.
7. Baue nichts um, was funktioniert, ohne dass es ausdrücklich verlangt wird.

## Aufbau der App
- **Übersicht:** Zahl der heute fälligen Aufgaben, die nächsten Aufgaben, Schnellzugang zur KI-Tagesplanung, Testbereich mit Feedback-Vorlage.
- **Aufgaben:** anlegen mit Fälligkeitsdatum, abhaken, löschen. Überfällige werden markiert.
- **Assistent:** Textfeld, Frage an die KI, Antwort kopieren. Die Funktion hängt an der Schnittstelle `claude.use("sample")` der Claude-Umgebung. Außerhalb davon sind Assistent und KI-Tagesplanung ausgeblendet. Wer die App woanders hostet, muss diesen Teil durch einen eigenen KI-Aufruf ersetzen.
- **Kunden:** Kunden mit Notiz speichern, Textvorlagen (Angebot, Nachfassen, Zahlungserinnerung) füllen und kopieren.
- **Daten:** Alles liegt im `localStorage` des Browsers unter dem Schlüssel `kb`. Es gibt keinen Server und kein Konto.

## Was als Nächstes ansteht
- Daten exportieren und importieren, damit nichts verloren geht
- Kunden mit Aufgaben verknüpfen
- Eigene Textvorlagen anlegen und bearbeiten
- Einfache Rechnungs- und Angebotsvorlage zum Drucken
- Impressum und Datenschutzhinweis
- Installierbar machen (PWA)
- Einladungslink und Feedback-Formular für Tester

## Änderungsprotokoll
- 2026-12-22: Erste Version mit Übersicht, Aufgaben, Assistent, Kunden und Testbereich (Claude)
- 2026-12-22: KI-Funktionen außerhalb von Claude ausgeblendet, Datumsfeld beschriftet (Claude)
