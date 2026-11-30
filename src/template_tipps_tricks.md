# Tipps & Tricks
Hier einige Tipps und Beispielcode für häufige Anwendungsfälle.

## Fußnotenzahl mit letztem Zeichen zusammenhalten
Insbesondere nach einem Satzzeichen kann es vorkommen, dass die Zahl einer Fuß- oder Endnote alleine in die nächste Zeile rutscht.
Hier hilft das Unicode-Symbol U+2060.

```css
/* U+2060 (word joiner) before every note number: no line break between the text and the number */
.footnote::footnote-call {
    content: "\2060" counter(footnote);
}
sup.endnote::before {
    content: "\2060";
}
```

## Cover / Backcover haben weißen Rand
Hier hilft ein manueller margin: 0 auf dem body:
```css
body {
	margin: 0;
}

```

## Kopf- und Fußzeilen & unterschiedliche Seitenränder
Mit der @page Notation können verschiedene "Musterseiten" definiert werden.
Diese können dann unterschiedliche Seitenränder und Kopf- und Fußzeilen haben.

```css
/* Standard Seite */
@page {
    /* Festlegen der Seitengröße */
    size: 12.8cm 19.6cm;
    /* Festlegen der Seitenränder */
    margin: 2.1cm 1.8617cm 2.5cm;
    /* Erhöhung des Seiten Counter auf jeder Seite */
    counter-increment: page;
}
/* Alle linken Seiten */
@page:left {
    @bottom-left {
	/* Unten links: Seitenzahl anzeigen */
        content: counter(page);
        font-size: 8pt;
    }
}
/* Alle rechten Seiten */
@page:right {
    @bottom-right {
        content: counter(page);
        font-size: 8pt;
    }
}
/* Benannte Seite "NoFooter". Muss explizit mit page: NoFooter zugewiesen werden.*/
@page NoFooter {
    @bottom-center {
        content: "";
    }
    @bottom-left {
        content: "";
    }
    @bottom-right {
        content: "";
    }
}
/* Benannte Seite "Footer". Wird genutzt um wieder "umzuschalten" von NoFooter auf den Standard.*/
@page Footer{
}
body{
    page: NoFooter;
    margin: 0;
}
/* Eine Klasse die z.B. auf einem div für ein Kapitel genutzt wird.*/
.chapter{
    page: Footer;
}
```

## Dynamische Kopfzeile / Fußzeile (Running Header / Footer)
Möchte man den Titel des Kapitels in die Kopfzeile bringen, muss man ein HTML-Element mit dem Inhalt erstellen und dann die position auf running setzen:
```html
{{#each sections}}
	<!-- running_title wird zurückgesetzt, damit keine Kopfzeile auf der Kapitel-Titelseite angezeigt wird. -->
	<span class="running_title"></span>
	<div class="chapter_titlepage">
		<h1>{{metadata.title}}</h1>
	</div>
	<div class="chapter">
		<!-- Zu Beginn des Kapitels wird der running title gesetzt -->
		<span class="running_title">{{metadata.title}}</span>
	</div>
{{/each}}
```
```css
.running_title{
    /* Statt an der eigentlichen Position wird der running_title als header1 "gespeichert".*/ 
    position: running(header1);
    font-size: 0.6rem;
    display: block;
}
@page {
	@top-center {
		/* Der Inhalt der Kopfzeile wird auf das eben definierte Element header1 gesetzt.*/
		content: element(header1);
	}
}
```

## Silbentrennung steuern
Für Templates, die weasyprint für die PDF Erzeugung nutzen:

Die properties "hyphens", "hyphenate-character", "hyphenate-limit-chars" und "hyphenate-limit-zone" werden unterstützt.
```css
.chapter{
    hyphenate-limit-chars: 1 4 3;
    /* Automatische Silbentrennung aktivieren. Hierfür muss das Element die lang gesetzt haben!*/
    hyphens: auto;
    -epub-hyphens: auto;
    -webkit-hyphens: auto;
    -moz-hyphens: auto;
    -ms-hyphens: auto;
}
```
