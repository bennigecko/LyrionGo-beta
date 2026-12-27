# LyrionGo – test versions

*[Deutsch weiter unten](#deutsch)*

Android app for [Lyrion Music Server](https://lyrion.org) (formerly Logitech Media Server) – **player and remote control in one**: the phone plays as an LMS player itself and controls all other players in the house.

<p align="center">
  <img src="images/now-playing.png" alt="LyrionGo – Now playing screen with cover, controls and queue" width="300">
</p>

What makes LyrionGo special:

1. **Prefetching:** tracks are loaded completely onto the phone, optionally together with the next tracks of the queue. If the network drops on the go, the music simply keeps playing; once it is back, LMS takes over seamlessly.
2. **Save offline:** download albums, playlists, folders, queues and single tracks and listen without any server. Saved playlists and folders sync automatically.
3. **Browse offline and queue downloads:** the library stays browsable without a connection to the server. Whatever you pick to save offline while on the go is queued and downloaded automatically as soon as the server is reachable again.

This repository only contains **test versions** of the app (APK files under [Releases](../../releases)) and is the place for feedback.

## Requirements

- Android 8.0 or newer
- Lyrion Music Server reachable from the phone (ports 9000 and 3483) – at home over Wi-Fi, on the go through a VPN

> ⚠️ **Never open the LMS ports (9000 and 3483) to the internet**, for example with port forwarding on your router. LMS is made for the home network, and the connection is not encrypted. From outside your home, connect only through a VPN such as [Tailscale](https://tailscale.com). More information: [Stop forwarding your LMS ports to the internet](https://forums.lyrion.org/forum/user-forums/general-discussion/103780-important-stop-forwarding-your-lms-ports-to-the-internet) (Lyrion forum).

## Install

1. Download the latest APK under [Releases](../../releases) (section "Assets") and open it. Android asks once whether your browser or file manager may install apps.
2. Play Protect may warn because the app does not come from the Play Store. Each release lists the APK checksum, the signing certificate and all permissions with an explanation.
3. In the app's settings, enter your server address and tap "Test connection".

Automatic updates: with [Obtainium](https://github.com/ImranR98/Obtainium), add this repository's URL and enable "Include prereleases".

## Permissions

| Permission | Why |
|---|---|
| `ACCESS_NETWORK_STATE` | Detect Wi-Fi vs. mobile data |
| `FOREGROUND_SERVICE` | Run playback/downloads in the background |
| `FOREGROUND_SERVICE_DATA_SYNC` | Background offline downloads |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Background playback |
| `INTERNET` | Connect to your LMS server |
| `POST_NOTIFICATIONS` | Player and download notifications |
| `RECEIVE_BOOT_COMPLETED` | Resume scheduled sync after restart (WorkManager) |
| `WAKE_LOCK` | Keep playing with the screen off |
| `de.bfriedrich.lyriongo.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Internal, app-only (added by Android libraries) |

No access to contacts, location, camera, microphone or your files. No ads, no tracking. Every release lists the permissions read from that exact APK.

## Feedback and bugs

Please open an [issue](../../issues/new/choose). For playback problems, attach the playback log: Settings → About this app → Playback log → Share. The log is kept only in the phone's memory (the last 400 entries), is never saved to storage and is gone once the app is closed completely. It leaves your phone only if you share it yourself.

## License

© 2026 Benjamin Friedrich – all rights reserved. The app is free to use and is provided without any warranty. Bundled open source libraries are licensed under the Apache License 2.0, the Public Suffix List included in OkHttp under the Mozilla Public License 2.0 (listed with the license text in the app under Settings → About this app). LyrionGo is an independent project and is not affiliated with the Lyrion project or Logitech.

---

<a name="deutsch"></a>
# LyrionGo – Testversionen

Android-App für [Lyrion Music Server](https://lyrion.org) (früher Logitech Media Server) – **Player und Fernbedienung in einem**: Das Handy spielt selbst als LMS-Player und steuert zugleich alle anderen Player im Haus.

<p align="center">
  <img src="images/now-playing.png" alt="LyrionGo – Wiedergabe-Ansicht mit Cover, Steuerung und Warteschlange (englische Oberfläche)" width="300">
</p>

Was LyrionGo besonders macht:

1. **Vorausladen:** Titel werden komplett aufs Handy geladen, dazu auf Wunsch die nächsten Titel der Warteschlange. Bricht unterwegs das Netz weg, läuft die Musik einfach weiter; ist es wieder da, übernimmt LMS nahtlos.
2. **Offline speichern:** Alben, Playlists, Ordner, Warteschlangen und einzelne Titel herunterladen und ganz ohne Server hören. Gespeicherte Playlists und Ordner gleichen sich automatisch ab.
3. **Offline stöbern und vormerken:** Die Bibliothek bleibt auch ohne Verbindung zum Server durchsuchbar. Was du unterwegs zum Offline-Speichern auswählst, wird vorgemerkt und automatisch geladen, sobald der Server wieder erreichbar ist.

Dieses Repository enthält nur **Testversionen** der App (APK-Dateien unter [Releases](../../releases)) und ist der Ort für Rückmeldungen.

## Voraussetzungen

- Android 8.0 oder neuer
- Lyrion Music Server, vom Handy aus erreichbar (Port 9000 und 3483) – zu Hause im WLAN, unterwegs über ein VPN

> ⚠️ **Gib die LMS-Ports (9000 und 3483) niemals im Internet frei**, etwa über eine Portweiterleitung im Router. LMS ist für das Heimnetz gemacht, und die Verbindung ist nicht verschlüsselt. Verbinde dich von außerhalb nur über ein VPN wie [Tailscale](https://tailscale.com). Mehr dazu: [Stop forwarding your LMS ports to the internet](https://forums.lyrion.org/forum/user-forums/general-discussion/103780-important-stop-forwarding-your-lms-ports-to-the-internet) (Lyrion-Forum, englisch).

## Installation

1. Die neueste APK unter [Releases](../../releases) (Abschnitt „Assets“) herunterladen und öffnen. Android fragt einmalig, ob dein Browser bzw. Dateimanager Apps installieren darf.
2. Play Protect kann warnen, weil die App nicht aus dem Play Store kommt. Jedes Release nennt Prüfsumme der APK, Signaturzertifikat und alle Berechtigungen mit Erklärung.
3. In den Einstellungen der App die Server-Adresse eintragen und „Verbindung testen“ antippen.

Automatische Updates: mit [Obtainium](https://github.com/ImranR98/Obtainium) die Adresse dieses Repositorys hinzufügen und „Vorabversionen einbeziehen“ aktivieren.

## Berechtigungen

| Berechtigung | Wofür |
|---|---|
| `ACCESS_NETWORK_STATE` | WLAN oder Mobilfunk erkennen |
| `FOREGROUND_SERVICE` | Wiedergabe und Downloads im Hintergrund |
| `FOREGROUND_SERVICE_DATA_SYNC` | Offline-Downloads im Hintergrund |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Wiedergabe im Hintergrund |
| `INTERNET` | Verbindung zu deinem LMS-Server |
| `POST_NOTIFICATIONS` | Benachrichtigung für Player und Downloads |
| `RECEIVE_BOOT_COMPLETED` | Geplanten Abgleich nach Neustart fortsetzen (WorkManager) |
| `WAKE_LOCK` | Wiedergabe bei ausgeschaltetem Bildschirm |
| `de.bfriedrich.lyriongo.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Intern, nur innerhalb der App (von Android-Bibliotheken) |

Kein Zugriff auf Kontakte, Standort, Kamera, Mikrofon oder deine Dateien. Keine Werbung, kein Tracking. Jedes Release nennt die Berechtigungen, ausgelesen aus genau dieser APK.

## Rückmeldungen und Fehler

Bitte ein [Issue](../../issues/new/choose) anlegen. Bei Wiedergabeproblemen das Wiedergabe-Protokoll anhängen: Einstellungen → Über diese App → Wiedergabe-Protokoll → Teilen. Das Protokoll liegt nur im Arbeitsspeicher des Handys (die letzten 400 Einträge), wird nicht gespeichert und ist weg, sobald die App vollständig beendet ist. Es verlässt dein Handy nur, wenn du es selbst teilst.

## Lizenz

© 2026 Benjamin Friedrich – alle Rechte vorbehalten. Die Nutzung der App ist kostenlos; sie wird ohne jede Gewährleistung bereitgestellt. Die enthaltenen Open-Source-Bibliotheken stehen unter der Apache License 2.0, die in OkHttp enthaltene Public Suffix List unter der Mozilla Public License 2.0 (Liste mit Lizenztext in der App unter Einstellungen → Über diese App). LyrionGo ist ein unabhängiges Projekt und steht in keiner Verbindung zum Lyrion-Projekt oder zu Logitech.
