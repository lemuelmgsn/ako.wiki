# Web Animations Today and Tomorrow

**Link:** [https://youtu.be/UcXWY057YuQ](https://youtu.be/UcXWY057YuQ)

## Waar gaat de video over?

In deze talk van Bramus Van Damme (Chrome Developer Relations) krijg je een uitgebreid overzicht van moderne webanimaties. Hij laat zien hoe subtiele animaties bijdragen aan betere UX, welke nieuwe CSS-functies beschikbaar zijn, en hoe je deze kunt toepassen met performance en toegankelijkheid in gedachten. Nieuwe features zoals `@starting-style`, `interpolate-size`, scroll-driven animations en view transitions komen aan bod.

## Wat heb ik geleerd?

- **@starting-style (CSS)**: Hiermee kun je de *beginwaarden* van animaties declareren, zelfs voordat het element zichtbaar is. Ondersteund sinds Chrome 116 en Safari 17.5.

- **interpolate-size**: Maakt het mogelijk om tussen vaste waardes en intrinsieke waardes (`auto`, `max-content`) te animeren. Dit opent eindelijk de deur naar vloeiende `width` en `height`-transities tussen bijvoorbeeld `100px` en `fit-content`.

- **scroll-driven animations**: Animaties die hun voortgang baseren op scrollgedrag. Handig voor het animeren van elementen bij scroll binnen of buiten het viewport. Ondersteund in Chrome en Safari TP. Demo’s en uitleg staan op [scroll-driven-animations.style](https://scroll-driven-animations.style).

- **view transitions**:
  - Maakt soepele transities mogelijk tussen UI-staten of pagina's.
  - Werkt via `document.startViewTransition()` of gewoon via een link tussen pagina’s.
  - Nieuwe features zoals `view-transition-name: match-element`, `attr()` ondersteuning en automatisch gegenereerde transition-names.
  - Ondersteund in Chrome en Safari, Firefox volgt binnen Interop 2025.

- **Nested view transition groups**: Hiermee kunnen view transitions binnen een container beperkt worden tot dat specifieke element — ideaal voor complexe UIs.

- **Scoped transitions** (in ontwikkeling): Start een transition op een specifiek DOM-element i.p.v. de hele pagina. Hierdoor kunnen meerdere transitions tegelijk bestaan zonder elkaar te beïnvloeden.

- **Toegankelijkheid**: Gebruik `prefers-reduced-motion` om gebruikers met bewegingsgevoeligheid tegemoet te komen. Verminder dan bijv. animatieafstand, gebruik `cross-fade` i.p.v. beweging.

- **Performance & UX**: Animaties moeten snel (100–300ms) en intuïtief zijn, met goede easing-curves (zoals `ease-out` bij binnenkomst, `ease-in` bij vertrek).

## Voorbeeldcode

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

```css
:root {
  interpolate-size: allow-keywords;
}

button:hover {
  width: max-content;
  transition: width 200ms ease;
}
```

## Wat vind ik interessant?

De combinatie van performance, UX én toegankelijkheid maakt dit een sterke presentatie. Het laat zien hoe CSS zich ontwikkelt richting fijnmazige controle over animaties, zonder dat je hoeft terug te vallen op zwaardere JS-oplossingen. Vooral de interpolatie van intrinsieke waarden en view transitions met automatisch gegenereerde namen maken het bouwen van moderne animatie-ervaringen veel eenvoudiger.

## Wat betekent dit voor mijn ontwikkeling?

Ik ga experimenteren met `@starting-style`, `interpolate-size` en scroll-driven animations in mijn eigen projecten. De integratie met bestaande platform-API's voelt robuust aan en motiveert om minder JS-heavy oplossingen te gebruiken. Ook ben ik me bewuster geworden van hoe ik animaties toegankelijk en performant kan houden.

---

> “The tools are in your hands, and the web is your canvas.” – Bramus
