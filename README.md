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

**Automatische Einrichtung auf deinem Webspace · Geplant**

Du lädst Faltora hoch und öffnest deine Website. Der Einrichtungsassistent soll PHP, die Anmeldung und die verschlüsselte Verbindung prüfen. Er soll den privaten Datenordner selbst anlegen, die nötigen Rechte setzen und den Schutz testen. Du musst dafür keine Zahlen für Ordnerrechte kennen.

**Was bleibt für dich zu tun?**

Du wählst deine Internetadresse und bestätigst, dass die Website dir gehört. Wenn dein Hoster den Zielordner oder HTTPS nur im Kundenbereich ändern lässt, soll Faltora dir genau diesen Schritt erklären. Danach soll die Prüfung automatisch weiterlaufen.

<details>
<summary><strong>Systemvoraussetzungen &amp; Webhosting</strong> · PHP ab 8.3 · HTTPS · Keine Datenbank nötig</summary>

- **Was brauche ich?**  
   Ein Webhosting-Paket mit PHP ab 8.3, PHP-Sitzungen und HTTPS. Eine Datenbank musst du nicht dazubuchen.

- **Wo prüfe ich das?**  
   Melde dich bei deinem Hoster an. Öffne „Webhosting“ und dann „PHP-Einstellungen“. Prüfe die PHP-Version für deine neue Website. Wenn du keinen Schalter für Sitzungen findest, ändere nichts. Der geplante Assistent soll testen, ob die Anmeldung funktioniert.

- **Was sollen Besucher sehen?**  
   Nur den Inhalt von `site`. Stell dir einen Ordner namens `Faltora` vor. Darin liegen `site`, `core`, `admin` und `themes` nebeneinander. Nur `Faltora/site` wird mit deiner Internetadresse verbunden.

- **Kann ich das selbst einstellen?**  
   Suche unter „Domains“ nach „Zielordner“ oder „Verzeichnis“. Die Namen unterscheiden sich je nach Anbieter. Prüfe, ob du einen Unterordner wählen kannst. Lass die Einstellungen einer bestehenden Website unverändert.

</details>

<details>
<summary><strong>Installationsanleitung</strong> · Geplant · Faltora prüft dein Hosting und schützt den Datenordner automatisch</summary>

> Vorschau – noch kein Download. So soll die automatische Einrichtung funktionieren.

1. **Webspace öffnen**  
   Öffne im Kundenbereich „SFTP-Zugänge“. Unter Windows empfehle ich [WinSCP](https://winscp.net/eng/download.php). Wähle dort SFTP und melde dich mit den Angaben aus deinem Kundenbereich an.

2. **Dateien hochladen**  
   Lege einen leeren Ordner `Faltora` außerhalb deiner bisherigen Website an. Kopiere die vier Ordner aus dem entpackten Paket gemeinsam hinein. Behalte alle enthaltenen Dateien bei, auch versteckte. Du kannst nur in einen öffentlichen Ordner hochladen? Prüfe zuerst, ob du den Startordner deines SFTP-Zugangs ändern kannst.

3. **Internetadresse verbinden**  
   Wähle unter „Domains“ eine freie Internetadresse aus. Stelle als Zielordner `Faltora/site` ein und speichere. Aktiviere unter „SSL“ oder „HTTPS“ das Zertifikat für diese Adresse. Wenn du nur den gesamten Ordner `Faltora` freigeben kannst, brich hier ab.

4. **Einrichtung starten**  
   Öffne deine neue Adresse mit `https://`. Der Assistent soll zuerst den Schutz deiner Daten prüfen. Zur Bestätigung deines Zugriffs lädst du die angezeigte Datei herunter und kopierst sie unverändert neben `index.php` in `site`. Bestätige den Schritt im offenen Browserfenster.

5. **Website einrichten**  
   Nach erfolgreicher Prüfung wählst du ein eigenes Passwort mit mindestens 15 Zeichen, deine Branche und dein Design. Zum späteren Bearbeiten hängst du `/index.php?admin` an deine Internetadresse an.

### Automatischer Schutz deiner Daten · Geplant

Faltora soll den Speicherordner `storage` selbst anlegen und schützen. Dort liegen zum Beispiel deine Einstellungen und Sicherungen. Du sollst dafür keine Ordnerrechte in WinSCP ändern müssen.

- **Was prüft Faltora?**  
   Der Assistent soll einen privaten Platz außerhalb des öffentlichen Website-Ordners auswählen. Er soll prüfen, ob Faltora dort speichern kann und ob der Zugriff über das Internet gesperrt ist.

- **Was passiert bei einem Problem?**  
   Kann Faltora den Schutz nicht bestätigen, soll die Einrichtung vor der Eingabe persönlicher Daten anhalten. Du sollst sehen, welche Einstellung du ändern kannst. Danach startest du die Prüfung erneut.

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
