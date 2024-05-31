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

### Bronnen
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)

## Week 4
### Product
Deze week zijn wij als backend team dieper in de verschillende NPM packages gedoken. Wij hebben geëxperimenteerd en de documentatie doorgelezen van; ESLint, Mongoose, Bcrypt, Express-Session, Dotenv en MongoDB. ESLint is een code formatter net zoals Prettier maar speciaal gericht op EJS. Mongoose is een package waarmee wij CRUD requests kunnen uitvoeren in onze applicatie. Bcrypt is een encryptie package waarmee wij wachtwoorden kunnen encrypten door middel van hasing en salting. Express-Session is een package waarmee wij gebruikers sessies kunnen aanmaken wanneer een gebruiker inlogt. Dotenv is een package wat ons de mogelijkheid geeft om makkelijk `.env` bestanden te maken om database connecties overzichtelijker te maken. MongoDB is de database waar wij dit project gebruik van gaan maken.

### Process
Wij hebben gekozen voor Mongoose in plaats van de MongoDB package omdat je met Mongoose meer en geavanceerdere CRUD functionaliteiten krijgt wat voor ons als backend team een extra uitdaging geeft. Ik heb deze week ook een eigen privé project opgezet om in mijn eigen omgeving te experimenteren met de verschillende packages en functionaliteiten die nodig zijn voor dit vak.

### Feedbackvragen
1. (Docent) Is mijn verslag tot nu toe goed verwoord en onderbouwd?
2. (Team) Is er feedback naar mijn werkhouding en of feedback naar mij in het algemeen?

### Hulpvragen
1. Geen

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