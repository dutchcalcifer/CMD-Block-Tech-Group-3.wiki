# Verslag per week

## Week 1 & 2

De eerste twee weken stonden in het licht van `npm install`, `Node.js` en de basis van back-end met HTTPS requests. Hierbij hebben we wat opdrachten gemaakt. 

## Week 3

### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
Ik heb voornamelijk geprobeerd alle uitgelegde code te begrijpen en bij te houden. In deze week begonnen we met forms gebruiken voor bijvoorbeeld een login. Hierbij aan de pas kwamen, welke variabelen nodig waren, en in welke variabelen dan de username en password werden opgeslagen. Zowel de opdrachten maken, als regel per regel begrijpen wat waarom en wanneer nodig is. Dit was niet makkelijk, maar gezien mijn rol back-end is, moest/wou ik het graag wel leren. 

***

#### Verbeelden en conceptualiseren 

***

#### Prototypen en uitwerken

* Boilerplate: De gehele mappen structuur, met uitgeschreven routes. We hebben gekozen voor het splitsen van deze bestanden, in plaats van alles in de app.js te gooien. Hierdoor waren er misschien wel meer regels aan code, maar was de mappenstructuur overzichtelijker.</li>

<img width="237" alt="Screenshot 2024-05-31 at 10 04 46" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/b681fe9d-5a7c-4a9c-b7c3-5161c7ed51eb">

* ESlint geïinstralleerd voor code te checken. Dit geeft ook errors onnodige errors aan als wanneer bepaalde argumenten werden gedefineerd, maar niet gebruikt werden. Dit gaan wij nog verwerken.

***

#### Evalueren
##### Wat hebben we:
* De website start op, en is verbonden met de database, waaruit data ook opgevraagd kan worden.
* Mappenstructuur is overzichtelijk en werkt met routes. 

##### Wat moet er nog komen:
* Werkende login
* Beveiliging & Privacy

***

#### Samen ontwerpen 
* Er was geen feedback sessie gekomen deze week.
* Samen met Dante is de volledige boilerplate opgezet. Mijn focus hierbij was op routes en het gebruik van "redirect". 

### Bronnen
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)

## Week 4
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
* Alles even ophalen na een lang weekend. Ik heb een eigen project opgezet, los van mijn klasgenoten, maar met hun hulp. 
* Met forms om leren gaan, en git strategieën. 
* Express-sessions bestuderen, begrijpen en toepassen voor ons project om de website zowel een betere functionaliteit als beveiliging te geven.  
* ESlint bestudeerd en toegepast op mijn eigen project voor een betere kwaliteit van mijn code. 

***

#### Verbeelden en conceptualiseren: 
Op het gebied van conceptualiseren hebben gewerkt aan privacy:
* Het wachtwoord van de user wordt in `hash` opgeslagen in de database ter beveiliging. Dit was de meest voor de hand liggende manier met Bcrypt, wat ook aangeraden was door de docenten.
* Een session kan nu worden aangemaakt met `express-session` zodat interactie met de site alleen voor die user zichtbaar of ter invloed is. 
<img width="242" alt="Screenshot 2024-05-31 at 10 24 06" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/90c431b1-bc2c-4703-a70c-6b042c0e4a31">

***

#### Prototypen en uitwerken:
* Een werkende login in elkaar gezet met `express-session` middleware, waarbij users toegevoegd kunnen worden, en alle data wordt opgeslagen in de data base. Daarbij een verificatie van een req.session.user om te zorgen dat een session beveiligd blijft en als de link gekopieerd wordt en opnieuw ingevuld wordt er eerst een check is of er een session al is aangemaakt. Zo niet wordt je geredirect naar de homepage.

<img width="567" alt="Screenshot 2024-05-31 at 10 17 18" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/83b1f31c-84f1-457a-a3ef-a9abcf5018e4">

* Error fix van dubbele redirect d.m.v. vermindering in `else` statements en toevoeging van `catch(error)` 
* Toevoeging van de "development" branch, op deze manier houden we de "main" branch veilig en kan er wel doorgewerkt worden. 
* Bcrypt toegevoegd en verwerkt in de code.
<img width="941" alt="Screenshot 2024-05-31 at 10 26 07" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/3e11e646-5980-4253-b2b3-f3903ac77115">

***

#### Evalueren:
##### Voor in het vervolg:
* Dynamische links om posts door te kunnen sturen
* Kwaliteit van de code. Kan het korter? Sneller?
* GET edit & DELETE user moet nog toegevoegd worden
* User requirement list doornemen
* Vertaling & 2-stap telefoon verificatie toevoegen

***

#### Samen ontwerpen:
* Ontvangen feedback: De werkhouding is goed, actief en open.
* Algemene feedback: Er moet meer communicatie komen tussen back-end en front-end, om samen op één lijn te komen. 

### Bronnen:
* [ESLint Docs](https://eslint.org/docs/latest/)
* [Bcrypt](https://www.npmjs.com/package/bcrypt)
* [Express-Session](https://www.npmjs.com/package/express-session)
* [Dotenv](https://www.npmjs.com/package/dotenv)

## Week 5
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
Onderzocht hoe er cookie session aangemaakt kan worden, en de ingevulde data direct wordt verwerkt en toegepast op andere elementen, zoals de gebruikersnaam. Verder onderzoek gedaan naar 'Translation', 'Two Factor verification' & 'Image uploads'. 

***

#### Verbeelden en conceptualiseren: 
Op het gebied van Privacy & Gebruiksvriendelijkheid:
* Als een link wordt doorgestuurd, wordt er eerst gecheckt of er een session is aangemaakt. Zo niet moet er ingelogd worden.
* In het geval er een session is aangemaakt, hoeft er niet constant opnieuw ingelogd te worden, d.m.v. de session linken aan de gebruiker en te checken of deze al bestaat. 

***

#### Prototype:
* Zowel EDIT user & DELETE user zijn toegevoegd en geoptimaliseerd.
* Opstart gemaakt van Multer en file uploading. 

***

#### Evalueren:
##### Voor in het vervolg:
* "Multer" onderzoeken en wellicht toevoegen.
* Kwaliteit van de code. Kan het korter? Sneller?
* Vertaling mogelijkheden voor de site doornemen
* 2-stap telefoon verificatie verder onderzoeken

***

#### Samen ontwerpen

## Week 6:
We hebben 'Multer' toegevoegd, hiermee kan je nu profiel foto's uploaden, ook voor meerdere members. Dit maakt wel dat we de foto's in onze code moesten opslaan, en niet in de database. Dit willen we niet, dus zijn we verder opzoek gegaan naar een andere 'File storage systems'. Hierbij zijn we langs GridFs gekomen, een door MongoDB ondersteunt storage system voor grote files van boven de 16 MB. 

Reset-password is een package voor die gebruikt kan worden met mail. 

#### Verbeelden en conceptualiseren: 
Op het gebied van conceptualiseren hebben gewerkt aan toegankelijkheid en gebruiksvriendelijkheid:
* Verschillende soorten foto's kunnen worden geüpload voor verschillende gebruikers. 
* Foto's worden opgeslagen in een string in de database.

Foto's opslaan van de gebruiker kan op meerdere manieren en zijn verschillende packages voor. Het kan worden opgeslagen als foto in de database, het kan worden opgeslagen als een string in de database, en het kan opgeslagen worden in de code. Wij hebben gekozen te gaan met het laatste, omdat het anders erg ingewikkeld werd met de packages. In plaats daarvan zijn we dus gegaan met `Multer`, een middleware speciaal voor het uploaden van foto's naar de code en opslaan in de bestanden.

<img width="623" alt="Screenshot 2024-05-31 at 09 46 04" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/e954096d-cab2-4e78-9d15-addadcc6fcd6" alt="Screenshot van Multer Middleware in onze code">

<img width="619" alt="Screenshot 2024-05-31 at 09 59 05" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/ec4eeee2-597b-4993-bc7b-edb895ef48ea">




# Feedback & Hulpvragen:
## Feedback:
* Is de kwaliteit van mijn verslag goed? 
* Zit er genoeg onderzoek in mijn product?
* Is er feedback op mijn werkhouding of communicatie?

## Hulpvragen:
* Soms als je iets toevoegt moet je in meerdere bestanden iets aanpassen. Een soort route die je via de code doorloopt. Hoe weet ik nou wanneer ik in welke bestanden iets moet aanpassen?


# Technisch onderzoek:

## Onderzoek naar sessions:
* https://expressjs.com/en/resources/middleware/session.html
* https://medium.com/@zakiazizi1841992/express-js-session-explained-super-easy-with-example-908d8bc4bef9
* https://www.youtube.com/watch?v=oYGhoHW7zqI&ab_channel=AnsontheDeveloper

### Wat is nou precies en session, en wanneer gebruik ik een cookie?
* https://www.baeldung.com/cs/web-sessions#:~:text=In%20the%20context%20of%20web,a%20website%20or%20web%20application.
* https://stackoverflow.com/questions/23566555/whats-the-difference-between-express-session-and-cookie-session
* https://stackoverflow.com/questions/68405368/using-max-age-in-cookies-nodejs-using-res-setheader 

### Conclusie: 
Een session is een manier om (op korte termijn) data op te slaan wanneer een gebruiker met de site interactie heeft. Een cookie kan geen data in een database opslaan. Daarom is er een session nodig om informatie door te spelen en terug te halen van de database. 

## Onderzoek naar vertaling:
* https://www.npmjs.com/package/translate
* https://www.npmjs.com/package/translate-google
* https://www.workfall.com/learning/blog/how-to-translate-text-using-the-translate-npm-package-and-the-libre-engine/
* https://www.npmjs.com/package/@google-cloud/translate

### Conclusie:

## Onderzoek telefoon verificatie: 
* https://www.npmjs.com/package/phone?activeTab=readme
* https://www.twilio.com/en-us/blog/how-to-validate-phone-numbers-in-nodejavascript-with-the-twilio-lookup-api-html?utm_source=google&utm_medium=cpc&utm_term=&utm_campaign=G_PMAX_EMEA_SMS_T1&cq_plac=&cq_net=x&cq_pos=&cq_med=&cq_plt=gp&gad_source=2&gclid=Cj0KCQjwgJyyBhCGARIsAK8LVLM7-CmAWxkHbk-w0Lhpfyjwy3OsxEd3wZQ-dv07WnHiJqLgROfzgNIaAmNREALw_wcB
* https://docs.npmjs.com/configuring-two-factor-authentication#configuring-2fa-from-the-command-line
* https://blog.logrocket.com/implementing-two-factor-authentication-using-speakeasy/

### Conclusie: 
Het is erg lastig om dit goed toe te passen. Dit komt om verschillende redenen zoals: phone number check, no SMS support from NPM, phone number auto correction & andere vormen van 2 step verification die we niet willen gebruiken. 

## GridFS & File storage systems:
* https://bsonspec.org/
* https://www.mongodb.com/developer/products/mongodb/storing-large-objects-and-files/
* https://www.mongodb.com/docs/manual/core/inmemory/
* https://www.mongodb.com/docs/database-tools/mongofiles/#mongodb-binary-bin.mongofiles
* https://www.mongodb.com/docs/manual/core/gridfs/


