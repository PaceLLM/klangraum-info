# Klangraum auf der NAS und mit Bose-Fernbedienung

Dokumentationsstand: 16. Dezember 2026. Aktuell aufgenommene Oberfläche: Version **2026.11.14.2**. Hardware-Pilot: **WD My Cloud EX2 Ultra und ein Bose SoundTouch 20**. Die genaue SoundTouch-Serie wurde nicht separat verifiziert.

## So arbeitet die Installation

- **NAS:** führt den Klangraum-Server aus und speichert Geräte, Favoriten und Einstellungen. Im Pilot: Linux ARMv7 und Python 3.9.2.
- **Browser auf iPad, iPhone oder Computer:** zeigt die Oberfläche und sendet Bedienbefehle über das Heimnetz.
- **SoundTouch:** spielt das Radio ab und empfängt die originale Infrarotfernbedienung direkt.
- **Separate Preset-Bridge:** stellt die lokale Radioquelle für die am Bose gespeicherten Tasten 1–6 bereit. Sie basiert auf AfterTouch / soundtouch-service und ist ein eigenes Drittprojekt.

Der Mac kann ausgeschaltet bleiben, wenn Klangraum und die benötigte Bridge auf der NAS laufen. Die NAS, der SoundTouch und das Heimnetz müssen erreichbar bleiben; Radiostreams brauchen zusätzlich Internet. Ohne laufende Bridge können die darüber eingerichteten Radio-Presets ausfallen. Die direkte Fernbedienung von Lautstärke und Standby ist davon getrennt.

## Voraussetzungen

| Bestandteil | Im Pilot verwendet / zu prüfen |
| --- | --- |
| NAS | WD My Cloud EX2 Ultra mit Python 3.9.2 und beschreibbarem App-Datenordner |
| HTTPS | Eigene lokale Zertifikate; auf jedem Bediengerät passend einrichten und vertrauen |
| Netzwerk | Privates Heimnetz ohne trennendes Gastnetz oder Client-Isolation |
| Lautsprecher | SoundTouch 20 mit erreichbarer lokaler API |
| Fernbedienung | Originale Bose-Fernbedienung mit Preset-Tasten 1–6 |
| Bridge | Separater, zum NAS-Prozessor passender Dienst; kein Bestandteil dieses öffentlichen Repositories |

**Autostart:** Der automatische Start beider Dienste nach NAS-Neustart ist noch nicht als Standard geprüft. Nach einem Neustart zuerst die Erreichbarkeit von Klangraum und der Bridge kontrollieren. Die App nicht durch Portfreigaben ins Internet veröffentlichen.

## Im Alltag

1. Die individuell eingerichtete NAS-Adresse im Browser öffnen; auf iPad/iPhone gegebenenfalls zum Home-Bildschirm hinzufügen.
2. Unter **Deine Räume** den SoundTouch oder die lokale Browserausgabe wählen. Bluetooth und AirPlay verwaltet die Systemausgabe des Bediengeräts.
3. Einen Lieblingssender kurz antippen oder eine belegte Zahl auf der Bose-Fernbedienung drücken. Die Fernbedienung steuert dabei den Bose, nicht den iPad-Browser.
4. Zum Ändern einen App-Favoriten etwa **650 ms gedrückt halten** oder die entsprechende Taste auf der Fernbedienungsseite antippen. Bei eingerichteter, geprüfter Bridge wird die passende Bose-Belegung geschrieben und zurückgelesen. Speichern startet keine Wiedergabe.
5. Unter **Einstellungen** die Einschaltlautstärke festlegen (Standard **25 %**) sowie den Wellen-Bildschirmschoner aktivieren und **15 / 30 / 60 Sekunden** auswählen. Antippen der großen Welle führt zurück.

## Was tatsächlich bestätigt ist

Im bisherigen SoundTouch-20-Pilot wurden die originalen Tasten **1–6** nach Einrichtung der Bridge erfolgreich verwendet. Lautstärke, Wiedergabe und Standby wurden ebenfalls vom Nutzer bestätigt. Die Synchronisierung von App-Favoriten auf native Bose-Tasten ist implementiert; ein neuer physischer Durchlauf dieser Änderung wurde bei der Bildaufnahme am 16. Dezember nicht durchgeführt.

Am 16. Dezember wurde die NAS-Oberfläche erneut geöffnet und in sechs Ansichten aufgenommen. Der SoundTouch blieb im Standby. Es wurden weder Presets geändert noch Streams gestartet. Ein Screenshot des verbundenen WLAN-Ereigniskanals bestätigt nicht automatisch einen erkannten Tastendruck.

## Wenn etwas nicht reagiert

| Beobachtung | Zuerst prüfen |
| --- | --- |
| NAS-Seite öffnet nicht | NAS eingeschaltet, passendes Heimnetz, Dienst gestartet, richtige individuell eingerichtete Adresse |
| HTTPS-Warnung | Adresse und eigenes Zertifikat prüfen; NAS- und frühere Mac-Zertifikate können verschieden sein |
| Lautstärke geht, Preset nicht | Bridge aktiv, native Taste tatsächlich belegt und Radioquelle bereit |
| „WLAN-Ereigniskanal verbunden“, keine Taste erkannt | Eine bereits belegte Taste physisch drücken und danach Status prüfen; Firmware kann Ereignisse unterschiedlich melden |
| App-Favorit wurde nicht übernommen | Fehlermeldung beachten und Bose-Belegung zurücklesen lassen; bei unklarer Antwort kann der Bose bereits geändert sein |
| Nach NAS-Neustart kein Radio | Beide Dienste prüfen; Autostart ist noch nicht als Standard bestätigt |

Eine Geräteumstellung oder Migration erfolgt nur nach individueller Abstimmung mit Sicherung der Ausgangskonfiguration. Diese Projektseite enthält bewusst keine allgemeine Migrationsanleitung und keine privaten Zugangsdaten.

[Zur Projektübersicht](../README.md) · [Kompatibilität](KOMPATIBILITAET.md) · [Testzugang anfragen](../TESTZUGANG.md)
