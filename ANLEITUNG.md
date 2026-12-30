# Mein Bücherregal – Einrichtung

## 1. Online stellen (GitHub Pages)
1. Auf github.com ein Konto anlegen und ein neues öffentliches Repository erstellen, z. B. `buecher`.
2. Alle Dateien aus diesem Ordner hochladen (nicht die ZIP selbst).
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach ein paar Minuten läuft die App unter `https://DEINNAME.github.io/buecher/`.

Damit läuft alles außer dem Google-Sync.

## 2. Google-Sync freischalten
1. console.cloud.google.com öffnen und ein neues Projekt anlegen.
2. „APIs und Dienste“ → Bibliothek → **Google Drive API** aktivieren.
3. „Google Auth Platform“: App-Name und E-Mail eintragen, Zielgruppe **Extern**.
4. Datenzugriff: Bereich `https://www.googleapis.com/auth/drive.appdata` hinzufügen.
5. Clients → Client erstellen → **Webanwendung**. Bei „Autorisierte JavaScript-Quellen“ `https://DEINNAME.github.io` eintragen (ohne Pfad, ohne Schrägstrich).
6. Die Client-ID in `config.js` zwischen die Anführungszeichen setzen und die Datei neu hochladen. Die Client-ID ist kein Geheimnis. Ein Client-Secret wird nicht gebraucht und gehört nicht ins Repository.
7. Zielgruppe: Im Status „Test“ dich und bis zu 100 Personen als Testnutzer eintragen. Sollen beliebige Leute mitmachen, die App „veröffentlichen“ (In Produktion). Google kann dafür Angaben wie Startseite und Datenschutzerklärung verlangen.

## 3. Aufs Handy
Adresse in Chrome öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

## Gut zu wissen
- Teilen: Einfach die Adresse weitergeben. Jede Person hat ihre eigene Liste und meldet sich mit ihrem eigenen Google-Konto an. Eine gemeinsame Liste gibt es nicht.
- Die Daten liegen im Browser und, nach der Anmeldung, in einem versteckten App-Ordner im eigenen Google Drive. In der Drive-Dateiliste sieht man die Datei nicht.
- Die Google-Anmeldung gilt etwa eine Stunde. Danach den Knopf erneut antippen.
- Bisherige Bücher übernehmen: in der alten App „Als CSV sichern“, in der neuen „CSV einlesen“.

## Fotos vom Handy an den PC
1. Auf beiden Geräten die Adresse öffnen und mit **demselben** Google-Konto anmelden.
2. Am PC in Chrome die Sammlung wählen (Bücher oder Klassenarbeiten), dann „Empfang am PC starten“.
3. Am Handy „Foto an PC senden“.

- Klassenarbeiten: Solange eine Arbeit am PC geöffnet ist, wird jedes Foto als weitere Seite angehängt. Vor der nächsten Arbeit das Fenster schließen.
- Bücher: Jedes Foto wird zum Cover. Hat das geöffnete Buch schon eines, beginnt ein neues Buch.
- Der Tab am PC muss offen bleiben. Nach etwa einer Stunde den Empfang neu starten.
- Fotos der Klassenarbeiten sind nicht in der CSV-Sicherung. Sie liegen auf dem Gerät und nach dem Synchronisieren in Google Drive (zählt zu deinem Speicherplatz).
