# Plan: Seite für die Hallenturniere

## Ziel

Eine eigene kleine Seite, die die Hallenturniere des SV Yspertal bewirbt: Programm, Mannschaften, Plakate und ein Rückblick mit allen Siegern. Neuigkeiten, Spielpläne und Ergebnisse laufen über den WhatsApp-Kanal.

## Stand (27.11.2026)

- Seite für 2027 fertig gebaut: 18. Yspertaler Hallenmasters und 17. Nachwuchs-Hallenturnier, 2., 3. und 6. Jänner 2027.
- Vorschau als Artefakt: https://claude.ai/artifact/7g3VLKTZLPU31KmueR4RrR
- Eigenes Repo `lenengel/svy-hallenturnier` seit 27.11.2026.
- **Adressen:** `turniere.svyspertal.at` (Hauptadresse, steht in `canonical` und `og:url`) und `masters.svyspertal.at`; beide zeigen auf denselben Ordner bei Server-Drome. Nur eine Umgebung, keine Dev-Ansicht.
- **Veröffentlichen:** Push auf `main` lädt per GitHub Action über FTP hoch (siehe `CLAUDE.md`).
- **Online seit 27.11.2026** unter https://turniere.svyspertal.at/ und https://masters.svyspertal.at/.
- Turnierpläne: Im Programm führt ein Link „Turnierplan“ zum jeweiligen Plan bei myTMAN (einfacher Link, nichts eingebettet). Stand 30.12.2026 bei allen Bewerben außer SVY Kids (hat keinen Turnierplan). Weitere Bewerbe bekommen dasselbe Markup (`.mitplan` mit `.zumplan`), nur Adresse und `aria-label` ändern sich. In der Adresse `&` als `&amp;` schreiben. Die Links öffnen in einem neuen Tab.
- LIVE-Zeichen (seit 1.1.2027): Ein kleines Skript am Ende von `index.html` zeigt beim laufenden Bewerb „LIVE“, allein nach der Uhrzeit (`data-von` und `data-bis` an jeder Programmzeile, mit Zeitzone `+01:00`). Enden laut myTMAN-Plänen; SVY Kids bis zum Beginn der U8, weil es dafür keinen Plan gibt. Verschiebt sich der Zeitplan, `data-bis` bzw. `data-von` anpassen.
- Ergebnisse (`#ergebnisse`): je gespieltem Bewerb ein aufklappbarer Block (`.erg`) mit allen Spielen, von Hand aus den Angaben von Daniel eingetragen. Die U7 hat keine Tabelle, die SVY Kids spielten viermal gegen die Eltern. Nur der jüngste Block ist aufgeklappt (`open`).

## Quellen

| Inhalt | Quelle |
|---|---|
| Programm 2027 | Mail von Kurt Einfalt vom 18.11.2026, Mädchentag berichtigt am 27.11.2026 (U12 9:30, U10 12:05, U14 13:15); U10 Mädchen entfällt laut Daniel vom 30.12.2026 |
| Turnierplan-Links | von Daniel am 30.12.2026 (myTMAN: U7 12970, U8 12971, U9 12974, U10 12975, U12 12976, U14 12977, U12 Mädchen 12978, U14 Mädchen 12979, Hallenmasters 12980) |
| Ergebnisse U7 und SVY Kids 2027 | von Daniel am 2.1.2027 |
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
5. Erledigt am 27.11.2026: Subdomains, HTTPS, FTP-Secrets und erster Upload. Soll `masters.svyspertal.at` einmal auf die Hauptadresse umleiten, kommt eine Regel in `.htaccess`.
6. Das Siegerfoto 2025 (Schnabl All Star Team) fehlt, weil vorne zwei Kinder zu sehen sind. Mit Einwilligung der Eltern kann es dazu.
7. Das Nachwuchsplakat (PDF und Vorschaubild) nennt noch die U10 Mädchen um 12:05, die entfallen ist; neues Plakat nötig.
8. Nach dem Turnier: Sieger 2027 in die Liste, Fotos ergänzen.

## Jedes Jahr zu tauschen

- Titel, Datum und Auflagen im Kopf (`.hero`), Programm samt Turnierplan-Links und LIVE-Zeiten (`#programm`), Ergebnisse (`#ergebnisse`), Mannschaften (`#hallenmasters`).
- Plakate: PDFs in `plakate/`, Vorschaubilder in `img/` (aus dem PDF mit 110 dpi gerendert).
- Siegerliste um das abgelaufene Turnier ergänzen, Bilanz darüber anpassen.
