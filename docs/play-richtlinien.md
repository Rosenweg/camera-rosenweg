# Rosenweg Camera und Google Play

Stand: 10.12.2026. Heute gibt es die App nur als APK über Rosenweg /apps. Ab 1.6.3 baut die CI beim
Release zusätzlich ein AAB für Google Play (Flavor `gplay`; Rosenweg/Website `android-release.yml`,
`play: true` in `.github/workflows/release.yml`) und lädt es als Entwurf in die Spur *Interner Test*,
sobald die App (ch.rosenweg4303.camera) in der Play Console besteht. Vorher endet der Job mit einer Warnung, das
AAB liegt als Artefakt `camera-rosenweg-play` am Release-Lauf (erster Upload von Hand).

## Was die Play-Fassung weglässt

- **Rosenweg Updater** (`ch.rosenweg4303:updater`): in `app/build.gradle.kts` für alle
  `gplay`-Konfigurationen ausgeschlossen. Damit fehlen `REQUEST_INSTALL_PACKAGES` (Play erlaubt keine
  Selbst-Aktualisierung an Play vorbei), die Update-Seite und die `<queries>` auf die anderen
  Rosenweg-Apps; „Nach Updates suchen“ auf der Anmeldeseite (cloud) erscheint nicht.
  `app/src/gplay/AndroidManifest.xml` entfernt das Recht zusätzlich mit `tools:node="remove"`.
- `DISABLE_KEYGUARD`: wird nirgends gebraucht (die Kamera über dem Sperrbildschirm geht mit `setShowWhenLocked`).
- Spenden-Hinweis in „Über“ (Fossify-Schalter des Flavors `gplay`).

`BuildConfig.ROSENWEG_PLAY` ist in der Play-Fassung `true`.

## Angaben in der Play Console (Richtlinien → App-Inhalte)

1. **Foto- und Video-Berechtigungen** (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`): die Kamera zeigt damit das letzte Foto/Video als Vorschau und öffnet es. Play verlangt für dauernden Zugriff eine Begründung; eine reine Kamera-App ist dort kein ausdrücklich erlaubter Fall. **Risiko:** Lehnt Google ab, die beiden Rechte in `app/src/gplay/AndroidManifest.xml` ebenfalls entfernen (Vorschau nur noch über `READ_MEDIA_VISUAL_USER_SELECTED` bzw. die eigene Aufnahme).
2. `CAMERA`, `RECORD_AUDIO`: Laufzeit-Abfrage, keine Erklärung.
3. **Datensicherheit**: Fotos und Videos gehen auf Wunsch in die Rosenweg-Nextcloud der Person.

## Signatur

Das AAB ist mit dem Rosenweg-Schlüssel signiert (Upload-Schlüssel). Bei *Play App Signing* den
Rosenweg-Schlüssel hochladen (PEPK), nicht den Google-Schlüssel: sonst gehen das Signatur-Recht
`ch.rosenweg4303.permission.ANLAGE`, die Anmeldung über Rosenweg Gerät und der Wechsel zwischen APK
und Play nicht.
