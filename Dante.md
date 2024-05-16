# Verslag per week

## Week 1 / 2
In de eerste twee weken van het vak waren er nog geen groepjes gemaakt. Deze weken stonden voornamelijk in het teken van de basiskennis begrijpen van Node.js en om wat basis opdrachten te maken.

## Week 3
### Product
Deze week heb ik en Laurens (backend team) Onderzocht hoe Node.JS en packages werken. Wij hebben hiervoor de documentatie van; Node.JS, Express, EJS en Nodemon bestudeert. Node.JS is een package manager en houd al onze packages bij. Express is de plugin die alle backend functionaliteiten uitvoert. EJS is de view manager. Dit is een laag die boven de frontend komt om makkelijker markup en lijsten te schrijven. Nodemon is een server side plugin die de server opnieuw opstart als er aanpassingen worden gemaakt in de code.

### Process
Na het opzetten van het Node project met `npm init -y` hebben wij de eerste paar packages geïnstalleerd (Express, EJS en Nodemon) met de `npm install` commando. Nu het project is opgezet is de volgende stap om de localhost op te zetten. Hiervoor gebruiken wij Express om een route in te stellen op een port. In ons geval hebben wij gekozen voor port 3000. Nu wij weten dat het project en de server werkt is het tijd om het project in te stellen naar onze wensen. Wij hebben als groep besproken om de file structure best practises van Node.JS te volgen. Wij gaan aparte bestanden maken voor onze models, routes, controllers en middleware. Dit is in het begin lastiger om op te zetten vergeleken met alles in een bestand zetten, maar later in het project maakt deze file structure het ons makkelijker om in te werken.

### Bronnen
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)


## Week 4
Deze week heb ik en Laurens verder gewerkt aan de backend. wij hebben samen een simpele login validatie gemaakt met Bcrypt en Express Session. De Bcrypt integratie was puzzelen. Het stukje validatie code voor de login moest heel precies worden geschreven waardoor.