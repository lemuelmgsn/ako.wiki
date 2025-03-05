# [How to Use `attr()` in CSS for Columns, Colors, and Font-Size](https://frontendmasters.com/blog/how-to-use-attr-in-css-for-columns-colors-and-font-size/)

## Waar gaat de blogpost over?

De `attr()` functie in CSS biedt een nieuwe manier om dynamisch HTML-attribuutwaarden toe te passen in je stijlen. Deze functie maakt het mogelijk om CSS-eigenschappen zoals kleuren, lengtes en getallen te koppelen aan de HTML-gegevens. Dit biedt een nieuwe manier van flexibiliteit bij het stylen van elementen, zonder dat je inline-stijlen hoeft te gebruiken. In deze blogpost laten ze zien hoe je `attr()` kunt gebruiken voor dingen zoals kolominstellingen, kleuren en lettergroottes.

## Voorbeeld

### HTML:

```html
<div data-font-size="20px">Tekst met dynamische fontgrootte</div>
<button data-color="green">Groene Knop</button>
```

### CSS:

```css
div {
  font-size: attr(data-font-size type(<length>));
}

button {
  background-color: attr(data-color type(<color>), black);
}
```

De eerste `div` gebruikt het `data-font-size` attribuut om de lettergrootte dynamisch in te stellen via CSS. De `attr()` functie haalt de waarde op en zet deze om naar de juiste eenheid (px in dit geval).  
De tweede `button` krijgt zijn achtergrondkleur op basis van het `data-color` attribuut. Als er geen kleur is ingesteld, wordt de fallbackkleur `black` gebruikt.

## Waarom is dit handig?

Het gebruiken van `attr()` in CSS heeft verschillende voordelen:

- **Dynamische stijlen zonder JavaScript**: Je kunt stijlen aanpassen op basis van HTML-gegevens zonder JavaScript te gebruiken.
- **Flexibiliteit**: Je hebt meer controle over je stijlen doordat je met HTML-attributen kunt werken.
- **Minder gebruik van inline-stijlen**: De `attr()` functie maakt het mogelijk om stijlen toe te passen zonder inline-styling, wat je code makkelijker leesbaar en onderhoudbaar maakt.

## Wat heb ik geleerd?

Na het lezen van deze blogpost heb ik het volgende geleerd:

- Hoe de `attr()` functie in CSS werkt met verschillende soorten gegevens zoals kleuren, lengtes en getallen.
- Hoe je `attr()` kunt gebruiken om dynamisch stijlen toe te passen op basis van de HTML-gegevens.
- Hoe je de flexibiliteit van `attr()` kunt gebruiken om complexe stijlen makkelijker en onderhoudbaarder te maken.

## Wat vind ik interessant?

- De mogelijkheid om CSS-eigenschappen zoals kleuren en fontgroottes direct te koppelen aan HTML-attributen.
- Fallbackwaarden in de `attr()` functie maken je code betrouwbaarder en makkelijker in gebruik.
- `attr()` kan dynamische stijlen toepassen zonder gebruik van JavaScript.

## Wat betekent dit voor mijn ontwikkeling?

* Met deze kennis weet ik nu hoe ik dynamischer en flexibeler kan werken met CSS zonder dat ik afhankelijk ben van inline-styling of JavaScript.  
* Het helpt me stijlen te maken die makkelijker te onderhouden zijn, vooral als ze afhankelijk zijn van HTML-gegevens.
* Het geeft me meer controle over het ontwerp en de layout van mijn projecten, vooral bij complexe UI-componenten.

