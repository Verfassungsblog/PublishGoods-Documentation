# Verfügbare Helper

Zusätzlich zu den Standard Handlebars Helpern kennt Publish Goods folgende weitere Helper.

## qrcode

`{{qrcode <inhalt> <dunkle_farbe> <helle_farbe>}}`

Erzeugt einen QR-Code mit dem angegebenen Inhalt als SVG mit der css Klasse "qrcode".
Optional können die dunkle und helle Farbe als Hex-Color-Code angegeben werden.

**Beispiele:**

Schwarzer QR-Code auf weißem Grund mit dem Link zum Verfassungsblog:

`{{qrcode "https://verfassungsblog.de"}}`

Pinker QR-Code auf weißen Hintergrund mit der web_url aus den Projekt Metadaten:

`{{qrcode metadata.web_url "#FB5074"}}`

Schwarzer QR-Code auf weißem Grund mit Link zum Verfassungsblog (Farben explizit angegeben):

`{{qrcode "https://verfassungsblog.de" "#000000" "#ffffff"}}`

## contains

`contains <array> <value>`

**Beispiele:**

`{{if (contains testarray 15)}} Enthält 15! {{/if}}`

## combine_title_subtitle

`{{combine_title_subtitle <titel> <untertitel>}}`

Kombiniert Titel und Untertitel zu einem Text. Endet der Titel auf ein Sonderzeichen (alles außer Buchstaben und Ziffern, z. B. `?`, `!` oder `.`), wird der Untertitel mit einem Leerzeichen angehängt. Andernfalls wird das Format `Titel: Untertitel` verwendet. Ist kein Untertitel vorhanden (fehlt, `null` oder leer), wird nur der Titel ausgegeben.

Die Ausgabe wird wie bei normalen Feldern HTML-escaped.

**Beispiele:**

Mit den Projekt-Metadaten:

`{{combine_title_subtitle metadata.title metadata.subtitle}}`

| Titel                 | Untertitel             | Ausgabe                                     |
|-----------------------|------------------------|---------------------------------------------|
| `Verfassung`          | `Eine Einführung`      | `Verfassung: Eine Einführung`               |
| `Wer schützt uns?`    | `Das Grundgesetz`      | `Wer schützt uns? Das Grundgesetz`          |
| `Verfassung`          | *(leer)*               | `Verfassung`                                |

## html_to_text

`{{html_to_text <html>}}`

Wandelt HTML in reinen Text um: Alle HTML-Tags werden entfernt und HTML-Entities wie `&amp;` oder `&quot;` in die eigentlichen Zeichen umgewandelt. Zeilenumbrüche (`<br>`) und Blockelemente (z. B. `<p>`, `<div>`, `<li>`, Überschriften) werden durch ein Leerzeichen ersetzt, mehrfache Leerzeichen und Zeilenumbrüche zu einem Leerzeichen zusammengefasst. Der Inhalt von `<script>`- und `<style>`-Elementen wird verworfen.

Das Ergebnis wird bei der Ausgabe mit `{{...}}` wie jedes andere Feld erneut HTML-escaped (`&` wird also wieder zu `&amp;`). Der Helper lässt sich auch als Unterausdruck verwenden, z. B. `(html_to_text metadata.short_abstract)`.

**Beispiele:**

Kurze Zusammenfassung ohne HTML-Formatierung, z. B. für ein `meta`-Tag:

`<meta name="description" content="{{html_to_text metadata.short_abstract}}">`

| Eingabe                                  | Ausgabe             |
|------------------------------------------|---------------------|
| `<p>Tom &amp; <em>Jerry</em></p>`        | `Tom & Jerry`       |
| `<p>Zeile 1<br>Zeile 2</p>`              | `Zeile 1 Zeile 2`   |
| `Nur Text`                               | `Nur Text`          |
