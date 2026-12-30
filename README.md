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

- **Was muss mein Webhosting können?**  
   Du brauchst PHP ab 8.3 mit aktivierten PHP-Sitzungen und eine Website, die über HTTPS erreichbar ist. Faltora speichert deine Inhalte in Dateien. Du brauchst keine Datenbank, kein SSH und kein Node.js.

- **Wo kommen die Dateien hin?**  
   Stell dir vier Ordner nebeneinander vor. Deine Domain öffnet nur `site`. Die drei anderen Ordner `core`, `admin` und `themes` enthalten Programmdateien und bleiben außerhalb des öffentlichen Bereichs.

- **Wie prüfe ich meinen Zugang?**  
   Öffne deinen Webspace per SFTP. Wenn du neben dem Website-Ordner weitere Ordner anlegen kannst, hast du den nötigen Dateizugriff. Das ist je nach Anbieter unterschiedlich.

- **So fragst du beim Anbieter nach**  
   „Kann ich vier Ordner per SFTP hochladen und meine Domain so einrichten lassen, dass nur der Ordner `site` öffentlich ist?“

</details>

<details>
<summary><strong>Installationsanleitung</strong> · Vom Datei-Upload bis zur ersten Anmeldung in fünf Schritten</summary>

> Vorschau – Faltora ist noch in Entwicklung. Sobald der Download verfügbar ist, findest du die passende Anleitung im Paket.

1. **Vier Ordner hochladen**  
   Wähle einen leeren, nicht öffentlichen Bereich deines Webspace. Lade `site`, `core`, `admin` und `themes` per SFTP zusammen dorthin hoch. Behalte die Ordnerstruktur bei. In `site` gehören auch `storage` und die versteckte Datei `.htaccess`.

2. **Domain verbinden**  
   Wähle beim Anbieter `site` als Startordner deiner Domain. Aktiviere HTTPS. PHP muss während der Einrichtung in `site` und dauerhaft in `site/storage` schreiben dürfen.

3. **Zugriff bestätigen**  
   Öffne deine Website über HTTPS und lass den Tab offen. Lade die Bestätigungsdatei herunter und lade sie unverändert in `site` neben `index.php` hoch. Bestätige den Schritt im offenen Tab.

4. **Website gestalten**  
   Wähle ein eigenes Passwort mit mindestens 15 Zeichen, das du nur hier verwendest. Wähle deine Branche und dein Design. Prüfe deine Kontaktdaten, denn Faltora speichert deine Angaben sofort.

5. **Einrichtung abschließen**  
   Lass PHP nur noch in `site/storage` schreiben. Prüfe, dass die Dateien dort über den Browser gesperrt sind. Falls du Hilfe brauchst, frag deinen Anbieter. Zum Bearbeiten hängst du später `/index.php?admin` an deine Domain an.

</details>

<details>
<summary><strong>Brauche ich eine Datenbank?</strong> · Wann sie sinnvoll wäre und wie du sie verbinden würdest</summary>

- **Für den Start reicht dein Webhosting**  
   Faltora speichert Texte, Preise und Einstellungen in Dateien. Du brauchst keine Datenbank zu buchen. Eine vorhandene MySQL- oder MariaDB-Datenbank lässt sich derzeit nicht mit Faltora verbinden.

- **Wann wäre eine Datenbank hilfreich?**  
   Bei vielen Buchungen könntest du zum Beispiel schnell alle freien Termine eines Tages suchen. Wenn zwei Personen gleichzeitig denselben Termin buchen, könnte eine passende Buchungsfunktion mit einer Datenbank eine Doppelbuchung verhindern.

- **Wie würde die Verbindung funktionieren?**  
   Falls Faltora später Datenbanken unterstützt, würdest du beim Hoster eine Datenbank mit eigenem Benutzer anlegen. Der Hoster nennt dir die Serveradresse und den Datenbanknamen. Diese Angaben würdest du zusammen mit Benutzername und Passwort in Faltora eintragen und die Verbindung testen.

- **Was passiert mit bestehenden Inhalten?**  
   Eine Verbindung allein überträgt keine Inhalte. Für einen Umstieg müssten die Dateien zuerst gesichert und die Daten anschließend importiert und geprüft werden.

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
