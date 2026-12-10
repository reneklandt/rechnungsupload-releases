<img src="docs/symbol.png" width="64" align="right" alt="Programmsymbol">

# RechnungsUpload – Downloads

Windows-Programm, das **neue PDF-Rechnungen aus einem Ordner** (z. B. einer NAS-Freigabe) **automatisch in das
Mandantenportal des Steuerbüros hochlädt**. Entwickelt und getestet wurde es mit **ADDISON Direkt / OneClick** von Wolters Kluwer.

Dieses Repository enthält nur die **fertigen Versionen**. Es ist zugleich die Update-Quelle des Programms.

**➜ [Neueste Version herunterladen](https://github.com/reneklandt/rechnungsupload-releases/releases/latest)**

| Datei | Für wen |
|---|---|
| `RechnungsUpload.exe` | Das Programm. Einfach starten. Microsoft Edge wird gebraucht (bei Windows 10/11 dabei). |
| `Anleitung.html` | Bebilderte Anleitung zum Öffnen im Browser |
| `RechnungsUpload-app.zip` | Schnelle Programmfassung. Die holt sich das Programm selbst, nicht von Hand herunterladen. |

![Übersicht](docs/uebersicht.png)

## Kurzanleitung

1. `RechnungsUpload.exe` in einen Ordner legen und starten. Wer eine `voreinstellungen.json` vom Einrichter bekommen
   hat, legt sie daneben. Beim ersten Start holt das Programm einmalig seine schnelle Fassung nach
   `%LOCALAPPDATA%\RechnungsUpload\app` und legt das Symbol **RechnungsUpload** auf Desktop und Startmenü.
   Danach immer über dieses Symbol starten – es öffnet sich in Sekunden.
2. Diese Reiter ausfüllen:
   - **Ordner:** den Rechnungsordner
   - **Steuerbüro-Portal:** Adresse, Benutzer und Passwort
   - **Mail (Anmeldecode):** das Postfach, an das der Code geht
3. **Verbindung testen** klicken.
4. **Zeitplan → Automatisch im Hintergrund hochladen** anhaken und auf **Speichern** klicken. Die Windows-Aufgabenplanung
   startet das Programm dann stündlich, auch nach einem Neustart, solange ein Benutzer angemeldet ist.

Außer der schnellen Fassung in `%LOCALAPPDATA%\RechnungsUpload` wird nichts installiert. Die Daten liegen hier:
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
