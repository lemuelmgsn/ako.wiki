# Item Flow, Part 1: A new unified concept for layout

**Link:** [https://webkit.org/blog/16587/item-flow-part-1-a-new-unified-concept-for-layout/](https://webkit.org/blog/16587/item-flow-part-1-a-new-unified-concept-for-layout/)

## Waar gaat de blogpost over?

Deze blogpost introduceert het concept "Item Flow", een voorstel om de lay-outsystemen Flexbox en Grid te verenigen. Het doel is om een set van nieuwe CSS-eigenschappen te creëren die de stroom van items binnen een container op een meer uniforme en flexibele manier beheert. Dit zou ook ondersteuning kunnen bieden voor masonry-achtige lay-outs zonder afhankelijk te zijn van JavaScript.

## Wat heb ik geleerd?

- Het voorstel introduceert een nieuwe shorthand-eigenschap `item-flow`, samen met vier longhand-eigenschappen: `item-direction`, `item-wrap`, `item-pack` en `item-slack`.
- Deze eigenschappen zijn bedoeld om de richting, het omwikkelen, de verpakking en de flexibiliteit van items binnen een lay-outcontainer te beheren.
- Het concept biedt mogelijkheden zoals dense packing in Flexbox, het uitschakelen van wrapping in Grid en het implementeren van masonry-achtige lay-outs met CSS.
- Het voorstel is nog in ontwikkeling en de auteurs moedigen feedback aan van de webontwikkelaarsgemeenschap.

## Voorbeeld

```css
.container {
  display: flex;
  item-direction: row;
  item-wrap: wrap;
  item-pack: dense;
  item-slack: 1em;
}
```

In dit voorbeeld wordt een Flexbox-container geconfigureerd met een rijrichting, wrapping ingeschakeld, dense packing en een slack van 1em.

## Wat vind ik interessant?

Het idee om Flexbox en Grid te verenigen onder een gemeenschappelijk systeem is fascinerend. Het zou de complexiteit van CSS-lay-outs kunnen verminderen en ontwikkelaars meer controle en flexibiliteit bieden. Bovendien zou het native ondersteuning voor masonry-achtige lay-outs kunnen bieden zonder extra JavaScript of externe bibliotheken.

## Wat betekent dit voor mijn ontwikkeling?

Als dit voorstel wordt geïmplementeerd, zou het mijn benadering van CSS-lay-outs aanzienlijk kunnen vereenvoudigen. Ik zou minder afhankelijk zijn van workarounds en externe oplossingen om complexe lay-outs te bereiken. Het benadrukt ook het belang van het volgen van CSS-ontwikkelingen en het bijdragen aan discussies binnen de gemeenschap om de evolutie van webstandaarden te beïnvloeden.
