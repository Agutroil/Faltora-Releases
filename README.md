<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-hell.svg">
    <img src="./assets/logo.svg" alt="Faltora" width="320">
  </picture>
</h1>

**Deine Website. Deine Freiheit. Kostenlos für alle.**

Ein CMS für kleine Unternehmen, Selbstständige und Vereine  
auf dem eigenen PHP-Webhosting.

</div>

> [!IMPORTANT]
> **Faltora befindet sich in Entwicklung.** Es gibt noch keine öffentliche Version, keinen Installationsdownload und keine freigegebenen Updates. Einen Starttermin gibt es noch nicht.

![Ein Blumenladen und seine Website auf Desktop und Smartphone – Konzeptillustration](./assets/faltora-website.webp)

## Vom Schaufenster auf den Bildschirm

Dein Blumenladen öffnet am Muttertag schon um acht Uhr. Mit Faltora sollst du die Sonderöffnungszeiten direkt am Handy eintragen, die Vorschau prüfen und den Hinweis rechtzeitig online stellen können.

Als Ausgangspunkt wählst du eine Vorlage für deine Branche. Farben und Layout kannst du unabhängig davon ändern. Deine Texte, Preise und Kontaktdaten sollen dabei erhalten bleiben.

## Das steckt im Prototyp

| Bereich | Aktueller Stand |
| --- | --- |
| Branchenwahl | 20 Branchenvorlagen mit passenden Beispieltexten und Symbolen |
| Gestaltung | 20 Farbstile und drei Layouts, unabhängig von der Branche wählbar |
| Bearbeitung | Firmenname, Leistungen, Preise, Öffnungszeiten und Kontaktangaben ändern |
| Vorschau | Änderungen vor dem Veröffentlichen direkt auf der Seite ansehen |
| Betrieb | Eine einfache Website mit PHP und dateibasierter Speicherung betreiben |

## Faltora auf deinem Webspace

<details>
<summary><strong>Systemvoraussetzungen &amp; Webhosting</strong> · PHP ab 8.3 · HTTPS · Keine Datenbank nötig</summary>

- **Was brauche ich?**  
   Du brauchst Speicherplatz für deine Website bei einem Anbieter. Das nennt man Webhosting. Eine Datenbank musst du nicht dazubuchen.

- **Welche Ordner brauche ich?**  
   Du lädst vier Ordner nebeneinander hoch. Nur der Ordner `site` ist für Besucher bestimmt. In `core`, `admin` und `themes` liegen die Programmdateien.

- **Geht das bei jedem Anbieter?**  
   Das hängt von deinem Vertrag ab. Wenn du nur den Inhalt von `site` siehst und daneben keine Ordner anlegen kannst, frag deinen Anbieter.

- **Diese Frage kannst du kopieren**  
   „Ich möchte Faltora installieren. Kann ich vier Ordner per SFTP hochladen, sodass nur der Ordner site über meine Internetadresse erreichbar ist? Unterstützt mein Paket PHP ab 8.3 mit PHP-Sitzungen und HTTPS? Können Sie das für mich einrichten?“

</details>

<details>
<summary><strong>Installationsanleitung</strong> · Vom Datei-Upload bis zur ersten Anmeldung in fünf Schritten</summary>

> Vorschau – Faltora kannst du noch nicht herunterladen. Diese fünf Schritte zeigen dir, wie die Einrichtung gedacht ist.

1. **Mit dem Webspace verbinden**  
   Unter Windows empfehle ich [WinSCP](https://winscp.net/eng/download.php). Öffne das Programm und wähle SFTP für die verschlüsselte Übertragung. Gib Serveradresse, Port, Benutzername und Passwort ein. Diese Angaben bekommst du von deinem Anbieter. Klicke auf „Anmelden“.

2. **Vier Ordner hochladen**  
   Wähle bei deinem Anbieter einen leeren, privaten Ordner. Kopiere `site`, `core`, `admin` und `themes` gemeinsam hinein. Behalte alle Dateien bei. In `site` liegen auch der Ordner `storage` und die versteckte Datei `.htaccess`.

3. **Internetadresse einrichten**  
   Bitte deinen Anbieter, deine Internetadresse mit `site` zu verbinden und HTTPS einzuschalten. Damit Faltora Daten speichern kann, braucht PHP Schreibrechte in `site` während der Einrichtung und in `site/storage` auch danach.

4. **Zugriff bestätigen**  
   Öffne deine Website und lass das Fenster offen. Lade die Bestätigungsdatei herunter. Kopiere sie unverändert in `site` neben `index.php`. Gehe zurück zur Website und bestätige den Schritt.

5. **Website einrichten**  
   Wähle ein neues Passwort mit mindestens 15 Zeichen, deine Branche und dein Design. Prüfe deine Kontaktdaten. Faltora speichert sie sofort.

**Nach der Einrichtung**  
Bitte deinen Anbieter zu prüfen, dass PHP nur noch in `site/storage` speichern darf und niemand die Dateien dort über den Browser öffnen kann. Zum Bearbeiten hängst du `/index.php?admin` an deine Internetadresse an.

</details>

<details>
<summary><strong>Brauche ich eine Datenbank?</strong> · Wann sie sinnvoll wäre und wie du sie verbinden würdest</summary>

- **Muss ich etwas einrichten?**  
   Nein. Faltora speichert Texte, Preise und Einstellungen in Dateien. Wenn dein Anbieter eine Datenbank mitliefert, kannst du sie leer lassen.

- **Wann hilft eine Datenbank?**  
   Stell dir einen Friseursalon mit vielen Terminen vor. Ein Buchungssystem könnte mit einer Datenbank schnell freie Zeiten finden und verhindern, dass zwei Kunden denselben Termin buchen.

- **Kann ich eine Datenbank verbinden?**  
   Das geht in Faltora zurzeit nicht. Du musst dafür also keine Einstellung suchen.

- **Wie würde das später gehen?**  
   Falls diese Funktion kommt, würdest du beim Anbieter eine Datenbank mit eigenem Benutzer anlegen. Dann würdest du in Faltora die Serveradresse, den Datenbanknamen, den Benutzernamen und das Passwort eingeben und die Verbindung testen. Bestehende Inhalte müsstest du extra sichern und übertragen.

</details>

## So sollen Updates funktionieren

![Geplanter Ablauf mit Versionshinweisen, Sicherung und Wiederherstellung](./assets/faltora-updates.webp)

1. **Änderungen ansehen.** In Faltora sollst du erfahren, was eine neue Version verbessert und ob sie zu deinem Webhosting passt.
2. **Website sichern.** Vor der Installation soll Faltora den bisherigen Stand mit deinen Inhalten und Einstellungen sichern.
3. **Aktualisieren und prüfen.** Du entscheidest, wann du das Update startest. Falls etwas schiefgeht, soll sich der gesicherte Stand wiederherstellen lassen.

Nach der ersten Freigabe findest du hier die Installationspakete und zu jeder Version eine Übersicht der Änderungen.

## Was als Nächstes geplant ist

- **Einrichtungsassistent** prüft dein PHP-Webhosting und erklärt, wie du fehlende Voraussetzungen erfüllst.
- **Faltora Studio** lässt dich Seitenabschnitte direkt in der Vorschau auswählen und am Smartphone bearbeiten.
- **Medienverwaltung** hilft dir, eigene Logos und Fotos hochzuladen, zuzuschneiden und auszutauschen.

## Was kostet Faltora?

Faltora soll für alle kostenlos sein. Das gilt auch für die Branchenvorlagen, Designs und künftigen Updates. Ein Abo oder kostenpflichtige Zusatzfunktionen sind nicht vorgesehen. Domain und Webhosting wählst und bezahlst du selbst.

---

Entwicklung und Pflege von **[Anton Deister · Agutroil](https://github.com/Agutroil)** · [Portfolio](https://agutroil.github.io/)
