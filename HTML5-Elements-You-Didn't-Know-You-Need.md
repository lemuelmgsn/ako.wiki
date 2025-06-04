# HTML5 Elements You Didn't Know You Need

**Link:** [https://dev.to/maxprilutskiy/html5-elements-you-didnt-know-you-need-gan](https://dev.to/maxprilutskiy/html5-elements-you-didnt-know-you-need-gan)

## Waar gaat de blogpost over?

De blogpost van Max Prilutskiy bespreekt acht krachtige, maar vaak ondergewaardeerde HTML5-elementen die je kunnen helpen om veelvoorkomende UI-patronen te bouwen — zonder externe bibliotheken of veel JavaScript. Hij laat zien hoe deze elementen niet alleen eenvoudiger zijn in gebruik, maar ook bijdragen aan toegankelijkheid en onderhoudbaarheid.

## Wat heb ik geleerd?

Een aantal van deze elementen kende ik al, zoals:

- **`<dialog>`** – Voor toegankelijke modals met native focusbeheer.
- **`<details>` en `<summary>`** – Voor het maken van uitklapbare secties.
- **`<fieldset>` en `<legend>`** – Voor het groeperen van formulieronderdelen met duidelijke context.

Toch leerde ik ook nieuwe mogelijkheden kennen, zoals:

- **`<datalist>`** – Voor het tonen van suggesties in inputvelden.
- **`<progress>` en `<meter>`** – Voor het tonen van voortgang of waardes op een visueel toegankelijke manier.
- **`<output>`** – Voor het tonen van berekende of gegenereerde resultaten binnen een formulier.

## Voorbeeld

```html
<details>
  <summary>Meer informatie</summary>
  <p>Hier staat aanvullende informatie die standaard verborgen is.</p>
</details>
```

```html
<dialog id="mijnDialoog">
  <p>Dit is een native modaal venster.</p>
  <button onclick="document.getElementById('mijnDialoog').close()">Sluiten</button>
</dialog>
<button onclick="document.getElementById('mijnDialoog').showModal()">Open Dialoog</button>
```

## Wat vind ik interessant?

Het blijft bijzonder hoe rijk HTML5 is aan native elementen met ingebouwde functionaliteit. Ik vind het vooral interessant dat deze standaard elementen toegankelijkheid en semantiek verbeteren zonder extra afhankelijkheden. Dat is iets waar ik zelf ook steeds bewuster mee bezig ben, zeker in grotere projecten waar onderhoudbaarheid en performance belangrijk zijn.

## Wat betekent dit voor mijn ontwikkeling?

Deze blogpost bevestigt dat waardevol kan zijn om terug te vallen op naar de basis: HTML en CSS kunnen vaak al veel meer dan je denkt. Het herinnert me eraan om bij elke UI-uitdaging eerst te kijken of er een native oplossing beschikbaar is. Dat maakt mijn projecten niet alleen lichter, maar ook robuuster en toegankelijker.
