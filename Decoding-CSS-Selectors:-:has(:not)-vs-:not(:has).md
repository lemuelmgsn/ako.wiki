# [Decoding CSS Selectors: :has(:not) vs :not(:has)](https://polypane.app/blog/decoding-css-selectors-has-not-vs-not-has/?utm_source=CSS-Weekly&utm_medium=newsletter&utm_campaign=issue-606-february-19-2025)

## Wat je kunt leren uit deze blogpost:

CSS-selectors zoals `:is()`, `:not()` en `:has()` zijn krachtige tools om specifieke elementen te selecteren. In deze blogpost laat Polypane zien hoe je deze selectors kunt combineren en onderzoeken ze het verschil tussen `:has(:not())` en `:not(:has())` en hoe deze selectors elementen kunnen selecteren op basis van de aanwezigheid of afwezigheid van bepaalde elementen.

## Voorbeeld

```
<div class="card">
  <p>Text without an image.</p>
</div>

<div class="card">
  <img src="image.jpg" alt="An image">
  <p>Text with an image.</p>
</div>
```

- `:has(:not(img))` selecteert alle `.card` elementen die een niet-`img` kind bevatten (dus beide `.card` elementen in het voorbeeld).
- `:not(:has(img))` selecteert alleen `.card` elementen die geen `img` bevatten (dus alleen de tweede `.card`).


## Waarom is dit handig?

Het gebruiken van `:has(:not())` en `:not(:has())` heeft meerdere voordelen:

- **Gerichte selectie zonder extra classes**: Je kunt elementen selecteren op basis van hun inhoud zonder hiervoor extra classes toe te voegen.
- **Minder afhankelijkheid van JavaScript**: Stijlen kunnen dynamisch worden toegepast zonder dat er extra JavaScript voor nodig is.
- **Flexibeler dynamische content kunnen stijlen**: CSS past zich automatisch aan wanneer de inhoud verandert zonder dat je de structuur hoeft aan te passen. 


## Wat heb ik geleerd?

Na het lezen en het analyseren van deze blogpost heb ik het volgende hieruit geleerd:

- Hoe `:has()`, `:not()`, en combinaties ervan werken.
- Hoe CSS selectors impliciete universele selectors (`*`) kunnen bevatten..
- Hoe je CSS selectors kunt gebruiken om dynamische content beter te stijlen.

## Wat vind ik interessant?

- De manier waarop `:has()` en `:not()` samenwerken om selecties te verfijnen.
- Hoe CSS zonder extra klassen kan bepalen welke elementen zichtbaar zijn.
- Hoe deze technieken helpen om minder afhankelijk te zijn van JavaScript.

## Wat betekent dit voor mijn ontwikkeling?

- Dit inzicht helpt me bij het schrijven van complexe en efficiente CSS.
- Het helpt me om selectors strategischer toe te passen.
- Het vergroot mijn begrip van CSS en selectors, wat nuttig is bij het werken met complexe UI-componenten.
