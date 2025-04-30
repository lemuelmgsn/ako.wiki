# Minimal CSS-only blurry image placeholders

**Link:** [https://leanrada.com/notes/css-only-lqip](https://leanrada.com/notes/css-only-lqip)

## Waar gaat de blogpost over?

De blogpost beschrijft hoe je een LQIP (Low-Quality Image Placeholder) kunt maken met alleen CSS. Normaal gebruik je JavaScript of extra HTML-elementen voor zo'n wazige afbeelding, maar hier gebeurt alles binnen de `img`-tag zelf met een enkele custom property:

```html
<img src="…" style="--lqip:192900">
```

Die `--lqip` bevat een integer die in CSS wordt omgezet naar een wazige achtergrond via `radial-gradient` en `calc()`. Dit is dus een volledig CSS-only oplossing, zonder extra DOM of scripts.

## Wat heb ik geleerd?

Ik heb geleerd dat je verrassend veel kunt doen met alleen CSS — zelfs iets complex als het genereren van wazige placeholders. Door bit-informatie op te slaan in een enkele getalwaarde kun je die ontcijferen en omzetten in kleurvlakken. Het maakt slim gebruik van `background-image`, `radial-gradient`, en `var()`.

Ook interessant: de LQIP verdwijnt automatisch zodra de afbeelding is geladen, zonder extra logica.

## Voorbeeld

```html
<img
  src="/example.webp"
  width="300"
  height="200"
  style="--lqip:10531555"
/>
```

En de CSS (samengevat):

```css
img {
  background-image: radial-gradient(... based on var(--lqip));
  background-size: cover;
  object-fit: cover;
}
```

Je hoeft dus geen aparte LQIP-afbeelding te genereren en geen `loading="lazy"` of JavaScript toe te voegen.

## Wat vind ik interessant?

Ik vind het bijzonder hoe veel data je kunt 'verstoppen' in één enkele CSS custom property. Ook de creativiteit om CSS-functies zoals `calc()` en `gradient` op zo’n slimme manier in te zetten, inspireert me.

Daarnaast spreekt het me aan dat deze oplossing perfect is voor performance: geen extra requests, geen scripts, geen dependencies.

## Wat betekent dit voor mijn ontwikkeling?

Deze ontdekking versterkt mijn waardering voor CSS als programmeertaal — niet alleen voor styling, maar ook voor visuele logica. Ik ga deze techniek meenemen in projecten waarbij performance belangrijk is, of waar ik zonder JavaScript een net effect wil bereiken. Het motiveert me om vaker af te vragen: “Kan dit ook met alleen CSS?”
