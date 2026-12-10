<img src="docs/symbol.png" width="64" align="right" alt="Programmsymbol">

# RechnungsUpload – Downloads

Windows-Programm, das **neue PDF-Rechnungen aus einem Ordner** (z. B. einer NAS-Freigabe) **automatisch in das
Mandantenportal des Steuerbüros hochlädt**. Entwickelt und getestet wurde es mit **ADDISON Direkt / OneClick** von Wolters Kluwer.

Dieses Repository enthält nur die **fertigen Versionen**. Es ist zugleich die Update-Quelle des Programms.

**➜ [Neueste Version herunterladen](https://github.com/reneklandt/rechnungsupload-releases/releases/latest)**

| Datei | Für wen |
|---|---|
| `RechnungsUpload.exe` | Das Programm. Einfach starten, keine Installation nötig. Microsoft Edge wird gebraucht (bei Windows 10/11 dabei). |
| `Anleitung.html` | Bebilderte Anleitung zum Öffnen im Browser |

![Übersicht](docs/uebersicht.png)

## Kurzanleitung

1. `RechnungsUpload.exe` in einen Ordner legen und starten. Wer eine `voreinstellungen.json` vom Einrichter bekommen
   hat, legt sie daneben.
2. Diese Reiter ausfüllen:
   - **Ordner:** den Rechnungsordner
   - **Steuerbüro-Portal:** Adresse, Benutzer und Passwort
   - **Mail (Anmeldecode):** das Postfach, an das der Code geht
3. **Verbindung testen** klicken.
4. **Zeitplan → Automatisch im Hintergrund hochladen** anhaken und auf **Speichern** klicken. Dabei passiert Folgendes:
   - Die EXE kopiert sich nach `%LOCALAPPDATA%\RechnungsUpload`.
   - Sie legt das Symbol **RechnungsUpload** auf dem Desktop und im Startmenü an.
   - Die Windows-Aufgabenplanung startet sie stündlich, auch nach einem Neustart, solange ein Benutzer angemeldet ist.

Es wird nichts weiter installiert. Die Daten liegen hier:
- Einstellungen und Verlauf in `%APPDATA%\RechnungsUpload`
- Passwörter in der Windows-Anmeldeinformationsverwaltung

Die ausführliche, bebilderte Anleitung liegt als `Anleitung.html` an jedem Release. Im Programm öffnen Sie sie über **Hilfe → Anleitung**.

## Mit dem Portal abgleichen

**Mit Portal abgleichen** listet die Belege im Portal auf und zeigt, welche zu den hochgeladenen Dateien passen.

![Belege im Portal](docs/portal_belege.png)

## Updates

Im Programm unter **Zeitplan → Jetzt nach Updates suchen**. Auf Wunsch sucht das Programm auch automatisch,
dafür den Haken darüber setzen. Standardmäßig ist das aus.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
