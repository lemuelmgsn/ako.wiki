## **Commandline**  
**Wat heb ik geleerd?**  
Ik begrijp nu hoe de commandline werkt en waarom het handig is voor front-end development. Ik weet nu hoe ik door mijn bestanden kan navigeren en beheren met `cd`, `ls`, `mkdir`, `rm` en `mv`.

Hieronder de functies van deze afkortingen:

* `cd` - change directory, om van map te veranderen
* `ls` = lijst, toont inhoud van de map
* `mkdir` = make directory, nieuwe map aanmaken
* `rm` = remove, verwijdert bestanden
* `mv` = move, mappen verplaatsen of hernoemen
* `code .` = open de huidige map in visual studio code

* `npm install` = installeert de benodigde pakketten die in het bestand package.json staan.
* `npm run build` = genereert de geoptimaliseerde bestanden voor productie in een map
* `npm run dev` = start de server en maakt je project lokaal toegankelijk, vaak via http://localhost:
* `npm run preview `= start een server die de geoptimaliseerde versie van je project toont.
  

**Wat vind ik interessant?**  
Het feit dat ik veel sneller kan werken zonder telkens een GUI zoals Github Desktop te openen. Ook snap ik nu beter hoe tools als Vite draaien onder de water omdat ik de commando’s zelf uitvoer.  

**Wat betekent dit voor mijn ontwikkeling?**  
Ik kan hiermee als ik vaker oefen efficiënter werken en sneller projecten opzetten en beheren. De commandline voelt niet langer als een obstakel, maar als een krachtige tool.  

---
 

## **Wat is Vite?**
Vite is een snelle front-end build tool die vooral wordt gebruikt voor moderne JavaScript-frameworks zoals Vue en Svelte. Het werkt als volgt:

1. Snelle ontwikkeling
   - Vite gebruikt een ontwikkelingsserver die ES modules (ESM) direct in de browser laadt. ES Modules zijn een manier om JavaScript-code in verschillende bestanden te verdelen, zodat je ze kunt gebruiken waar je ze nodig hebt. Ze maken het makkelijker om je code te organiseren en sneller te laden. Geen bundling nodig dus snelle starttijden.

2. Hot Module Replacement (HMR)
   - Wijzigingen in je code worden direct toegepast zonder de pagina te herladen. Dit bespaart tijd en maakt development soepel.

3. Productiebundeling
   - Vite gebruikt Rollup om je code samen te voegen en te optimaliseren. Vite Rollup is de bundler die Vite gebruikt om je code te optimaliseren voor productie. Het combineert en minimaliseert je bestanden zodat ze sneller laden op de website

4. Automatische optimalisaties
   - Ondersteuning voor:
     ✅ Code-splitting
     ✅ CSS-preprocessing
     ✅ Dynamic imports
     ✅ Snelle builds

### Samengevat:
Vite is supersnel tijdens ontwikkeling en maakt kleine, geoptimaliseerde bestanden voor productie.
  

---

## **Container Queries & `:has()`**  
💡 **Wat heb ik geleerd?**  
Container queries laten me stijlen toepassen op basis van de grootte van een element in plaats van het hele viewport. Dit maakt mijn componenten flexibeler en minder afhankelijk van media queries. De `:has()` selector werkt als een "parent selector" en laat me conditionele stijlen toepassen zonder extra classes of JavaScript.  

🔍 **Wat vind ik interessant?**  
Vooral hoe container queries een game-changer zijn voor herbruikbare componenten en hoe `:has()` veel complexe CSS-oplossingen kan vervangen die ik eerder met extra HTML of JavaScript moest oplossen.  

🚀 **Wat betekent dit voor mijn ontwikkeling?**  
Ik kan nu responsive en modulaire componenten bouwen zonder hacky workarounds, waardoor mijn CSS schoner en efficiënter wordt.  

---

## **Key={id} in Svelte**  
💡 **Wat heb ik geleerd?**  
Svelte gebruikt `key={id}` in `{#each}` loops om te bepalen welke elementen behouden of opnieuw gerenderd moeten worden. Dit is vooral nuttig bij dynamische lijsten, zodat updates correct worden weergegeven.  

🔍 **Wat vind ik interessant?**  
Ik snap nu waarom zonder een key oude elementen niet altijd correct worden geüpdatet. Dit inzicht helpt me om efficiëntere en voorspelbare UI’s te maken.  

🚀 **Wat betekent dit voor mijn ontwikkeling?**  
Ik ben beter in staat om state management en lijst-rendering in Svelte correct toe te passen, wat leidt tot betere performance en minder bugs in dynamische UI’s.  

---

## **Utility Classes**  
💡 **Wat heb ik geleerd?**  
Utility-first CSS maakt styling sneller en consistenter. Met Tailwind kan ik stijlen direct in mijn HTML zetten zonder custom CSS te schrijven. Als alternatief kan ik zelf een utility-systeem opzetten door veelgebruikte stijlen in CSS classes te bundelen.  

🔍 **Wat vind ik interessant?**  
Ik zie nu hoe utility classes het makkelijker maken om herbruikbare stijlen te beheren en CSS files overzichtelijk te houden. Ook bespaar ik tijd doordat ik minder context hoef te switchen tussen HTML en CSS.  

🚀 **Wat betekent dit voor mijn ontwikkeling?**  
Mijn CSS workflow is veel sneller en gestroomlijnder. Ik kan stijlen efficiënter toepassen zonder steeds nieuwe CSS-regels te schrijven.  
