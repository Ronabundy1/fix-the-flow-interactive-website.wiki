# Interactieve Secties Toggle Wiki

Dit wiki-verslag toont hoe je interactieve secties kunt maken met behulp van HTML, CSS en JavaScript om gebruikers in staat te stellen tussen verschillende inhoudssecties te schakelen zonder de pagina te herladen.

## Structuur

Het project bestaat uit drie hoofdonderdelen:

### HTML-structuur

Bevat de elementen voor de probleem- en oplossingssecties, samen met de knoppen om tussen de secties te schakelen.
```html
<div class="probleem_section">
    <!-- Inhoud probleemsectie -->
    <button id="oplossingButton">Bekijk Oplossingen</button>
</div>

<div class="oplossing_section hidden">
    <!-- Inhoud oplossingssectie -->
    <button id="probleemButton">Bekijk Probleem</button>
</div>



