# Verfügbare Felder

Beim Rendern eines Templates übergibt Publish Goods die Daten des Projekts an Handlebars. Alle hier beschriebenen Felder können in den `.hbs.html`-Dateien eines Templates verwendet werden – zusätzlich zu den Standard-Helpern von Handlebars und den [Publish-Goods-Helpern](./verfuegbare_helper.md).

Auf der obersten Ebene stehen drei Felder zur Verfügung:

| Feld       | Typ                   | Beschreibung                                                  |
|------------|-----------------------|---------------------------------------------------------------|
| `metadata` | Objekt                | Metadaten des gesamten Buches (Titel, Autor:innen, Lizenz, …) |
| `settings` | Objekt oder `null`    | Projekteinstellungen (Cover, Inhaltsverzeichnis, …)           |
| `sections` | Liste von Abschnitten | Alle Kapitel des Buches, in der Reihenfolge des Projekts      |

## Allgemeine Hinweise

### Optionale Felder

Felder, die in den Tabellen als *optional* gekennzeichnet sind, haben den Wert `null`, wenn im Projekt nichts eingetragen wurde. `null` verhält sich in Handlebars wie „falsch“. Mit `{{#if feld}}…{{/if}}` lässt sich daher prüfen, ob ein Wert vorhanden ist:

```handlebars
{{#if metadata.subtitle}}
    <p class="subtitle">{{metadata.subtitle}}</p>
{{/if}}
```

Das gilt auch für leere Listen und leere Texte. Ein `null`-Feld wird bei der Ausgabe als leerer Text dargestellt (`{{metadata.publisher}}` ergibt dann nichts), führt aber nicht zu einem Fehler.

### HTML-Escaping

Handlebars maskiert HTML-Sonderzeichen bei der Ausgabe mit zwei geschweiften Klammern (`{{…}}`) automatisch: Aus `<p>` wird `&lt;p&gt;`. Felder, die fertiges HTML enthalten, müssen deshalb mit **drei** geschweiften Klammern ausgegeben werden (`{{{…}}}`), sonst erscheint der HTML-Code als sichtbarer Text.

Das betrifft insbesondere:

* `html` der [Inhaltsblöcke](#inhaltsblöcke)
* `content` der [Endnoten](#endnoten)

Auch Titel und Untertitel können HTML-Auszeichnungen (z. B. Kursivschrift) sowie – wenn „Soft Hyphens hinzufügen“ in den Projekteinstellungen aktiv ist – unsichtbare Trennhilfen enthalten. Die Standard-Templates geben sie deshalb ebenfalls mit `{{{…}}}` aus.

### Sprachcodes

Sprachen (`metadata.languages`, `lang` bei Abschnitten und Biografien) werden als BCP-47-Sprachcode mit Region ausgegeben, z. B. `de-DE`, `en-US` oder `fr-FR`. Vergleichen lässt sich der Code mit dem Standard-Helper `eq` bzw. dem Publish-Goods-Helper [`contains`](./verfuegbare_helper.md#contains):

```handlebars
{{#if (contains metadata.languages "de-DE")}}Das Buch enthält deutsche Inhalte.{{/if}}
```

### Personen: `Person` oder `NameString`

Autor:innen und Herausgeber:innen (`authors`, `editors`) sind Listen, deren Einträge **entweder** eine vollständige Person **oder** ein frei eingegebener Name sein können. Jeder Eintrag enthält genau eines von beiden Feldern:

| Feld         | Typ    | Beschreibung                                                           |
|--------------|--------|------------------------------------------------------------------------|
| `Person`     | Objekt | Eine Person mit Namen, Kennungen und Biografien ([Person](#person))    |
| `NameString` | Text   | Ein frei eingegebener Name, z. B. `Max Mustermann`                     |

Beim Durchlaufen der Liste muss deshalb geprüft werden, welcher der beiden Fälle vorliegt:

```handlebars
{{#each metadata.authors}}
    {{#if Person}}
        {{Person.first_names}} {{Person.last_names}}
    {{/if}}
    {{#if NameString}}
        {{NameString}}
    {{/if}}
{{/each}}
```

### Schleifen und `../`

Innerhalb von `{{#each}}` oder `{{#with}}` zeigen Feldnamen auf das jeweilige Element. Auf Felder der äußeren Ebene greift man mit `../` zu, z. B. `{{../metadata.title}}`. Weitere Informationen stehen in der [Handlebars-Dokumentation](https://handlebarsjs.com/guide/builtin-helpers.html#each).

---

## `metadata`

Metadaten des gesamten Buches.

| Feld              | Typ                                                         | Beschreibung                                                                 |
|-------------------|-------------------------------------------------------------|------------------------------------------------------------------------------|
| `title`           | Text                                                        | Titel des Buches                                                             |
| `subtitle`        | Text, *optional*                                            | Untertitel                                                                   |
| `authors`         | Liste von [Personen](#personen-person-oder-namestring)      | Autor:innen des Buches. Enthält die im Projekt eingetragenen Autor:innen, ergänzt um alle Autor:innen, die in Abschnitten (auch Unterabschnitten) genannt werden. Doppelte Einträge werden entfernt. |
| `editors`         | Liste von [Personen](#personen-person-oder-namestring)      | Herausgeber:innen. Wird wie `authors` um die Herausgeber:innen aus den Abschnitten ergänzt. |
| `web_url`         | Text, *optional*                                            | URL zu einer Webversion des Buches oder einer Referenz                       |
| `identifiers`     | Liste von [Identifiern](#identifier), *optional*            | Kennungen des Buches, z. B. ISBN oder DOI                                    |
| `published`       | [Datum](#datum), *optional*                                 | Veröffentlichungsdatum                                                       |
| `languages`       | Liste von Sprachcodes, *optional*                           | Sprachen des Buches, z. B. `["de-DE", "en-US"]`                              |
| `number_of_pages` | Zahl, *optional*                                            | Seitenzahl des Buches                                                        |
| `short_abstract`  | Text, *optional*                                            | Kurze Zusammenfassung                                                        |
| `long_abstract`   | Text, *optional*                                            | Lange Zusammenfassung                                                        |
| `keywords`        | Liste von [Schlagwörtern](#schlagwort), *optional*          | Schlagwörter des Buches                                                      |
| `ddc`             | Text, *optional*                                            | Klassen der Dewey-Dezimalklassifikation (DDC), z. B. `340`                   |
| `license`         | [Lizenz](#lizenz), *optional*                               | Lizenz des Buches                                                            |
| `series`          | Text, *optional*                                            | Reihe, zu der das Buch gehört                                                |
| `volume`          | Text, *optional*                                            | Band innerhalb der Reihe                                                     |
| `edition`         | Text, *optional*                                            | Auflage                                                                      |
| `publisher`       | Text, *optional*                                            | Verlag                                                                       |
| `custom_fields`   | Objekt                                                      | Benutzerdefinierte Felder ([Benutzerdefinierte Felder](#benutzerdefinierte-felder)) |

**Beispiel:**

```handlebars
<h1>{{{metadata.title}}}</h1>
{{#if metadata.edition}}<p>{{metadata.edition}}. Auflage</p>{{/if}}
{{#if metadata.publisher}}<p>Verlag: {{metadata.publisher}}</p>{{/if}}
```

### Person

Ist ein Eintrag in `authors` oder `editors` eine `Person`, stehen folgende Felder zur Verfügung:

| Feld          | Typ                                            | Beschreibung                                      |
|---------------|------------------------------------------------|---------------------------------------------------|
| `id`          | Text (UUID), *optional*                        | Eindeutige ID der Person                          |
| `first_names` | Text, *optional*                               | Vorname(n)                                        |
| `last_names`  | Text                                           | Nachname(n)                                       |
| `orcid`       | [Identifier](#identifier), *optional*          | ORCID der Person                                  |
| `gnd`         | [Identifier](#identifier), *optional*          | GND-Kennung der Person                            |
| `ror`         | [Identifier](#identifier), *optional*          | ROR-Kennung (Research Organization Registry)      |
| `bios`        | Liste von [Biografien](#biografie), *optional* | Biografien der Person, ggf. in mehreren Sprachen  |

**Beispiel:**

```handlebars
{{#each metadata.authors}}
    {{#if Person}}
        <p class="author">{{Person.first_names}} {{Person.last_names}}</p>
        {{#if Person.orcid}}<p>ORCID: {{Person.orcid.value}}</p>{{/if}}
    {{/if}}
{{/each}}
```

### Biografie

Eintrag in `Person.bios`.

| Feld      | Typ                    | Beschreibung                         |
|-----------|------------------------|--------------------------------------|
| `content` | Text                   | Text der Biografie                   |
| `lang`    | Sprachcode, *optional* | Sprache der Biografie, z. B. `de-DE` |

Hat eine Person Biografien in mehreren Sprachen, kann die passende ausgewählt werden:

```handlebars
{{#each Person.bios}}
    {{#if (eq lang "de-DE")}}<p class="bio">{{content}}</p>{{/if}}
{{/each}}
```

### Identifier

Eine Kennung wie ISBN, DOI oder ORCID. Wird u. a. in `metadata.identifiers`, `Person.orcid` und `sections[].metadata.identifiers` verwendet.

| Feld              | Typ                     | Beschreibung                                                                       |
|-------------------|-------------------------|------------------------------------------------------------------------------------|
| `id`              | Text (UUID), *optional* | Eindeutige ID des Identifiers                                                      |
| `name`            | Text                    | Anzeigename, z. B. `ISBN`. Wurde kein eigener Name vergeben, entspricht er dem Typ. |
| `value`           | Text                    | Wert der Kennung                                                                   |
| `identifier_type` | Text oder Objekt        | Typ der Kennung (siehe unten)                                                      |

`identifier_type` ist einer der Texte `DOI`, `ISBN`, `ISSN`, `URL`, `URN`, `ORCID`, `ROR` oder `GND`. Bei einem benutzerdefinierten Typ ist es stattdessen ein Objekt mit dem Feld `Other`, das den Namen des Typs enthält.

```handlebars
{{#each metadata.identifiers}}
    {{#if (eq identifier_type "ISBN")}}
        <p>ISBN: {{value}}</p>
    {{else if identifier_type.Other}}
        <p>{{identifier_type.Other}}: {{value}}</p>
    {{/if}}
{{/each}}
```

Wenn nur Bezeichnung und Wert angezeigt werden sollen, genügt `{{name}} {{value}}`.

### Schlagwort

Eintrag in `metadata.keywords`.

| Feld    | Typ                                   | Beschreibung                |
|---------|---------------------------------------|-----------------------------|
| `title` | Text                                  | Schlagwort                  |
| `gnd`   | [Identifier](#identifier), *optional* | GND-Kennung des Schlagworts |

### Datum

Veröffentlichungsdaten (`metadata.published` und `sections[].metadata.published`) werden bereits in mehreren Formen aufbereitet, damit in Templates keine Berechnungen nötig sind.

| Feld                 | Typ                | Beschreibung                                    |
|----------------------|--------------------|-------------------------------------------------|
| `year`               | Zahl               | Jahr, z. B. `2026`                              |
| `month`              | Zahl, *optional*   | Monat (1–12)                                    |
| `month_leading_zero` | Text, *optional*   | Monat mit führender Null, z. B. `02`            |
| `month_name`         | Objekt, *optional* | Monatsname als Schalter (siehe unten)           |
| `day`                | Zahl, *optional*   | Tag des Monats (1–31)                           |
| `day_leading_zero`   | Text, *optional*   | Tag mit führender Null, z. B. `05`              |
| `day_weekday`        | Objekt, *optional* | Wochentag als Schalter (siehe unten)            |

`month_name` hat die Felder `january`, `february`, `march`, `april`, `may`, `june`, `july`, `august`, `september`, `october`, `november` und `december`. Genau eines davon ist `true`, alle anderen sind `false`.

`day_weekday` hat die Felder `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday` und `sunday`. Auch hier ist genau eines `true`.

Dadurch lassen sich Monats- und Wochentagsnamen in der gewünschten Sprache ausgeben:

```handlebars
{{#with metadata.published}}
    {{#if day_weekday.thursday}}Donnerstag, {{/if}}
    {{day}}.
    {{#if month_name.february}}Februar{{/if}}
    {{#if month_name.march}}März{{/if}}
    {{year}}
{{/with}}
```

Rein numerisch (z. B. `05.02.2026`) geht es mit den Feldern mit führender Null:

```handlebars
{{metadata.published.day_leading_zero}}.{{metadata.published.month_leading_zero}}.{{metadata.published.year}}
```

### Lizenz

`metadata.license` ist `null`, wenn keine Lizenz festgelegt wurde. Andernfalls ist genau eines der Felder `true` bzw. – bei einer eigenen Lizenz – `other` nicht leer:

| Feld            | Typ           | Beschreibung                                                             |
|-----------------|---------------|--------------------------------------------------------------------------|
| `CC0`           | Wahrheitswert | CC0 1.0 (Public Domain)                                                  |
| `CC_BY_4`       | Wahrheitswert | CC BY 4.0                                                                |
| `CC_BY_SA_4`    | Wahrheitswert | CC BY-SA 4.0                                                             |
| `CC_BY_ND_4`    | Wahrheitswert | CC BY-ND 4.0                                                             |
| `CC_BY_NC_4`    | Wahrheitswert | CC BY-NC 4.0                                                             |
| `CC_BY_NC_SA_4` | Wahrheitswert | CC BY-NC-SA 4.0                                                          |
| `CC_BY_NC_ND_4` | Wahrheitswert | CC BY-NC-ND 4.0                                                          |
| `other`         | Text          | Freitext einer eigenen Lizenz. Bei allen Creative-Commons-Lizenzen leer. |

```handlebars
{{#if metadata.license}}
    {{#if metadata.license.CC_BY_4}}
        <p>Dieses Werk ist unter CC BY 4.0 lizenziert.</p>
    {{/if}}
    {{#if metadata.license.other}}
        <p>{{metadata.license.other}}</p>
    {{/if}}
{{/if}}
```

### Benutzerdefinierte Felder

`metadata.custom_fields` enthält die im Projekt angelegten benutzerdefinierten Felder als Objekt. Die Schlüssel sind die Namen der Felder. Die Werte können Text, Zahl, Wahrheitswert, Liste oder ein verschachteltes Objekt sein.

Ein einzelnes Feld wird direkt über seinen Namen angesprochen:

```handlebars
{{metadata.custom_fields.isbn_print}}
```

Enthält der Name Leerzeichen oder Sonderzeichen wie `-`, muss er in eckige Klammern gesetzt werden:

```handlebars
{{metadata.custom_fields.[mein-feld]}}
```

Ist ein Feld nicht vorhanden, ist das Ergebnis leer; mit `{{#if}}` lässt sich das prüfen. Alle Felder lassen sich mit `@key` durchlaufen – die Reihenfolge ist dabei nicht festgelegt:

```handlebars
{{#each metadata.custom_fields}}
    <dt>{{@key}}</dt><dd>{{this}}</dd>
{{/each}}
```

---

## `settings`

Projekteinstellungen. Das Feld ist `null`, wenn für das Projekt keine Einstellungen vorhanden sind. Zugriffe wie `{{settings.cover_image_path}}` sind dann trotzdem gefahrlos möglich und ergeben einen leeren Text.

| Feld                            | Typ                     | Beschreibung                                                                                   |
|---------------------------------|-------------------------|------------------------------------------------------------------------------------------------|
| `toc_enabled`                   | Wahrheitswert           | `true`, wenn ein Inhaltsverzeichnis gewünscht ist                                              |
| `csl_style`                     | Text, *optional*        | ID des gewählten Zitierstils (CSL)                                                             |
| `csl_language_code`             | Text, *optional*        | Sprachcode, der für die Formatierung der Zitate gewählt wurde                                  |
| `metadata_page_additional_html` | Text (HTML), *optional* | Zusätzliches HTML für die Metadatenseite, mit `{{{…}}}` ausgeben. In der aktuellen Datenbankanbindung wird dieses Feld nicht gespeichert und ist daher in der Regel `null`. |
| `cover_image_path`              | Text, *optional*        | Dateiname des Titelbilds (Vorderseite) im Ordner `uploads/`                                    |
| `backcover_image_path`          | Text, *optional*        | Dateiname des Bildes für die Rückseite im Ordner `uploads/`                                    |
| `add_soft_hyphens`              | Wahrheitswert           | `true`, wenn Soft Hyphens (Trennhilfen) aktiviert sind. Sie sind bereits in Titel und Texte eingefügt. |

Hochgeladene Dateien des Projekts stehen beim Rendern im Ordner `uploads/` zur Verfügung:

```handlebars
{{#if settings.cover_image_path}}
    <img src="uploads/{{settings.cover_image_path}}" alt="Cover">
{{/if}}
```

---

## `sections`

Liste aller Abschnitte (Kapitel) des Buches in der Reihenfolge des Projekts. Abschnitte können Unterabschnitte enthalten, die dieselbe Struktur haben.

| Feld             | Typ                                                    | Beschreibung                                                            |
|------------------|--------------------------------------------------------|-------------------------------------------------------------------------|
| `id`             | Text (UUID)                                            | Eindeutige ID des Abschnitts, z. B. als Anker (`id="{{id}}"`)           |
| `metadata`       | Objekt                                                 | Metadaten des Abschnitts ([Abschnittsmetadaten](#abschnittsmetadaten))  |
| `children`       | Liste von [Inhaltsblöcken](#inhaltsblöcke)             | Inhalt des Abschnitts                                                   |
| `sub_sections`   | Liste von Abschnitten                                  | Unterabschnitte (gleiche Struktur wie `sections`)                       |
| `visible_in_toc` | Wahrheitswert                                          | `true`, wenn der Abschnitt im Inhaltsverzeichnis erscheinen soll        |
| `endnotes`       | Liste von [Endnoten](#endnoten)                        | Endnoten des Abschnitts                                                 |

Da Unterabschnitte beliebig tief verschachtelt sein können, bietet sich ein Partial an, das sich selbst aufruft. Partials werden über ihren Pfad relativ zum Render-Verzeichnis angesprochen; die Dateien aus dem `assets`-Ordner des Templates liegen dort unter `global_assets/`:

```handlebars
{{!-- assets/partials/section.hbs.html --}}
<section id="{{id}}">
    <h1>{{{metadata.title}}}</h1>
    {{#each children}}{{{html}}}{{/each}}
    {{#each sub_sections}}{{> global_assets/partials/section}}{{/each}}
</section>
```

Aufruf aus dem Haupttemplate:

```handlebars
{{#each sections}}{{> global_assets/partials/section}}{{/each}}
```

### Abschnittsmetadaten

`sections[].metadata`

| Feld                          | Typ                                                    | Beschreibung                                             |
|-------------------------------|--------------------------------------------------------|----------------------------------------------------------|
| `title`                       | Text                                                   | Titel des Abschnitts                                     |
| `subtitle`                    | Text, *optional*                                       | Untertitel des Abschnitts                                |
| `toc_title_subtitle_override` | Text, *optional*                                       | Alternativer Titel/Untertitel für das Inhaltsverzeichnis |
| `authors`                     | Liste von [Personen](#personen-person-oder-namestring) | Autor:innen des Abschnitts                               |
| `editors`                     | Liste von [Personen](#personen-person-oder-namestring) | Herausgeber:innen des Abschnitts                         |
| `web_url`                     | Text, *optional*                                       | URL zu einer Webversion oder Referenz des Abschnitts     |
| `identifiers`                 | Liste von [Identifiern](#identifier)                   | Kennungen des Abschnitts (z. B. DOI), ggf. leer          |
| `published`                   | [Datum](#datum), *optional*                            | Veröffentlichungsdatum des Abschnitts                    |
| `lang`                        | Sprachcode, *optional*                                 | Sprache des Abschnitts, z. B. `de-DE`                    |

Anders als `metadata.identifiers` des Buches ist `identifiers` bei Abschnitten nie `null`, sondern eine (ggf. leere) Liste.

### Inhaltsblöcke

`sections[].children` – der eigentliche Inhalt eines Abschnitts. Jeder Block ist bereits zu HTML gerendert.

| Feld         | Typ         | Beschreibung                                                           |
|--------------|-------------|------------------------------------------------------------------------|
| `id`         | Text        | ID des Blocks                                                          |
| `block_type` | Text        | Typ des Blocks (siehe unten)                                           |
| `html`       | Text (HTML) | Der fertig gerenderte Block. **Mit `{{{html}}}` ausgeben.**            |

Mögliche Werte für `block_type`:

| Wert        | Beschreibung | Erzeugtes HTML                                                                                      |
|-------------|--------------|-----------------------------------------------------------------------------------------------------|
| `Paragraph` | Absatz       | `<p>`                                                                                               |
| `Heading`   | Überschrift  | `<h1>` bis `<h6>`, je nach Ebene                                                                    |
| `List`      | Liste        | `<ol>` (nummeriert) oder `<ul>`                                                                     |
| `Quote`     | Zitat        | `<blockquote>` mit Absatz und `<footer>` für die Quellenangabe; Klasse `align-…` für die Ausrichtung |
| `Image`     | Bild         | `<img>` mit eingebettetem Bild (Base64). Lässt sich das Bild nicht laden, ist `html` leer.          |
| `Raw`       | Eigenes HTML | Das im Editor eingegebene HTML, unverändert                                                         |

Im einfachsten Fall werden alle Blöcke der Reihe nach ausgegeben:

```handlebars
{{#each children}}
    {{{html}}}
{{/each}}
```

Einzelne Blocktypen lassen sich mit `eq` gesondert behandeln:

```handlebars
{{#each children}}
    {{#if (eq block_type "Heading")}}
        <div class="heading-wrapper">{{{html}}}</div>
    {{else}}
        {{{html}}}
    {{/if}}
{{/each}}
```

Mit dem Helper `initial_letter` lässt sich z. B. ein Initial am Anfang eines Absatzes darstellen: `{{initial_letter html "PTSerif"}}`.

### Endnoten

`sections[].endnotes` – die Endnoten (Fußnoten und Zitate) des Abschnitts, nummeriert in der Reihenfolge ihres Auftretens.

| Feld      | Typ         | Beschreibung                                                  |
|-----------|-------------|---------------------------------------------------------------|
| `num`     | Zahl        | Laufende Nummer der Endnote innerhalb des Abschnitts (ab 1)   |
| `id`      | Text (UUID) | Eindeutige ID der Endnote, z. B. als Anker                    |
| `content` | Text (HTML) | Inhalt der Endnote. **Mit `{{{content}}}` ausgeben.**         |

```handlebars
{{#if endnotes}}
    <ol class="endnotes">
        {{#each endnotes}}
            <li id="note-{{id}}">{{{content}}}</li>
        {{/each}}
    </ol>
{{/if}}
```

---

## Vollständiges Beispiel

Ein Template, das Titel, Cover, Autor:innen und alle Kapitel ausgibt:

```handlebars
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="utf-8">
    <title>{{metadata.title}}</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    {{#if settings.cover_image_path}}
        <img src="uploads/{{settings.cover_image_path}}" alt="Cover">
    {{/if}}

    <h1>{{{metadata.title}}}</h1>
    {{#if metadata.subtitle}}<h2>{{{metadata.subtitle}}}</h2>{{/if}}

    {{#each metadata.authors}}
        {{#if Person}}<p>{{Person.first_names}} {{Person.last_names}}</p>{{/if}}
        {{#if NameString}}<p>{{NameString}}</p>{{/if}}
    {{/each}}

    {{#if metadata.web_url}}{{qrcode metadata.web_url}}{{/if}}

    {{#each sections}}
        <section id="{{id}}">
            <h1>{{{metadata.title}}}</h1>
            {{#each children}}{{{html}}}{{/each}}
            {{#each endnotes}}<p id="note-{{id}}">{{num}}. {{{content}}}</p>{{/each}}
        </section>
    {{/each}}
</body>
</html>
```
