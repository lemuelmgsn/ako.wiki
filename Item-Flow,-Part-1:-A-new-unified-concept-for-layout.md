# Item Flow, deel 1: Een nieuw idee voor lay-outs  
 **Link:** [https://webkit.org/blog/16587/item-flow-part-1-a-new-unified-concept-for-layout/](https://webkit.org/blog/16587/item-flow-part-1-a-new-unified-concept-for-layout/)  

 ## Waar gaat de blogpost over?  
 Deze blogpost gaat over "Item Flow", een voorstel om Flexbox en Grid samen te brengen in één nieuw systeem. Het idee is om nieuwe CSS-eigenschappen te maken waarmee je beter kunt bepalen hoe items in een container worden geplaatst. Ook maakt dit het mogelijk om bijvoorbeeld masonry-lay-outs (zoals bij Pinterest) te maken zonder JavaScript.  

 ## Wat heb ik geleerd?  
 - Er komt een nieuwe eigenschap `item-flow`, en daarnaast vier losse eigenschappen: `item-direction`, `item-wrap`, `item-pack` en `item-slack`.  
 - Deze eigenschappen regelen onder andere de richting van items, of ze mogen doorlopen naar de volgende rij, hoe strak ze worden geplaatst en hoeveel ruimte ertussen zit.  
 - Je kunt hiermee dingen doen zoals: strakker inpakken in Flexbox, wrapping uitschakelen in Grid, en masonry-lay-outs maken met alleen CSS.  
 - Het voorstel is nog in ontwikkeling en de makers horen graag feedback van webontwikkelaars.  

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
 In dit voorbeeld wordt een Flexbox-container ingesteld met rijen, wrapping aan, items strak geplaatst, en wat ruimte ertussen (1em).  

 ## Wat vind ik interessant?  
 Het is een slim idee om Flexbox en Grid samen te brengen in één systeem. Dit kan het werken met CSS-lay-outs makkelijker maken en je meer controle geven. Ook is het fijn dat je geen extra JavaScript meer nodig hebt voor dingen als masonry-lay-outs.  

 ## Wat betekent dit voor mijn ontwikkeling?  
 Als dit er echt komt in browsers, wordt het bouwen van complexe lay-outs veel simpeler. Ik hoef dan minder hacks of extra code te gebruiken. Het laat ook zien hoe belangrijk het is om CSS-ontwikkelingen te blijven volgen en soms zelfs feedback te geven aan de mensen die aan deze technieken werken.  
