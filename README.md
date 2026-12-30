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

- **PHP und HTTPS**  
   Wähle ein Hosting-Paket mit PHP 8.3 oder neuer, aktivierten PHP-Sitzungen und einer über HTTPS erreichbaren Domain.

- **Dateizugriff**  
   Du brauchst SFTP-Zugriff auf das öffentliche Website-Verzeichnis und die Ebene darüber. Frage deinen Anbieter, ob du das Zielverzeichnis der Domain selbst festlegen kannst.

- **Speicher und Rechte**  
   PHP muss in `storage/` schreiben können. Direkte Webzugriffe auf diesen Ordner müssen gesperrt sein. Während der Einrichtung braucht PHP zusätzlich Schreibzugriff auf das Website-Verzeichnis.

- **Was du dir sparen kannst**  
   Faltora speichert Inhalte in Dateien. Für den Betrieb brauchst du weder eine Datenbank noch SSH oder Node.js.

</details>

<details>
<summary><strong>Installationsanleitung</strong> · Vom Datei-Upload bis zur ersten Anmeldung in fünf Schritten</summary>

> Vorschau für den aktuellen Entwicklungsstand. Es gibt noch keinen Installationsdownload. Für die erste öffentliche Version gilt die Anleitung im jeweiligen Paket.

1. **Webspace vorbereiten**  
   Lege ein leeres Verzeichnis `site/` an und richte die Domain über HTTPS darauf ein. Verwende für die Erstinstallation keinen Ordner mit einer bestehenden Website.

2. **Dateien hochladen**  
   Übertrage den Inhalt von `site/` per SFTP inklusive `storage/` und der versteckten Datei `.htaccess`. Lege `core/`, `admin/` und `themes/` neben `site/` ab. Nur `site/` darf öffentlich erreichbar sein.

3. **Zugriff bestätigen**  
   Öffne die Website über HTTPS. Lass den Tab geöffnet, lade die einmalige Bestätigungsdatei herunter und übertrage sie unverändert neben `index.php`. Schließe die Bestätigung im selben Tab ab.

4. **Website einrichten**  
   Vergib ein einzigartiges Passwort mit mindestens 15 Zeichen. Wähle Branche und Design und prüfe deine Kontaktdaten. Die Einrichtung speichert deine Angaben sofort.

5. **Installation prüfen**  
   Entziehe PHP die vorübergehenden Schreibrechte im Website-Verzeichnis. Nur `storage/` bleibt beschreibbar. Prüfe, dass der Browser nicht direkt auf diesen Ordner zugreifen kann. Öffne `index.php?admin` für die weitere Bearbeitung.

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
