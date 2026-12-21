# Krafttraining – Kurzhantel-Dashboard

Interaktives Trainings-Dashboard für Ganzkörper-Krafttraining zu Hause mit Kurzhanteln (2× 2 kg, 2× 7 kg).
Optimiert für iPad, funktioniert auch auf Laptop und Handy.

## Funktionen
- Kurzinfo zur Bedeutung von Krafttraining im Alter (mit Quellen)
- Mini-Guide zum Trainingsaufbau inkl. Hilfe zur Gewichtswahl und Kombination mit Yoga
- 24 Übungen mit Bild, Anleitung und YouTube-Link (Ziehen, Drücken, Unterkörper, Ganzkörper, Aufwärmen, Abkühlen)
- Konfigurator: Einfach / Mittel / Schwer, 15 oder 30 Minuten, „Neu mischen“
- Workout selbst zusammenstellen, Übungen per Finger oder ▲ ▼ verschieben
- Übersicht, welche Hanteln und welches Zubehör gebraucht werden
- Fortschritt wird lokal im Browser gespeichert (keine Daten werden übertragen)
- Druckversion für A4

## Veröffentlichen mit GitHub Pages
1. Neues Repository auf GitHub anlegen (z. B. `krafttraining`).
2. Alle Dateien aus diesem Ordner hochladen (*Add file → Upload files*), auch `.nojekyll`.
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → *Save*.
4. Nach ca. 1–2 Minuten ist die Seite erreichbar unter `https://<benutzername>.github.io/krafttraining/`.

## Auf dem iPad als App nutzen
Adresse in **Safari** öffnen → *Teilen* → **Zum Home-Bildschirm**.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Dashboard (HTML, CSS, JavaScript in einer Datei) |
| `manifest.webmanifest` | App-Name und Farben für „Zum Home-Bildschirm“ |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App-Icons |
| `.nojekyll` | Sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

## Hinweis
Die Inhalte ersetzen keine medizinische Beratung. Bei Vorerkrankungen, Schmerzen oder nach längerer Trainingspause vor Trainingsbeginn ärztlich abklären.
