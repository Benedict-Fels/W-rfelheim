# Würfelheim

Kooperatives Würfel-Aufbauspiel mit nordischem Thema. Ihr baut Gebäude und Truppen, die bei bestimmten Würfelzahlen auslösen, und verteidigt gemeinsam euer Dorf gegen Fenrir, Jörmungandr oder Surtr.

Dies ist der digitale Testtisch (Regelstand v0.11) zum Ausprobieren mit Freunden. Er läuft komplett im Browser.

## Spielen

1. Öffne die Seite und klicke oben auf **Einladen**, dann auf **Online-Partie starten**.
2. Gib deinen Namen ein. Du bekommst einen Link. Den schickst du deinen Mitspielern.
3. Jeder öffnet den Link, gibt seinen Namen ein, klickt unten auf seinen Reiter und dann auf **Platz nehmen**. Ab dann würfelt jeder in seinem Zug selbst.

Wer die Partie startet, ist **Gastgeber**. Sein Browser hält den Spielstand. Lass diesen Tab offen und den Laptop wach, solange ihr spielt. Lädt der Gastgeber die Seite neu, geht die Partie weiter, und die Mitspieler verbinden sich von selbst wieder.

Ohne Online-Partie könnt ihr auch zusammen an einem Gerät spielen: Freie Plätze steuert, wer die Partie gestartet hat.

## Technik

- Eine einzige Seite (`index.html`), keine Anmeldung, kein eigener Server.
- Die Browser verbinden sich direkt miteinander (WebRTC über [PeerJS](https://peerjs.com), MIT-Lizenz, siehe `LICENSE-peerjs.txt`). Zum Finden der Mitspieler nutzt PeerJS seinen kostenlosen öffentlichen Vermittlungsserver.
- In seltenen Netzen (manche Firmen-WLANs) klappt die direkte Verbindung nicht. Dann hilft meist ein anderes WLAN oder der Handy-Hotspot.
