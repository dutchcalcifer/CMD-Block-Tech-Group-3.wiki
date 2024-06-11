# Verslag per week

## Week 3
### Product
Deze week heb ik mij gericht op de werking van Node.js en NPM packages. Ik heb documentatie doorgelezen over Node en verschillende NPM packages. Uit mijn onderzoek heb de volgende bevindingen gedaan:
* Node.js: Een "package manager", en is het skelet van het project. Alle verschillende NPM packages die wij gaan gebruiken deze weken worden door Node bijgehouden.
* Express: Voegt backend functionaliteiten toe, zoals localhost, url encoding en routing. Express is ook een dependency voor andere packages zoals Express-sessions.
* EJS: Voegt de EJS taal en views toe. EJS is een taal boven de frontend HTML wat backend communicatie en het bouwen van lijsten makkelijker maakt. Bestanden krijgen nu de naam titel.ejs in plaats van titel.html. Er is ook een Visual Studio Code plugin om programmeren in EJS makkelijker te maken.
* Nodemon: Versnelt de development workflow door het project automatisch opnieuw op te starten na aanpassingen in de code. Nodemon, vergeleken met de eerder genoemde packages, is alleen bedoeld tijdens development. Nodemon moet niet actief zijn als het project daadwerkelijk is gedeployed.

Ik heb onderzoek gedaan naar de beste manieren hoe je een Node project kan opzetten en indelen. Door mijn eerdere werk ervaring met Laravel en Symphony had ik al basis kennis van de werking van package managers en server side programming. Ik heb me verdiept in de file structure van Node en hoe ik de best practices zou kunnen volgen tijdens dit project. Node, net zoals Symphony en Laravel, heeft een best practice file structure. Alleen bij Node word deze file structure niet automatisch ingedeeld, de developer moet zelf alle bestanden aanmaken en instellen. In Node kan je functies zoals database connecties, routing, controllers en middleware splitsen. In het routing bestand komen alleen de routes van de frontend naar de controller functies of ejs bestanden. In de router word geen data verwerkt, maar word wel doorgestuurd. Het controller bestand bevat alle functies zoals CRUD (Create, Read, Update, Delete). Middleware bestanden bevatten code die tussen de frontend en de backend zit. Een voorbeeld van een middleware functie is het parsen van de frontend from data om die vervolgens makkelijk te kunnen verwerken in de backend.

### Process
Tijdens het opzetten van Node.js en de GitHub repository is besloten om best practises qua file structure te volgen. Door aparte folders en bestanden te maken voor de verschillende functionaliteiten zoals controllers, models, routers en middleware word het project overzichtelijker en kan dit de workflow verbeteren.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/215b8ab5-bb8f-4b3e-9122-dbc31c554629" alt="File Structure" height="400px"><br>

Ook is een .gitignore aangemaakt om commit issues in de toekomst te voorkomen. GitHub heeft van zichzelf templates voor verschillende frameworks en package managers, inclusief Node.

Aan het einde van de week is het gelukt een simpele localhost op te zetten en om succesvol aanpassingen te committen naar GitHub.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/fb188018-4e37-46bf-80fb-385ec99006da" alt="app.js" height="150px">

### Bronnen
* [Node.JS File Structure](https://www.geeksforgeeks.org/folder-structure-for-a-node-js-project/)
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)

## Week 4
### Product
Om mijn eigen kennis van Node te verbeteren heb ik een eigen project opgezet waar ik paralel probeer mee te werken tijdens dit project. Als functionaliteiten worden verdeeld door het team probeer ik die ook zelf te leren in mijn eigen project. Hiermee leer ik zelf extra functionaliteiten en kan ik mijn teamleden helpen als hun met problemen zitten.

Verder heb ik mij deze week verder verdiept in de verschillende NPM packages waarmee wij gaan werken tijdens dit project. Over de volgende packages heb ik onderzoek naar gedaan:
* ESLint: Helpt met error detectie in de JavaScript code.
* Mongoose: Een geavanceerdere versie van de MongoDB package om CRUD functionaliteiten uit te voeren.
* Bcrypt: Wachtwoord encrypter om gebruikers data zo veilig mogelijk op te slaan en te verwerken. Bcrypt maakt gebruik van hashing en salting.
* Express-session: Voegt sessie functionaliteiten toe in de form van cookies. Maakt inloggen mogelijk door een gebruikers sessie aan te maken, en de optie om die te manipuleren en te verwijderen.
* Dotenv: Voegt de mogelijk toe om project variabelen in een apart bestand te zetten. Is handig voor de veiligheid en is een best practise wanneer je bijvoorbeeld database variabelen wilt opslaan.

### Process
Deze week is er gewerkt om een database op te zetten en deze te verbinden met ons project. Onze database variabelen hebben wij opgeslagen in onze .env. Tegelijk is er onderzoek gedaan naar de verschillende CRUD functionaliteiten. Uiteindelijk is besloten om Mongoose over de MongoDB te gebruiken. Deze keuze is gemaakt doordat ik eerder in de week oefeningen heb gekeken en gemaakt over Mongoose. Deze ervaring heb ik vervolgens kunnen toepassen in ons project. Ook heb ik gelezen dat Mongoose robuustere functies heeft qua CRUD functionaliteiten en mijn team vond het niet erg om met deze moeilijkere package te werken.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/18389992-59ef-4216-910f-a7c9597c96ff" alt="File Structure" height="300px"><br>

Later in de week hebben wij een opzet gemaakt voor ons database model. Het mooie aan MongoDB is dat wij onze schema's makkelijk kunnen aanpassen in ons project zonder de database helemaal opnieuw te moeten maken zoals met SQL. Uiteindelijk is het mij gelukt om simpele CRUD functionaliteiten toe te voegen aan het project. Wij hebben hiervoor simpele form's gemaakt. Later in het project worden deze forms vervangen door de uiteindelijke designs gemaakt door de frontenders.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/0f55d62e-51d0-4a1d-8002-beb43e43cc3e" alt="File Structure" height="800px">
<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/b7ede9fc-f756-4bf4-af58-6aed59def5f6" alt="File Structure" height="800px"><br>

### Feedbackvragen
1. Is er feedback naar mijn werkhouding en of naar mij in het algemeen?

### Hulpvragen

### Bronnen
* [CRUD Guide](https://youtu.be/_7UQPve99r4?si=GOr2up59CLoTlQBo)
* [ESLint Docs](https://eslint.org/docs/latest/)
* [Mongoose Docs](https://mongoosejs.com/docs/)
* [Bcrypt](https://www.npmjs.com/package/bcrypt)
* [Express-Session](https://www.npmjs.com/package/express-session)
* [Dotenv](https://www.npmjs.com/package/dotenv)
* [MongoDB](https://www.mongodb.com/)

## Week 5
### Product
Deze week heb ik onderzoek gedaan naar de Multer package. Multer maakt het mogelijk om media te verwerken en op te slaan tijdens POST requests. Voor de scope van het huidige project bied Multer alle functionaliteiten die wij nodig hebben, maar in de toekomst kan Multer gecombineerd worden met packages die file storage op externe databases toestaat.

Multer kan je instellen om alle data op te slaan in je project path. Dit is voor de scale van dit project voldoende maar ik wilde toch mogelijkheden onderzoeken om bestanden op een externe database op te slaan. De voordelen van data extern opslaan is een verbetering in de security van user files, back-up's en de mogelijkheid om alle data makkelijk overal op te halen om vervolgens te laten op de website.

### Process
Deze week is gewerkt aan de integratie van Multer. Als test is de model geüpdate met een tijdelijke nieuwe field om de naam van de foto op te slaan. Vervolgens is een uploads folder aangemaakt in de public directory.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/0331de4a-0f26-48a4-93aa-3cb3d08e8b5d" alt="File Structure" height="300px">

### Feedbackvragen

### Hulpvragen

### Bronnen
* [Multer] (https://www.npmjs.com/package/multer)

## Week 6
### Product
Deze week heb ik verder onderzoek gedaan naar website hosting. Ik gebruik voor mijn eigen websites de static hoster Vercel. Om Node projecten te ondersteunen heb ik een nieuwe website gevonden genaamd Render. Met Render kan je Node projecten makkelijk deployen en managen. Het enige nadeel is een gebrek aan gratis opslag. Voor file storage moet je betalen, wat ik voor dit project niet wil doen.

Het is mij gelukt om de website te draaien op Render. Alles werkt na het registreren na door het gebrek aan file storage.

### Process
### Feedbackvragen
### Hulpvragen
### Bronnen

## Week 7
### Product
### Process
### Feedbackvragen
### Hulpvragen
### Bronnen

## Week 8
### Product
### Process
### Feedbackvragen
### Hulpvragen
### Bronnen