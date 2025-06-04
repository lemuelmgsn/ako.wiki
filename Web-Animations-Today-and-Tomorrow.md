# Web Animations Today and Tomorrow

**Link:** [https://youtu.be/UcXWY057YuQ](https://youtu.be/UcXWY057YuQ)

## Waar gaat de video over?

In deze talk van Bramus Van Damme (Chrome Developer Relations Engineer bij Google) krijg je een uitgebreid overzicht van moderne animatietechnieken op het web. De video is bedoeld voor ontwikkelaars die animaties willen gebruiken om gebruikers beter te begeleiden, te informeren of simpelweg de interface plezieriger te maken. Bramus laat niet alleen bestaande tools zien zoals CSS transitions en Web Animations API, maar introduceert ook nieuwe CSS-features zoals `@starting-style`, `interpolate-size`, scroll-driven animations en view transitions.

## Wat heb ik geleerd?

### Subtiele animaties verbeteren UX
- Animaties helpen bij het aanduiden van statusveranderingen, geven feedback, voorkomen desoriëntatie en versterken signifiers (volgens onderzoek van Nielsen Norman Group).
- Ze moeten altijd unobtrusive zijn, kort en respectvol voor gebruikers met `prefers-reduced-motion`.

### CSS @starting-style
- Met `@starting-style` kun je animaties starten vanuit een toestand *voordat* een element zichtbaar is.
- Geschikt voor het animeren van componenten zoals modals of dialogs die initieel niet gerenderd worden.
- Ondersteund sinds Chrome 116, Safari 17.5. Firefox werkt eraan.

### CSS Interpolate-size
- Tot voor kort kon je niet animeren van `100px` naar `max-content`. Nu kan dat wél met `interpolate-size: allow-keywords`.
- Werkt voor waarden als `auto`, `min-content`, `fit-content`, `max-content`.
- Optioneel te activeren op `:root` of specifieke subtree.

### Scroll-driven animations
- Nieuwe techniek waarbij je een animatie koppelt aan scrollprogressie.
- Hiermee kun je elementen laten binnenkomen bij scroll of headers dynamisch laten verkleinen.
- Beschikbaar in Chrome 115+, Safari Technology Preview. Firefox werkt aan ondersteuning.
- Tooling + uitleg beschikbaar op [scroll-driven-animations.style](https://scroll-driven-animations.style).

### View Transitions
- Maakt soepele overgangen tussen UI-staten mogelijk via snapshots.
- Ondersteunt zowel same-document als cross-document navigaties.
- Kan getriggerd worden met `document.startViewTransition()` of gewoon via een `<a>`-link.
- Ondersteund in Chrome en Safari, Firefox volgt via Interop 2025.

### Nieuwe View Transition Features
- `view-transition-name: match-element`: automatische naamgeneratie voor snapshots.
- `attr()` functie: je kunt transition-namen dynamisch ophalen uit attributen zoals `id`.
- `view-transition-class`: class targeting voor snapshots.
- Nested view transition groups: snapshots van child-elementen kunnen correct geclipt worden binnen parents.
- Scoped transitions (experimenteel): transitions alleen op een specifiek element i.p.v. hele document.

### Best Practices voor animaties
- **Duur**: 100–300ms voor meest interacties, 300–400ms voor grote layout-shifts.
- **Easing**: gebruik altijd easing curves. `ease-out` voor binnenkomst, `ease-in` voor vertrek. Vermijd `linear`.
- **Toegankelijkheid**: gebruik `prefers-reduced-motion` om motion voor gevoelige gebruikers te beperken.
- **Consistentie**: bijv. dialogs altijd fade+scale in/out met backdrop sync.

## Voorbeeldcode

### @starting-style met dialog
```css
@starting-style {
  dialog {
    opacity: 0;
    transform: scale(0.9);
  }
}

.dialog {
  transition: opacity 300ms ease-out, transform 300ms ease-out;
  opacity: 1;
  transform: scale(1);
}
```

### Interpolate-size met hover
```css
:root {
  interpolate-size: allow-keywords;
}

button:hover {
  width: max-content;
  transition: width 200ms ease;
}
```

### Scroll-driven animation voorbeeld
```css
@scroll-timeline myTimeline {
  source: auto;
  scroll-offsets: start 0%, end 100%;
}

.image {
  animation: fadeIn linear both;
  animation-timeline: myTimeline;
}
```

## Wat vind ik interessant?

De talk laat zien hoe modern CSS zich ontwikkelt naar animatie als *volwaardige* ontwerptool, zonder noodzaak voor JS-libraries. De combinatie van `@starting-style`, `interpolate-size`, en view transitions geeft veel controle over state changes. Vooral het feit dat browsers steeds beter samenwerken (Interop) is veelbelovend voor brede inzetbaarheid.

De link naar [scroll-driven-animations.style](https://scroll-driven-animations.style) is een handige centrale plek om demos, tools en tutorials te vinden. Ook de nuance tussen entry/exit-durations en easing-curves maakt deze talk praktisch toepasbaar.

## Wat betekent dit voor mijn ontwikkeling?

Deze video motiveert me om:
- Complexe animaties vaker met native CSS te bouwen i.p.v. met JS of libraries.
- Nieuwe specs (zoals `interpolate-size` of scoped transitions) op de voet te volgen.
- Betere UX-beslissingen te nemen met motion (denk aan `prefers-reduced-motion`, timing, consistentie).
- View transitions toe te passen in zowel kleine component-wissels als multi-page navigaties.

> “The tools are in your hands, and the web is your canvas.” – Bramus
