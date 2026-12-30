# Faltora · Update-Status

Der PHP-Client kann im Entwicklungstest [stable.json](v1/stable.json) per GET abrufen.

```text
https://raw.githubusercontent.com/Agutroil/Faltora-Releases/main/updates/v1/stable.json
```

Version 1 beschreibt ausschließlich den inaktiven Zustand. Nur HTTP 200 und ein JSON-Objekt mit genau diesen Feldern und Typen gelten als gültige Antwort. Die Reihenfolge der Felder spielt keine Rolle.

```json
{
  "schema": 1,
  "product": "faltora",
  "channel": "stable",
  "enabled": false,
  "releases": []
}
```

Bei gültiger Antwort lautet der Status „Noch keine Version freigegeben“. Bei einem Netzwerkfehler oder einer anderen Antwort lautet er „Update-Status derzeit nicht prüfbar“. Beide Zustände schließen Downloads und Installationen aus. Auch ein Wechsel von `enabled` auf `true` allein darf keine Aktion auslösen.

Ein späterer aktiver Kanal braucht eine eigene Spezifikation, geprüfte Signaturen und eine gesonderte Freigabe.
