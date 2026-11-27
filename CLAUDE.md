# Hallenturniere des SV Yspertal

Statische Seite zum Bewerben der Hallenturniere in der Sporthalle Yspertal (Yspertaler Hallenmasters und Nachwuchs-Hallenturnier). Sie ist am 27.11.2026 aus dem Repo `lenengel/svy` (Ordner `hallenturnier/`) hierher umgezogen; gearbeitet wird nur mehr hier.

**Lies zuerst `PLAN.md`.** Dort stehen Stand, Quellen, offene Punkte und was jedes Jahr zu tauschen ist. Halte `PLAN.md` aktuell.

## Leitlinien

- Texte auf Deutsch (österreichisch: Jänner), in Du-Form, ohne Großbuchstaben-Überschriften im Fließtext.
- Keine erfundenen Fakten: Termine, Mannschaften, Sieger und Ergebnisse nur aus den Angaben des Vereins, den Plakaten oder den in `PLAN.md` genannten Quellen. Was nicht belegt ist, weglassen.
- Nur echte Vereinsfotos. Fotos mit Kindern nur mit geklärter Einwilligung der Eltern, Pressefotos (z. B. NÖN) nur mit geklärten Rechten.
- Ein Hauptknopf: „WhatsApp-Kanal abonnieren“.
- Zugangsdaten nie ins Repo oder in einen Chat schreiben.

## Aufbau

- `index.html` – die ganze Seite, CSS im `<style>`-Block. Gestaltung: Variante „Bühne“ der Vereinsseite (Rot `#e0091d`, Gelb `#fcea1b`, Barlow und Barlow Condensed).
- `impressum.html`, `datenschutz.html` – gelb markierte Stellen sind noch auszufüllen.
- `fonts/` – Schriften liegen lokal (SIL Open Font License), keine Dienste Dritter.
- `img/` – Wappen, Jubelgrafik der Plakate (`jubel.jpg`), Fotos, Plakatvorschauen.
- `plakate/` – die Plakate als PDF zum Herunterladen.

## Prüfen

```bash
python3 -m http.server 8000
```

Nach Änderungen in Desktop- und Handybreite ansehen; die Seite darf nicht seitlich scrollen.
