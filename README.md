<img src="docs/symbol.png" width="64" align="right" alt="Programmsymbol">

# RechnungsUpload – Rechnungen ans Steuerbüro

Windows-Programm, das **neue PDF-Rechnungen aus einem Ordner** (z. B. einer NAS-Freigabe) **automatisch in das
Mandantenportal des Steuerbüros hochlädt**. Entwickelt und getestet wurde es mit **ADDISON Direkt / OneClick** von Wolters Kluwer.

**➜ [Neueste Version herunterladen](https://github.com/reneklandt/rechnungsupload-releases/releases/latest)**

- lädt **nur neue** Rechnungen hoch. Erkannt wird das am Inhalt (Prüfsumme), deshalb lösen Umbenennen oder Verschieben keinen zweiten Upload aus.
- meldet sich **vollautomatisch** an, inklusive **Sicherheitscode per E-Mail**. Den Code liest das Programm per IMAP aus dem Postfach.
- nutzt den **„Schnellupload“** des Portals und prüft, ob die Datei wirklich übertragen und als Beleg angelegt wurde.
- läuft **im Hintergrund** über die Windows-Aufgabenplanung, standardmäßig stündlich, auch nach einem Neustart.
- führt einen **Verlauf** und zeigt unter **„Was gerade passiert“** die laufenden Schritte. Ein Doppelklick auf einen Dateinamen öffnet die PDF.
- **Rechnungen aus dem Postfach:** holt PDF-Anhänge aus bis zu zwei Mail-Postfächern in den Rechnungsordner. Hochgeladen wird erst nach **Ihrer Freigabe**.
- **Auswahl beim Hochladen:** Von Hand lädt man nur die angehakten Rechnungen hoch, z. B. 7 von 10.
- **Umbenennen**, auch **nach Muster mit Angaben aus der PDF**, z. B. `{rdatum}_{absender}_{rnr}`, mit Vorschau und „Rückgängig“.
- **Ablage nach dem Upload**, z. B. in `hochgeladen\{jahr}`.
- **Abgleich mit dem Portal:** zeigt, welche hochgeladenen Rechnungen dort als Beleg angekommen sind.
- optional: **Überwachung** mit Uptime Kuma, Monitor64 oder Healthchecks, **Monatsbericht per Mail**, **automatische Updates**.

![Übersicht](docs/uebersicht.png)

> **Hinweis:** Das Programm bedient die Weboberfläche des Portals wie ein Mensch, über einen ferngesteuerten Browser.
> Ändert der Anbieter die Oberfläche, kann eine Anpassung nötig werden. Es ist kein offizielles Produkt von Wolters Kluwer.

---

## Downloads

Jedes [Release](https://github.com/reneklandt/rechnungsupload-releases/releases) enthält drei Dateien:

| Datei | Wofür |
|---|---|
| `RechnungsUpload.exe` | Das Programm. Herunterladen und starten. |
| `Anleitung.html` | Ausführliche, bebilderte Anleitung zum Öffnen im Browser. Im Programm auch unter **Hilfe → Anleitung**. |
| `RechnungsUpload-app.zip` | Schnelle Programmfassung. Die holt sich das Programm selbst, Sie müssen sie nicht von Hand herunterladen. |

Dieses Repository ist zugleich die **Update-Quelle** des Programms.

## Voraussetzungen

- Windows 10 oder 11 mit **Microsoft Edge**, bei Windows dabei
- Zugang zum Mandantenportal: Adresse, Benutzer und Passwort
- Zugang zum **Postfach**, an das das Portal den Anmeldecode schickt: IMAP-Server, Benutzer, Passwort
- Lesezugriff auf den Rechnungsordner. Schreibzugriff ist nur zum **Umbenennen** und für die **Ablage** nötig.

## Installation

1. `RechnungsUpload.exe` herunterladen und in einen beliebigen Ordner legen. Haben Sie vom Einrichter eine
   `voreinstellungen.json` bekommen, legen Sie sie daneben.
2. Die EXE starten. Beim ersten Start passiert einmalig Folgendes:
   - Das Programm holt seine **schnelle Fassung** (ca. 60 MB) nach `%LOCALAPPDATA%\RechnungsUpload\app`.
   - Es kopiert sich mit `voreinstellungen.json` nach `%LOCALAPPDATA%\RechnungsUpload`.
   - Es legt das Symbol **RechnungsUpload** auf dem Desktop und im Startmenü an.
3. Danach immer über dieses Symbol starten. Das Fenster öffnet sich in Sekunden. Den Download-Ordner brauchen Sie nicht mehr.

Windows SmartScreen kann beim ersten Start warnen, weil die EXE nicht signiert ist. Dann **Weitere Informationen → Trotzdem ausführen** wählen.

**Vorgaben mitgeben:** Eine `voreinstellungen.json` neben der EXE, etwa
`{"ordner": "\\\\nas\\buero\\Rechnungen", "portal_url": "https://…/html/"}`, gibt Werte vor. Eigene Einstellungen
haben Vorrang. Updates überschreiben diese Datei nie.

## Einrichtung

| Reiter | Was eintragen |
|---|---|
| **Ordner** | Rechnungsordner, z. B. `\\nas\buero\Rechnungen`, optional mit Unterordnern. NAS-Benutzer nur, wenn Windows die Freigabe nicht selbst öffnen kann. |
| **Steuerbüro-Portal** | Portal-Adresse (endet meist auf `/html/`), Benutzer, Passwort |
| **Mail (Anmeldecode)** | IMAP-Server, Port (meist 993), Benutzer, Passwort, Ordner (meist `INBOX`). Optional: Code-Mail nach dem Lesen löschen. |
| **Postfach** | optional: bis zu zwei Postfächer, aus denen Rechnungen per Mail geholt werden. Upload erst nach Freigabe. |
| **Benachrichtigung** | optional: Überwachungsadresse und Monatsbericht per Mail |
| **Zeitplan** | Haken bei „Automatisch im Hintergrund hochladen“, Intervall in Minuten, Updates |

Danach:

1. **IMAP testen** (Reiter *Mail*): prüft den Zugang zum Postfach.
2. **Verbindung testen** (Reiter *Steuerbüro-Portal*): Ein Browserfenster meldet sich sichtbar an, holt den Code aus
   der Mail und sucht den Schnellupload.
3. **Speichern**: Beim ersten Mal fragt das Programm, ob die **schon vorhandenen Rechnungen als erledigt gelten**
   sollen. Antworten Sie **Ja**, wenn nur künftige Rechnungen hochgeladen werden sollen.
4. Zum Ausprobieren eine neue PDF in den Ordner legen und **Was ist neu?** und danach **Jetzt hochladen …** klicken.

| | |
|---|---|
| ![Portal](docs/portal.png) | ![Mail](docs/mail.png) |
| ![Ordner](docs/ordner.png) | ![Zeitplan](docs/zeitplan.png) |

## Automatik im Hintergrund

Im Reiter **Zeitplan** den Haken **Automatisch im Hintergrund hochladen** setzen und auf **Speichern** klicken.
Das Programm richtet dann die Windows-Aufgabe „RechnungsUpload“ ein:

- Die Aufgabe startet das Programm im eingestellten Intervall (Standard 60 Minuten) ohne Fenster, auch nach einem
  Neustart und ohne dass man das Programm öffnet. Voraussetzung ist, dass ein Benutzer an Windows angemeldet ist.
- Nur wenn es **neue** Rechnungen gibt, meldet sich das Programm am Portal an.
- Nach Läufen mit Upload oder Fehler zeigt Windows eine Benachrichtigung. Das lässt sich abschalten.
- **Kontrolle:** die Kachel „Automatik: an“ oben im Programm oder die Aufgabenplanung (`taskschd.msc`).

Lassen Sie die Automatik nur auf **einem** PC laufen, sonst wird doppelt hochgeladen.

## Übersicht und Verlauf

- Die **Übersicht** zeigt alle Uploads, Fehler, Umbenennungen und Verschiebungen.
  - Ein **Doppelklick auf den Dateinamen** öffnet die PDF, auch wenn sie inzwischen verschoben wurde.
  - Ein **Doppelklick auf den Hinweis** zeigt den ganzen Eintrag.
- **„Was gerade passiert“** unten im Fenster zeigt die laufenden Kernschritte, etwa „Warte auf den Anmeldecode …“ oder
  „Hochgeladen: Rechnung.pdf“. Alle Einzelheiten stehen unter **Protokoll**.

![Was gerade passiert](docs/live.png)

## Nur einen Teil hochladen

**Jetzt hochladen …** zeigt alle neuen Rechnungen. Zu Beginn sind alle angehakt.

- Ein Klick auf eine Zeile setzt oder entfernt das Häkchen. **Alle** und **Keine** helfen bei langen Listen.
- Ein Doppelklick öffnet die PDF.
- Für die nicht angehakten wählt man: **nie hochladen** (auch nicht automatisch) oder **beim nächsten Lauf wieder anbieten**.
  Ausgeschlossene lassen sich unter *Ordner → „Zurückgestellte/Ausgeschlossene erneut anbieten“* wieder freigeben.

Der automatische Lauf fragt nicht nach. Er lädt alle neuen Rechnungen hoch, die nicht ausgeschlossen sind.

![Auswahl beim Hochladen](docs/auswahl.png)

## Rechnungen aus dem Postfach – erst nach Freigabe

Kommen Rechnungen per Mail, kann das Programm bis zu **zwei Postfächer** mitlesen, z. B. `rechnungen@ihre-firma.de` und
`buero@ihre-firma.de` (Reiter **Postfach**, umschalten mit **Postfach 1** / **Postfach 2**). Jedes Postfach hat eigene
Zugangsdaten und eine eigene Ablage. Die Freigabeliste ist gemeinsam.

- Bei jedem Lauf werden neue Mails gelesen und ihre **PDF-Anhänge im Rechnungsordner** gespeichert, auf Wunsch in einem
  Unterordner wie `Postfach\{jahr}`. Mails ohne PDF bleiben unbeachtet.
- **Filter (optional):** ein regulärer Ausdruck je Postfach, z. B. `rechnung|invoice`. Geholt werden dann nur Mails, deren
  Betreff oder Absender passt, oder PDFs mit passendem Dateinamen (Groß-/Kleinschreibung egal). **Postfach testen** zeigt,
  wie viele Mails der letzten Tage passen. Leer = alle Mails mit PDF.
- Diese Rechnungen werden **nicht automatisch hochgeladen**. Sie stehen unter **Warten auf Freigabe**, in der Übersicht
  erscheint das Schild „✉ 3 freigeben“, und Windows meldet sich nach einem automatischen Lauf.
- **Doppelklick** öffnet die PDF zum Prüfen.
- **Freigeben und jetzt hochladen** überträgt sofort, **Freigeben** beim nächsten Lauf.
- **Ablehnen** sperrt die Rechnung dauerhaft, auf Wunsch wird die Datei gelöscht.
- Jede Mail und jeder Anhang wird nur einmal geholt, auch wenn dieselbe Rechnung in beiden Postfächern liegt. Das Postfach wird **nur gelesen**: Das Programm löscht und verschiebt
  nichts und markiert nichts als gelesen.
- Liegt das Postfach beim selben Anbieter wie das für den Anmeldecode, bleibt der IMAP-Server leer.

![Postfach mit Freigabe](docs/postfach.png)

## Dateien umbenennen

Reiter **Umbenennen**: den ganzen Rechnungsordner (auf Wunsch mit Unterordnern) oder einzelne Dateien.

- **Vorne / hinten anfügen**, **Suchen / ersetzen**, **Leerzeichen durch _ ersetzen**. Alles lässt sich kombinieren.
- **Neuer Name nach Muster** mit Platzhaltern:

  | Platzhalter | Bedeutung |
  |---|---|
  | `{name}` | bisheriger Dateiname ohne `.pdf` |
  | `{datum}` | Änderungsdatum der Datei, `2026-12-10` |
  | `{jahr}`, `{monat}` | aus dem Rechnungsdatum, sonst aus dem Dateidatum |
  | `{rdatum}` | Rechnungsdatum **aus der PDF** |
  | `{rnr}` | Rechnungsnummer **aus der PDF** |
  | `{absender}` | Firma/Absender **aus der PDF** (Zeile mit GmbH, AG, KG, e.K. …) |

  Beispiel: `{rdatum}_{absender}_{rnr}` ergibt `2026-11-28_Stadtwerke Beispiel GmbH_SW-2026-4711.pdf`.
  Die Angaben aus der PDF gibt es nur bei PDFs mit Text, nicht bei reinen Bild-Scans.
- **Vorschau** zeigt alt → neu und ändert noch nichts. Ein Doppelklick auf eine Zeile öffnet die PDF.
- **Umbenennen** führt es aus, **Letzte Umbenennung rückgängig** stellt die alten Namen wieder her.
- **Regel automatisch vor jedem Upload anwenden**: Jeder Lauf benennt neue Rechnungen vor dem Hochladen um.

Bereits hochgeladene Rechnungen werden durch das Umbenennen **nicht erneut hochgeladen**.

![Umbenennen](docs/umbenennen.png)

## Ablage nach dem Upload

Im Reiter **Ordner → Nach dem Hochladen** lässt sich festlegen, dass hochgeladene Rechnungen in einen Unterordner wandern,
z. B. `hochgeladen\{jahr}\{monat}`. Ein voller Pfad wie `\\nas\archiv\{jahr}` geht auch. Gibt es den Namen am Ziel schon,
wird ` (2)` angehängt. Fehlen die Schreibrechte, bleibt die Datei liegen. Der Upload zählt trotzdem.

## Abgleich mit dem Portal

**Mit Portal abgleichen** (Reiter *Steuerbüro-Portal*) meldet sich an, liest die Belegliste und zeigt, welche der
hochgeladenen Rechnungen dort als Beleg zu finden sind. Benennt das Portal Belege um, kann eine Datei fälschlich als
„nicht gefunden“ erscheinen. Dann im Portal von Hand nachsehen.

![Belege im Portal](docs/portal_belege.png)

## Überwachung und Monatsbericht (optional)

Reiter **Benachrichtigung**. Beides ist standardmäßig aus.

- **Überwachung:** Nach jedem Lauf, auch ohne neue Rechnungen, ruft das Programm eine Push-Adresse auf. Das passt zu
  **Uptime Kuma** (Monitor-Typ „Push“), **Monitor64** (Prüfung vom Typ Push) oder **Healthchecks**.
  - Bleibt der Aufruf aus, z. B. weil der PC aus ist, meldet der Dienst den Ausfall.
  - Für Fehler kann eine eigene Adresse eingetragen werden. `{text}` darin wird durch den Fehlertext ersetzt.
    Bei Uptime Kuma etwa `…/api/push/<schlüssel>?status=down&msg={text}&ping=`, bei Healthchecks `…/fail`.
  - Das Intervall beim Dienst etwas länger wählen als das des Programms, z. B. 90 Minuten bei einem Lauf alle 60 Minuten.
  - **Signal testen** ruft die Adresse einmal auf.
  - Die Einrichtung Schritt für Schritt steht in der Anleitung im Kapitel **„Überwachung“**.
- **Monatsbericht:** Am Monatsanfang kommt eine Mail mit allen Uploads und Fehlern des Vormonats.
  Bleibt der SMTP-Server leer, wird er aus dem IMAP-Server abgeleitet (`imap.…` → `smtp.…`).

![Benachrichtigung](docs/benachrichtigung.png)

## Updates

- **Zeitplan → Jetzt nach Updates suchen** prüft sofort und fragt vor dem Einspielen.
- **Automatisches Update ist optional** und standardmäßig **aus**. Ohne Haken nimmt das Programm von sich aus keinen
  Kontakt zu GitHub auf. Mit Haken sucht es höchstens alle 6 Stunden nach einer neuen Version und spielt sie ein.
- Die vorige Programmfassung bleibt erhalten. Einstellungen, Passwörter, Verlauf und `voreinstellungen.json` bleiben unberührt.
- Ist GitHub nicht erreichbar, meldet das Programm das und ändert nichts.

## Wie es arbeitet

1. Der Ordner wird nach PDFs durchsucht. Dateien, die jünger als 2 Minuten sind, werden zurückgestellt, weil sie vielleicht noch gespeichert werden.
2. Ungültige Dateien werden nicht hochgeladen, z. B. umbenannte Nicht-PDFs oder unvollständige Scans. Sie erscheinen einmal als Fehler im Verlauf.
3. Nur wenn es **neue** Rechnungen gibt, meldet sich das Programm am Portal an. Es trägt Benutzer und Passwort ein, wartet
   auf die Code-Mail und gibt den Code ein. „Code erneut senden“ wird nie geklickt.
4. Jede Datei wird über den Schnellupload gewählt. Als Erfolg zählt sie nur, wenn die Übertragung erkannt wurde.
5. Eine Datei, die **3-mal** scheitert, wird zurückgestellt und blockiert die anderen nicht.
   Bei zwei Fehlern hintereinander endet der Lauf, weil dann vermutlich das Portal gestört ist.

## Wo liegt was?

| Was | Ort |
|---|---|
| Programm (eingerichtete EXE und schnelle Fassung) | `%LOCALAPPDATA%\RechnungsUpload\` |
| Vorgaben des Einrichters | `%LOCALAPPDATA%\RechnungsUpload\voreinstellungen.json` (optional) |
| Einstellungen | `%APPDATA%\RechnungsUpload\einstellungen.json` |
| Bereits hochgeladene / ausgeschlossene Dateien (Prüfsummen) | `%APPDATA%\RechnungsUpload\hochgeladen.json` |
| Verlauf (auch in Excel lesbar) | `%APPDATA%\RechnungsUpload\verlauf.csv` |
| Technisches Protokoll | `%APPDATA%\RechnungsUpload\protokoll.log` |
| Kontroll- und Fehlerbilder | `%APPDATA%\RechnungsUpload\kontrollbilder\`, `…\fehlerbilder\` |
| Browserprofil | `%APPDATA%\RechnungsUpload\browserprofil\` |
| **Passwörter** | Windows-Anmeldeinformationsverwaltung, Einträge „RechnungsUpload“, **nie in Dateien** |

Für einen zweiten PC `einstellungen.json` und `hochgeladen.json` mitkopieren und die Passwörter dort neu eintragen.

## Fehlersuche

- **Übersicht → Protokoll**: Jeder Schritt wird protokolliert, beim Upload auch jede Übertragung an das Portal.
- **Übersicht → Fehlerbilder**: Bei jedem Fehler entstehen ein Bildschirmfoto der Portalseite und eine Liste ihrer Felder und Knöpfe.
- Der Code wird nicht gefunden? Im Reiter *Mail* den Absender eintragen und bei Bedarf ein Muster, z. B. `Code:\s*(\d{6})`.
- Die Upload-Seite wird nicht gefunden? **Upload-Seite von Hand** im Reiter *Steuerbüro-Portal* verwenden.
- Weitere Fälle stehen in der Anleitung im Kapitel **„Wenn etwas nicht geht“**.

## Datenschutz

- Zugangsdaten bleiben auf dem PC, die Passwörter in der Windows-Anmeldeinformationsverwaltung.
- Die Postfächer werden nur gelesen. Nur wenn Sie es einschalten, löscht das Programm die gelesene Code-Mail.
- Das Programm verbindet sich nur mit diesen Zielen:
  - dem eingetragenen Portal
  - den eingetragenen Mailservern (Anmeldecode und, wenn eingerichtet, Rechnungs-Postfach)
  - GitHub, beim ersten Start für die schnelle Fassung und für Updates (von Hand per Knopf oder, wenn eingeschaltet, automatisch)
  - der Überwachungsadresse, wenn eingetragen
- Die Angaben aus der PDF für das Umbenennen werden lokal gelesen. Dafür wird nichts hochgeladen.

## Entfernen

1. Im Programm den Haken bei *Automatisch im Hintergrund hochladen* entfernen und auf **Speichern** klicken. Das löscht die Aufgabe.
2. `%LOCALAPPDATA%\RechnungsUpload` und die Verknüpfungen löschen, bei Bedarf auch `%APPDATA%\RechnungsUpload`.
3. Die Passwörter in der Windows-Anmeldeinformationsverwaltung entfernen (Einträge „RechnungsUpload“).

## Lizenz

MIT – siehe [LICENSE](LICENSE).
