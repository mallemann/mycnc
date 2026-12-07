🇩🇪 **Deutsch** | 🇬🇧 [English](README.md)

# MyCNC – Open-Source-Eigenbau-CNC-Fräse mit 4. Achse und AC/BC-Rundtisch für 4./5. Achse

![MyCNC V4 mit dem AC-Rundtisch auf dem Maschinenbett (CAD-Ansicht)](images/cnc-router/v4-overview-cad-with-ac-table.jpg)

**MyCNC** ist eine Open-Source-Hardware-**Eigenbau-CNC-Fräse**: eine selbst konstruierte und selbst gebaute 3-Achsen-CNC-Fräse mit Aluminiumrahmen (Aluprofile und -platten), 3D-gedruckten Teilen und Linearführungen, seit 2016 über die Versionen V1–V4 weiterentwickelt. Dazu kommen drei Erweiterungen, die sie zur Mehrachs-Maschine machen: eine **4. Achse für CNC-Fräsen** (Dreh- und Teilachse mit 80-mm-Futter), ein **AC/BC-Rundtisch für die 4./5. Achse** als 5-Achs-Erweiterung für die 4- und 5-Achs-Bearbeitung sowie eine selbstgebaute **6-Achsen-CNC-Steuerung** (UC300ETH + UB1) mit UCCNC oder Mach4. Frühere Versionen liefen mit GRBL auf einem Raspberry Pi.

Über mehrere Versionen wurde die Maschine laufend steifer, genauer und leistungsfähiger: von der ersten Version, die sich zum Gravieren eignete, bis zur aktuellen V4, die problemlos Aluminium fräst.

Dieses Repository sammelt die Dokumentation, Stücklisten, das Elektronik-Schema und Links zu den CAD-Modellen, damit Interessierte **die Maschine nachbauen oder sie einfach als Ideenquelle nutzen** können.

> **⚠️ Sicherheit und Haftung – bitte zuerst lesen.**
> Dies ist ein Hobbyprojekt, veröffentlicht wie es ist, zur Inspiration und für eigene Experimente. Es ist **kein** geprüftes oder zertifiziertes Produkt. Bau und Betrieb einer CNC-Maschine bringen Netzspannung, drehende Spindeln und starke Motoren mit sich, die schwere Verletzungen, Brand oder Schäden verursachen können. **Alles aus diesem Repository baust und nutzt du vollständig auf eigenes Risiko.** Es gibt keine Gewährleistung und keine Haftung. Siehe [DISCLAIMER.md](DISCLAIMER.md) (Englisch).

## 📋 Vollständige mehrstufige Stückliste mit Kosten (V4)

Jede Baugruppe und jedes Einzelteil der aktuellen V4, direkt aus dem CAD-Modell exportiert, mit Kosten (Total laut Stückliste: **$4,238.30**).

- **[Interaktive Ansicht auf masdrive](https://masdrive.ch/myprojects/projects/cnc-platform/#stueckliste)** – Struktur auf- und zuklappen, mit Vorschaubildern
- **[Markdown-Ansicht in diesem Repo](bom/v4-structured-bom.md)** (Englisch) – aufklappbare Struktur, direkt auf GitHub lesbar
- **[Excel-Download](bom/v4-structured-bom-with-costs.xlsx)** – gruppierte Zeilen mit Kosten

## Projektübersicht

| Teil | Was es ist | Doku | CAD (GrabCAD) | Quellseite |
|---|---|---|---|---|
| **3-Achsen-CNC-Fräse** (Hauptprojekt) | Eigenbau-Fräse, Versionen V1, V3 und V4 (aktuell) | [docs/01-cnc-router](docs/01-cnc-router/README.md) | [MyCNC V1](https://grabcad.com/library/mycnc-v1-1) · [My CNC V3](https://grabcad.com/library/my-cnc-v3-1) · [MyCNC V4](https://grabcad.com/library/mycnc-v4-3-axis-cnc-platform-router-1) | [masdrive](https://masdrive.ch/myprojects/projects/cnc-platform/) |
| **6-Achsen-CNC-Steuerung** | Steuerung auf Basis UC300ETH + UB1 für bis zu 6 Schrittmotoren | [docs/02-6-axis-controller](docs/02-6-axis-controller/README.md) | [Generic 6 Axis CNC / Robotics Controller](https://grabcad.com/library/generic-6-axis-cnc-robotics-controller-1) | [masdrive](https://masdrive.ch/myprojects/projects/6-axis-controller/) |
| **4. Achse für CNC-Fräse** | Dreh-/Teilachse mit 80-mm-4-Backenfutter, NEMA 23 | [docs/03-4th-axis](docs/03-4th-axis/README.md) | [4th Axis for CNC Router](https://grabcad.com/library/4th-axis-for-cnc-router-1) | [masdrive](https://masdrive.ch/myprojects/projects/4th-cnc-axis/) |
| **AC/BC-Rundtisch für 4./5. Achse** | Tisch mit zwei Drehachsen für 4- und 5-Achs-Bearbeitung | [docs/04-ac-bc-rotary-table](docs/04-ac-bc-rotary-table/README.md) | [Table for 5 Axis CNC with 2 Rotary Axis](https://grabcad.com/library/table-for-5-axis-cnc-with-2-rotary-axis-1) | [masdrive](https://masdrive.ch/myprojects/projects/ac-table/) |

Die Dokumentation unter `docs/` ist Englisch; die deutschen Originale stehen auf den masdrive-Quellseiten.

**CAD-Dateien:** Das komplette V4-Modell gibt es als neutralen [STEP-Export](cad/step/MyCNC_V4.step) in diesem Repository und als native SolidWorks- und Fusion-360-Downloads im [Release v4.0](https://github.com/mallemann/mycnc/releases/tag/v4.0); einzelne Modelle liegen auf GrabCAD. Downloads, Öffnen der Dateien und die vollständige GrabCAD-Liste inklusive der Z-Achsen-Varianten 1–3 für V4 (Variante 3 ist die neueste) siehe [cad/README.md](cad/README.md) (Englisch).

## Wichtigste Kennwerte (V4)

| | |
|---|---|
| Arbeitsbereich | 550 × 700 × 80 mm |
| Wiederholgenauigkeit | 0.01 mm |
| Umkehrspiel | 0.01 mm |
| Rahmen | Aluprofile, Aluplatten |
| Führungen / Antrieb | Linearführungen, 16-mm-Kugelumlaufspindeln, NEMA-23-Schrittmotoren, DQ542MA-Treiber |
| Steuerung | 6-Achsen-Steuerung UC300ETH / UB1, UCCNC / Mach4 auf einem Windows-PC |

Werte wie auf der [masdrive-Projektseite](https://masdrive.ch/myprojects/projects/cnc-platform/) veröffentlicht. Details je Version in [docs/01-cnc-router](docs/01-cnc-router/README.md) (Englisch).

### Aktuelle Steuerung

Die Maschine läuft derzeit mit der selbstgebauten **6-Achsen-Steuerung (UC300ETH + UB1)** und **UCCNC** (oder Mach4) unter Windows, angebunden über Ethernet. Die Versionen V1–V3 nutzten einen Raspberry Pi mit Protoneer-CNC-HAT, GRBL und bCNC.

## Aufbau des Repositorys

| Ordner | Inhalt |
|---|---|
| [docs/](docs/) | Dokumentation der vier Teile, übersetzt von den masdrive-Seiten |
| [bom/](bom/README.md) | Stücklisten (V1, V3, V4) und Kaufteillisten (PDF, Originale von masdrive) |
| [electronics/](electronics/README.md) | Schema der 6-Achsen-Steuerung (V4) und Achszuordnung |
| [config/](config/README.md) | Maschinenparameter meines Nachbaus (Schritte/mm usw.) |
| [cad/](cad/README.md) | CAD-Dateien: SolidWorks-/Fusion-360-Downloads, STEP-Export, GrabCAD-Links |
| [images/](images/) | Fotos und Renderings, nach Teil geordnet |
| [CHANGELOG.md](CHANGELOG.md) | Versionsgeschichte der Maschine |

## Verwandte Projekte

- **Mas5ACAM** – 5-Achs-CAM für X, Y, Z, A, C, entwickelt für den AC-Tisch: [GitHub](https://github.com/mallemann/Mas5ACAM) · [masdrive](https://masdrive.ch/myprojects/projects/mas5acam/)
- **MasViewer** – 3D-G-Code-Simulation, um Werkzeugwege zu prüfen, bevor sie auf der Maschine laufen: [GitHub](https://github.com/mallemann/MasViewer) · [masdrive](https://masdrive.ch/myprojects/projects/gcode-viewer/)

## Weitere Informationen

- Projekt-Website: [myDIYprojects auf masdrive.ch](https://masdrive.ch/myprojects/) – mit Videos der Maschine im Einsatz
- Alle meine CAD-Modelle: [GrabCAD-Profil](https://grabcad.com/martin.allemann-1/models)

## Lizenzen

| Was | Lizenz |
|---|---|
| Hardware-Design (Konstruktion, Schema, Stücklisten) | [CERN-OHL-S-2.0](LICENSE) – CERN Open Hardware Licence Version 2, Strongly Reciprocal |
| Dokumentation, Text und Bilder | [CC BY-SA 4.0](LICENSE-docs) – Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International |

Kurz gesagt: Du darfst das Design nachbauen, verändern und weitergeben, auch in veränderter Form, solange du das Original nennst und deine Änderungen unter denselben Bedingungen veröffentlichst. Beide Lizenzen schliessen jede Gewährleistung und Haftung aus. Die nativen CAD-Dateien werden als Release-Downloads und über GrabCAD verteilt (dort gelten die Bedingungen von GrabCAD). Modelle von Fremdherstellern in den CAD-Dateien bleiben Eigentum ihrer Inhaber und fallen nicht unter diese Lizenzen – siehe [cad/README.md](cad/README.md#third-party-parts) (Englisch).

## Autor

Martin Allemann, Schweiz – [masdrive.ch/myprojects](https://masdrive.ch/myprojects/) · [GrabCAD](https://grabcad.com/martin.allemann-1/models) · [GitHub](https://github.com/mallemann)
