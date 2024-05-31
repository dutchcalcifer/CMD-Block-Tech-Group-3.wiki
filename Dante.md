# Verslag per week

## Week 3
### Product
Deze week heb ik mij gericht op de werking van Node.js en NPM packages. Ik heb documentatie doorgelezen over Node en verschillende NPM packages en ik heb de volgende bevindingen gedaan:
* Node.js: Een "package manager" en is het skelet van ons project.
* Express: Voegt backend functionaliteiten toe, zoals localhost, url encoding en routing. Express is ook een dependency voor andere packages zoals Express-sessions.
* EJS: Voegt EJS en views toe. EJS is een laag boven de frontend wat backend communicatie en het bouwen van lijsten makkelijker maakt.
* Nodemon: Versnelt de development workflow door het project automatisch opnieuw op te starten na aanpassingen in de code.

### Process
Tijdens het opzetten van Node.js en de GitHub repository is besloten om best practises qua file structure te volgen. Door aparte folders en bestanden te maken voor de verschillende functionaliteiten zoals controllers, models, routers en middleware word het project overzichtelijker en versimpelt dit de workflow. Ook is een .gitignore aangemaakt om commit issues in de toekomst te vorkomen.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/215b8ab5-bb8f-4b3e-9122-dbc31c554629" alt="File Structure" height="400px"><br>

Aan het einde van de week is het gelukt een simpele localhost op te zetten en om succesvol aanpassingen te committen naar GitHub.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/fb188018-4e37-46bf-80fb-385ec99006da" alt="app.js" height="150px">

### Bronnen
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)

## Week 4
### Product
Deze week is onderzoek gedaan naar de verschillende backend functies die nodig zijn voor dit project. Ik heb de volgende bevindingen gedaan:
* ESLint: Helpt met error detectie.
* Mongoose: Een geavanceerdere versie van de MongoDB package om CRUD functionaliteiten uit te voeren.
* Bcrypt: Wachtwoord encrypter om gebruikers data zo veilig mogelijk op te slaan en te verwerken.
* Express-session: Voegt sessie functionaliteiten toe. Maakt inloggen mogelijk en voegt router parameters toe.
* Dotenv: Voegt de mogelijk toe om project variabelen in een apart bestand te zetten.

### Process
Deze week is er gewerkt om een database op te zetten en deze te verbinden met ons project. Onze database variabelen hebben wij opgeslagen in onze .env. Tegelijk is er onderzoek gedaan naar de verschillende CRUD functionaliteiten. Uiteindelijk is besloten om Mongoose over de MongoDB te gebruiken. Deze keuze is gemaakt doordat met Mongoose robuustere en consistentere code kan worden geschreven. Mongoose kan in het begin van het project voor meer uitdagingen zorgen, maar eenmaal opgezet zorgt dit voor een snellere workflow.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/18389992-59ef-4216-910f-a7c9597c96ff" alt="File Structure" height="300px"><br>

Later in de week is een simpele database model opgezet om CRUD, sessie en encryptie functionaliteiten te testen. Aan het einde van de week is het gelukt om alle eerder genoemde functionaliteiten toe te voegen.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/0f55d62e-51d0-4a1d-8002-beb43e43cc3e" alt="File Structure" height="600px">

### Feedbackvragen
1. Is er feedback naar mijn werkhouding en of naar mij in het algemeen?

### Hulpvragen

### Bronnen
* [ESLint Docs](https://eslint.org/docs/latest/)
* [Mongoose Docs](https://mongoosejs.com/docs/)
* [Bcrypt](https://www.npmjs.com/package/bcrypt)
* [Express-Session](https://www.npmjs.com/package/express-session)
* [Dotenv](https://www.npmjs.com/package/dotenv)
* [MongoDB](https://www.mongodb.com/)

## Week 5
### Product
Deze week is er onderzoek gedaan naar de Multer package. Multer maakt het mogelijk om media te verwerken en op te slaan tijdens POST requests. Voor de scope van het huidige project bied Multer alle functionaliteiten die wij nodig hebben, maar in de toekomst kan Multer gecombineerd worden met packages die file storage op externe databases toestaat.

### Process
Deze week is gewerkt aan de integratie van Multer. Als test is de model geüpdate met een tijdelijke nieuwe field om de naam van de foto op te slaan. Vervolgens is een uploads folder aangemaakt in de public directory.

<img src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/62878940/0331de4a-0f26-48a4-93aa-3cb3d08e8b5d" alt="File Structure" height="300px">

### Feedbackvragen

### Hulpvragen

### Bronnen
* [Multer] (https://www.npmjs.com/package/multer)

## Week 6
### Product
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

## Week 9
### Product
### Process
### Feedbackvragen
### Hulpvragen
### Bronnen