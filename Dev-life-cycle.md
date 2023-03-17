## Analyseren

Ik heb samen met de rest van mijn groepje met de opdracht gever gezeten. Daar zijn we over de verwachtingen heen gegaan. Ik heb een debriefing geschreven.

Het doel van deze opdracht is om te leren hoe je met behulp van server-site data een website kan bouwen. 

De user-stories zijn:
-Als vervoerder wil ik een overzicht van smart zones in een stad kunnen bekijken, zodat ik kan zien waar ik kan parkeren om mijn goederen te laden en/of lossen.
-Als vervoerder wil ik, onderweg vanuit mijn voertuig, meer ingormatie over een smartzone kunnen bekijken, zodat ik kan zien of de zone geschikt is om mijn goederen te laden en/of lossen.
-Als vervoerder wil ik gegevens van een smart zone kunnen zoeken en gilteren, zodat ik makkelijker achter informatie kom.

Ik heb hier mijn debriefing staan: [Debriefing](https://github.com/CathelijneVisser/server-side-rendering/wiki/Debriefing)

<img src="https://user-images.githubusercontent.com/112855711/225567897-29be0f6e-f6e9-4528-87b3-046e5b66c4c5.png">

In dit miro bord hebben we gesamelijk met de opdrachtgever een design gemaakt, en we hebben gekeken naar welke functies we willen.

## Ontwerpen

<img src="https://user-images.githubusercontent.com/112855711/225567904-d98541fa-baa5-4e88-8d7a-cc6117225c86.png">

<img src="https://user-images.githubusercontent.com/112855711/225567910-d2efd6a2-f34d-46fc-ae18-66df502c6827.png">

Dit zijn de ontwerpen die we met de opdrachtgever hebben gemaakt. Ik heb deze als uitgangspunt gebruikt en ben dit gaan bouwen.

<img src="https://user-images.githubusercontent.com/112855711/225568930-acdbc245-5470-4a79-a3e4-732934087e41.jpg">

Ik liep op een gegeven moment vast en toen heb ik deze breakdown samen met Joost en Celine gemaakt om meer duidelijk over de HTML structuur te krijgen.

## Bouwen

Ik ben begonnen met een package maken, en een views en public folder maken. Ik heb de data naar de juiste HTML bestanden gestuurd en een header, nav en footer gemaakt. 

Ik heb de data die de overzichtspagina nodig heeft uit de api doorgestuurd naar de pagina zodat ik het daar kan gebruiken. 

```js
app.get('/', (request, response) => {
    let urlSmartzones = url + "/smartzones" 

  fetchJson(urlSmartzones).then((data) => {
    response.render('index', data)
  })
})
```

Ik kwam er toen achter dat ik met onze api geen detail pagina kan maken en dat ik in ons ontwerp niet goed weet waar ik de detail pagina moet neerzetten. Donderdag 16-3 hebben we de nieuwe api gekregen waar dit wel mogelijk is dit was alleen aan de late kant om nog een pagina ermee te bouwen dus hier ga ik volgende sprint aan werken.

Ik heb een if statment gebouwd om te kijken of een smartzone vrij is en dan verander ik daarmee de kleuren van de knop. Dat doe ik door een css variable aan te maken en die met de knop mee te geven. 

```js
<% if (smartzone.reservation ==null) { %>
                           <button class="book-now" style="--reserved-bg: #f6f6fc; --reserved-c: #6a6b7b;">Book now</button>
                    <% } else { %>
                        <button class="book-now">Book now</button>
                    <% } %>
                    <button>Book later</button>
```

## Analyseren 

Na aan het project gewerkt te hebben kwamen er toch nog ontduidelijkheden te boven, de opdrachtgever is weer langsgekomen om feedback te geven en toen hebben we ook de vragen gesteld. 

De vragen zijn:

-Waar verwijzen de andere opties in de navigatie heen? Komt dit in plaats van de smartzones, in plaats van de kaart, komt er een pop-up of is het een nieuwe pagina?	

-Waar verwijzen de ‘boek nu’ en ‘boek later’ knop naartoe? Komt er een pop-up of is het een nieuwe pagina? Is dit dezelfde als de ‘book’ knop in de navigatie?	

-Waar vind je meer informatie over een smartzone (als je er bijvoorbeeld op klikt)? Is dit een pop-up, een uitklap idee of een aparte detailpagina?	

-Hoe worden de favorieten weergegeven? Bovenaan of staan deze nog op hun oorspronkelijke positie?

We hebben samen met de opdrachtgever gezeten en de vragen zijn beantwoord. De antwoorden zijn in dit bestandje gedocumenteerd.
[Vragen en Antwoorden](https://icthva.sharepoint.com/:w:/r/sites/FDMCI_EDU_CMD_FDND_2223/_layouts/15/doc2.aspx?action=edit&sourcedoc=%7Bcf00cd32-fee2-4687-9bb6-72962798b2be%7D&wdOrigin=TEAMS-ELECTRON.teams.chiclet&wdExp=TEAMS-CONTROL&web=1)

## Integreren

Ik heb via cyclic mijn site live gezet, en gekoppeld aan mijn github.

## Testen
Ik heb op de vrijdag een code revieuw gedaan, daar wat issues over aangemaakt. De grote issues waren indenting voor overzichtelijkheid en het feit dat ik buttons in een a en een button te zetten.

Ik heb ook een lighthouse check gedaan, daar is een 95% uitgekomen. De problemen zitten in een niet hoog genoeg contrast. 
Ook lukt het door mijn site heen tabben goed.
