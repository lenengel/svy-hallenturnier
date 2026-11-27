# Plan: Seite für die Hallenturniere

## Ziel

Eine eigene kleine Seite, die die Hallenturniere des SV Yspertal bewirbt: Programm, Mannschaften, Plakate und ein Rückblick mit allen Siegern. Neuigkeiten, Spielpläne und Ergebnisse laufen über den WhatsApp-Kanal.

## Stand (27.11.2026)

- Seite für 2027 fertig gebaut: 18. Yspertaler Hallenmasters und 17. Nachwuchs-Hallenturnier, 2., 3. und 6. Jänner 2027.
- Vorschau als Artefakt: https://claude.ai/artifact/7g3VLKTZLPU31KmueR4RrR
- Eigenes Repo `lenengel/svy-hallenturnier` seit 27.11.2026.
- **Adressen:** `turniere.svyspertal.at` (Hauptadresse, steht in `canonical` und `og:url`) und `masters.svyspertal.at`; beide zeigen auf denselben Ordner bei Server-Drome. Nur eine Umgebung, keine Dev-Ansicht.
- **Veröffentlichen:** Push auf `main` lädt per GitHub Action über FTP hoch (siehe `CLAUDE.md`).
- Noch nicht online: Subdomains und FTP-Secrets fehlen.

## Quellen

| Inhalt | Quelle |
|---|---|
| Programm 2027 | Mail von Kurt Einfalt vom 18.11.2026, Mädchentag berichtigt am 27.11.2026 (U12 9:30, U10 12:05, U14 13:15) |
| Mannschaften Hallenmasters 2027 | WhatsApp von Kurt Einfalt vom 27.11.2026 |
| Plakate 2027 | von Lukas Enengel, Vorlagen im Drive-Ordner „Medienordner SV Yspertal“ (`2026_Hallenturnier`, Illustrator-Dateien) |
| Sieger 2008–2014 | News-Export der alten Seite (`20141223_news.txt` im Drive) |
| Sieger 2015–2024 | Berichte und Ergebnislisten auf svyspertal.at (News-Archiv und Downloads) |
| Sieger 2025 und 2026 | nur aus Suchtreffern zu einem NÖN-Bericht („Rene Schaumüller führt SV Yspertal zum Turniersieg“), der Bericht selbst war nicht abrufbar |
| Teilnehmer 2019–2026 | Plakate im Drive, 2024 laut Ergebnisliste |
| Foto Siegerehrung 2025 | Vereins-Drive, Ordner „16. Hallenmasters / Siegerehrung“ |

## Offen

1. Sieger 2025 und 2026 samt Finalergebnis vom Verein bestätigen lassen.
2. Finalergebnis 2018 fehlt, ebenso die Teilnehmerlisten 2010 und 2012.
3. „2021 und 2022 gab es kein Hallenmasters“ ist aus der Zählung geschlossen (13. Auflage 2020, 14. Auflage 2023); bestätigen lassen.
4. Impressum und Datenschutz sind mit den Daten aus dem Rock-im-Tal-Repo ausgefüllt (ZVR 121351863, Obmann Robert Schlager, BH Melk, Hoster Server-Drome). Nachzureichen wie dort: Vereinszweck laut Statuten, Speicherdauer der Protokolle, Vertrag zur Auftragsverarbeitung.
5. Zum Start: beide Subdomains bei Server-Drome auf einen Ordner legen, HTTPS aktivieren, die vier FTP-Secrets auf GitHub eintragen, Action starten, Seite auf Handy und Desktop prüfen. Soll `masters.svyspertal.at` auf die Hauptadresse umleiten, kommt eine Regel in `.htaccess`.
6. Das Siegerfoto 2025 (Schnabl All Star Team) fehlt, weil vorne zwei Kinder zu sehen sind. Mit Einwilligung der Eltern kann es dazu.
7. Nach dem Turnier: Sieger 2027 in die Liste, Fotos ergänzen.

## Jedes Jahr zu tauschen

- Titel, Datum und Auflagen im Kopf (`.hero`), Programm (`#programm`), Mannschaften (`#hallenmasters`).
- Plakate: PDFs in `plakate/`, Vorschaubilder in `img/` (aus dem PDF mit 110 dpi gerendert).
- Siegerliste um das abgelaufene Turnier ergänzen, Bilanz darüber anpassen.
