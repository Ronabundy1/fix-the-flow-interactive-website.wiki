### HTML-structuur

Mijn webpagina bestaat uit verschillende secties, waaronder 'Probleem' en 'Oplossing'. Hieronder staat een voorbeeld van de HTML-structuur die ik heb gebruikt:


        <div class="probleem_section">
            <h2>Wateroverlast door Klimaatverandering</h2>
            <p> Klimaatverandering heeft geleid tot meer droogte en wateroverlast door intense buien. Ons riool kan dit vaak niet aan, met als gevolg wateroverlast en vervuild rioolwater in ons kwetsbare oppervlaktewater.
                Het is tijd om ons regenwater massaal vast te houden en te hergebruiken. Een simpele stap zoals het installeren van een regenton kan al enorm helpen. Bijvoorbeeld, door een (kleine) regenton van 100 liter te gebruiken en deze tien keer per jaar in je tuin of bedrijventerrein leeg te maken, ontlasten we ons riool met 1.5 miljard liter water per jaar!
                Wil je weten hoe je dit proces kunt automatiseren? Ontdek hier slimme oplossingen voor het efficiënt omgaan met regenwater!
            </p>
            
                <!-- Rest van de beschrijving van het probleem -->
            </p>
            <button id="oplossingButton">Bekijk Oplossingen</button>
        </div>
        <div class="oplossing_section hidden">
            <h2>Slim Omgaan met Regenwater</h2>
            <p>
                Het is tijd om ons regenwater massaal vast te houden en te hergebruiken. Een simpele stap zoals het installeren van een regenton kan al enorm helpen. Wil je weten hoe je dit proces kunt automatiseren? Ontdek hier slimme oplossingen voor het efficiënt omgaan met regenwater!
                <!-- Informatie over oplossingen -->
            </p>
            <button id="probleemButton">Bekijk Probleem</button>
        </div>
    
### CSS-styling

Om de secties vorm te geven en de interactie duidelijk te maken, heb ik enige CSS toegepast.

### JavaScript-functionaliteit

Om de interactieve functionaliteit op de webpagina mogelijk te maken, heb ik JavaScript gebruikt. Hieronder staat de code die de schakeling tussen de 'Probleem' en 'Oplossing' secties mogelijk maakt:


    document.addEventListener
        const probleemButton = document.getElementById('probleemButton');
        const oplossingButton = document.getElementById('oplossingButton');
        const probleemSection = document.querySelector('.probleem_section');
        const oplossingSection = document.querySelector('.oplossing_section');

        probleemButton.addEventListener('click', function() {
            probleemSection.classList.remove('hidden');
            oplossingSection.classList.add('hidden');
        });

        oplossingButton.addEventListener('click', function() {
            probleemSection.classList.add('hidden');
            oplossingSection.classList.remove('hidden');
        });
    ;

    

Hier is wat de code doet:

 **Wat doet de code?**
   - Wanneer de pagina wordt geladen, luistert de code naar klikken op knoppen.
   - Er zijn twee knoppen: één voor het 'Probleem' en één voor de 'Oplossing'.

 **Wat gebeurt er als er op de knoppen wordt geklikt?**
   - Als je op de 'Probleem' knop klikt, wordt het **Probleem** gedeelte verborgen en het 'Oplossing' gedeelte weergeven.
   - Als je op de 'Oplossing' knop klikt, wordt het **Oplossing** gedeelte verborgen en het weer het probleem weergeven


### Uitvoering


<img width="1022" alt="sectie probleem" src="https://github.com/Ronabundy1/fix-the-flow-interactive-website/assets/118179932/a3404567-6952-4643-b348-ba70a2548ffd">


 **Wat doet de code?**
   - Wanneer de pagina wordt geladen, luistert de code naar klikken op knoppen.
   - Er zijn twee knoppen: één voor het 'Probleem' en één voor de 'Oplossing'.

 **Wat gebeurt er als er op de knoppen wordt geklikt?**
   - Als je op de 'Probleem' knop klikt, wordt het **Probleem** gedeelte verborgen en het 'Oplossing' gedeelte weergeven.
   - Als je op de 'Oplossing' knop klikt, wordt het **Oplossing** gedeelte verborgen en het weer het probleem weergeven


<img width="1062" alt="Schermafbeelding 2023-12-21 201443 oplossing" src="https://github.com/Ronabundy1/fix-the-flow-interactive-website/assets/118179932/732aef88-b3e4-4243-b18e-89e4524f318a">







