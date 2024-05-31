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

Aan het einde van de week is het gelukt een simpele localhost op te zetten en om succesvol aanpassingen te committen naar GitHub.

### Foto's en Code
`// import modules, routes and middleware
const express = require("express");
const mongoose = require("mongoose");
const path = require("path");
const dotenv = require("dotenv").config();
const routes = require("./src/routes/route.js");
const urlencodedMiddleware = require("./src/middleware/urlencoded.middleware.js");
const app = express();

// set static files folder
app.use(express.static(path.join(__dirname, "public")));

// set view engine
app.set("view engine", "ejs");
// set view engine folder
app.set("views", path.join(__dirname, "src/views"));

// middleware
app.use(urlencodedMiddleware);

// routes
app.use("/", routes);

// db connection
mongoose
  .connect(process.env.URI)
  .then(() => {
    app.listen(process.env.PORT, () => {
      console.log("Node running on port", process.env.PORT);
    });
  })
  .catch((error) => {
    console.error("Connection error:", error);
    process.exit(1);
  });`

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

Later in de week is een simpele database model opgezet om CRUD, sessie en encryptie functionaliteiten te testen. Aan het einde van de week is het gelukt om alle eerder genoemde functionaliteiten toe te voegen.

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
Deze week heb ik onderzoek gedaan naar het opslaan van foto's. Ik en Laurens hebben de Multer package gevonden. Hiermee kan je
### Process
Ik heb samen met Laurens voor nu ervoor gekozen om de bestanden en bestand namen apart op te slaan. De bestand namen worden in de huidgge database opgeslagen en de bestanden zelf worden door middel van Multer opgeslagen in het project, in de folder uploads. Verder hebben wij een wat fixes uitgevoerd in de session handler om ervoor te zorgen dat tijdens het doorsturen van links niet de session toegankelijk is op de computer van de andere gebruiker.
### Feedbackvragen
1. Geen
### Hulpvragen
1. Geen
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