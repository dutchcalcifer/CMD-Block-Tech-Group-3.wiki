# Verslag per week

## Week 1 & 2

De eerste twee weken stonden in het licht van `npm install`, `Node.js` en de basis van back-end met HTTPS requests. Hierbij hebben we wat opdrachten gemaakt en kennis gemaakt met het opzetten van een NPM project. 

## Week 3

### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
Ik heb voornamelijk geprobeerd alle uitgelegde code te begrijpen en bij te houden. In deze week begonnen we met forms gebruiken voor bijvoorbeeld een login. Hierbij aan de pas kwamen, welke variabelen nodig waren, en in welke variabelen dan de username en password werden opgeslagen. Zowel de opdrachten maken, als regel per regel begrijpen wat waarom en wanneer nodig is. Dit was niet makkelijk, maar gezien mijn rol back-end is, moest/wou ik het graag wel leren. 

***

#### Verbeelden en conceptualiseren:
Voor het concept moest veel gebeuren in onze eerste samen komen als team. Hier hebben we onderanderen gesproken over:
* Het algemene concept van de website bedacht. Dit hebben we samen als team gedaan, gezien een leuk onderwerp veel motivatie met zich kan meebrengen. We zijn uiteindelijk gekomen met Band Buddy, een app om mensen te vinden voor je band, of een band te vinden om mee te spelen.
* Een basis neerzetten voor het project in de back-end, en we samen op een lijn waren.

***

#### Prototypen en uitwerken
In de back-end hebben we verschillende dingen gedaan deze week:
* Boilerplate: De gehele mappen structuur, met uitgeschreven routes. We hebben gekozen voor het splitsen van deze bestanden, in plaats van alles in de app.js te gooien. Hierdoor waren er misschien wel meer regels aan code, maar was de mappenstructuur overzichtelijker.</li>
<img width="237" alt="Screenshot 2024-05-31 at 10 04 46" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/b681fe9d-5a7c-4a9c-b7c3-5161c7ed51eb">

* ESlint geïinstralleerd voor een automatische code check. Iets wat later op het programma stond, maar we voor ons zelf toch al verwerkt hebben. Dit geeft echter ook errors onnodige errors aan, zoals wanneer bepaalde argumenten werden gedefineerd, maar (nog) niet gebruikt werden. Dit gaan wij nog verwerken en oplossen.

* Express toegevoegd als framework. Dit voegt onderanderen een localhost, url-encoded en routes toe voor ons om mee te werken, maar daarnaast mogelijkheid tot nog veel meer packages om mee te werken die later ook goed van pas kunnen komen. 
<img width="449" alt="Screenshot 2024-06-03 at 14 30 43" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/1d5d6285-d8f6-43ec-8457-c5ebc9d1b831">

***

#### Evalueren
##### Wat hebben we:
* De website start op, en is verbonden met de database, waaruit data ook opgevraagd kan worden.
* Mappenstructuur is overzichtelijk en werkt met routes. 

##### Wat doen we volgende week:
* Een werkende login met wachtwoord
* Create, Edit, Read & Delete van een account in de back-end verwerken
* Hoe garanderen we veiligheid en privacy voor de gebruiker

***

#### Samen ontwerpen 
* Er was geen feedback sessie gekomen deze week, we hadden nog niet genoeg en waren allemaal daarom dus nog druk bezig.
* Samen met Dante is de volledige boilerplate opgezet. Mijn focus hierbij was op routes en het gebruik van "redirect" gezien dit ook erg nieuw waas voor mij. 

### Bronnen
* [Node.JS Docs](https://nodejs.org/docs/latest/api/)
* [Express](https://expressjs.com/)
* [EJS](https://ejs.co/)
* [Nodemon](https://nodemon.io/)

## Week 4
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
De week heb ik veel geleerd en m'n best gedaan onderzoek te doen naar verschillende packages en andere belangrijke delen van dit vak:
* Met forms om leren gaan, inclusief methodes & actions, en hoe deze belangrijk zijn voor ons. 
* Git strategieën verder onderzoeken na deze geleerd te hebben van Danny de Vries. 
* Express-sessions bestuderen en begrijpen voor ons project om de website zowel een betere functionaliteit als beveiliging te geven.  
* ESlint bestudeerd en getest op mijn eigen project voor een betere kwaliteit van mijn code. 

***

#### Verbeelden en conceptualiseren: 
Op het gebied van conceptualiseren hebben gewerkt aan privacy en veiligheid:
* Het wachtwoord van de user wordt in `hash` opgeslagen in de database ter beveiliging. Niet alleen voor mensen van buitenaf die het account proberen te hacken, maar ook in de database zodat wij daar geen misbruik van zouden kunnen maken. Dit was de meest voor de hand liggende manier met Bcrypt, wat ook aangeraden was door de docenten.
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
* Ik heb een eigen project opgezet, los van mijn klasgenoten, maar met hun hulp waar ik nog veel van heb kunnen leren. 

### Bronnen:
* [ESLint Docs](https://eslint.org/docs/latest/)
* [Bcrypt](https://www.npmjs.com/package/bcrypt)
* [Express-Session](https://www.npmjs.com/package/express-session)
* [Dotenv](https://www.npmjs.com/package/dotenv)

## Week 5
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
Ik heb onderzocht hoe er cookie session aangemaakt kan worden, en de ingevulde data direct wordt verwerkt en toegepast op andere elementen, zoals de gebruikersnaam. Ook hierbij het verschil in `express-session` tussen een Cookie session en een gewone Session. 
Hiernaast verder onderzoek gedaan naar 'Translation', 'Two Factor verification' & 'Image uploads'. 

***

#### Verbeelden en conceptualiseren: 
Op het gebied van Privacy & Gebruiksvriendelijkheid hebben wij gedaan deze week:
* Als iemand inlogt en de link doorstuurt naar iemand anders en deze opent, wordt er eerst gecheckt of er een session is aangemaakt. Zo niet moet er eerst ingelogd worden.
* In het geval er een session is aangemaakt, hoeft er niet constant opnieuw ingelogd te worden, d.m.v. de session te linken aan de gebruiker en te checken of deze al bestaat. 

***

#### Prototype:
Deze week was een mindere week in het licht van productiviteit in de back-end, gezien we behoorlijk ver vooruit aan het lopen waren, en we tijd moesten geven aan de front-end om op een lijn te komen. Toch hebben we nog het een en ander gedaan:
* Zowel EDIT user & DELETE user zijn toegevoegd en geoptimaliseerd.
* Een gebruiker kan nu uitloggen en hierbij zijn session vernietigen. 
* Er is een opstart gemaakt van `Multer` en file uploading. We hebben hierbij gekozen voor `Multer`, omdat deze in de bronnen stond van de les, echter zijn we wel van plan nog onderzoek te doen.

***

#### Evalueren:
##### Voor in het vervolg:
* "Multer" onderzoeken en wellicht toevoegen.
* Kwaliteit van de code. Kan het korter? Sneller?
* Vertaling mogelijkheden voor de site doornemen
* 2-stap telefoon verificatie verder onderzoeken

***

#### Samen ontwerpen
De samenwerking bestond voornamelijk voor mij uit werken met Dante en samen hebben we de volgende dingen gedaan:
* We hebben de CRUD opgelost/toegevoegd
* Errors bekeken en poging gedaan om ze allemaal op te lossen
* Kijken naar alle benodigdheden voor de back-end en deze vervullen

We hebben geen echte feedback gegeven deze week, omdat we allemaal erg gefocust waren op het project zelf.

### Bronnen:
* [Multer](https://www.npmjs.com/package/multer)

## Week 6:
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
We hebben onderzoek gedaan naar `Multer` en andere manieren om foto's op te slaan in de database. In ons onderzoek zijn we langs de volgende informatie en conclusies gekomen: 
Er zijn 3 manieren waarop we de foto's kunnen opslaan. We kunnen de foto opslaan naar de database, we kunnen een string in de database opslaan die is gelinkt met de foto en we kunnen de foto opslaan in de code. Dat laatste is wat `Multer` doet, dit maakt wel dat we dus de foto's in onze code moeten opslaan, en niet in de database. Dit willen we eigenlijk niet, dus zijn we verder opzoek gegaan naar een andere 'File storage systems'. Hierbij zijn we langs GridFs gekomen, een door MongoDB ondersteunt storage system voor grote files van boven de 16 MB. 
Echter hebben we besloten dit voor later te bewaren, gezien dit goed genoeg is voor nu. 

***

#### Verbeelden en conceptualiseren: 
Op het gebied van conceptualiseren hebben gewerkt aan toegankelijkheid en gebruiksvriendelijkheid:
* Verschillende soorten foto's kunnen worden geüpload voor verschillende gebruikers. 
* Foto's worden opgeslagen in een string in de database.

Foto's opslaan van de gebruiker kan op meerdere manieren en zijn verschillende packages voor. Het kan worden opgeslagen als foto in de database, het kan worden opgeslagen als een string in de database, en het kan opgeslagen worden in de code. Wij hebben gekozen te gaan met het laatste, omdat het anders erg ingewikkeld werd met de packages. In plaats daarvan zijn we dus gegaan met `Multer`, een middleware speciaal voor het uploaden van foto's naar de code en opslaan in de bestanden.

<img width="623" alt="Screenshot 2024-05-31 at 09 46 04" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/e954096d-cab2-4e78-9d15-addadcc6fcd6" alt="Screenshot van Multer Middleware in onze code">

<img width="619" alt="Screenshot 2024-05-31 at 09 59 05" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/ec4eeee2-597b-4993-bc7b-edb895ef48ea">

***

#### Prototype:
Er is voornamelijk veel progressie geweest in de front-end, waarin wij als de back-end grotendeels alleen communicatie hebben geleverd om het inlog formulier zo kwalitatief hoog te houden, en de User Model goed overeen te laten komen met het formulier. 
Echter zijn we ook een paar errors tegengekomen, die uiteindelijk duidelijk werden gemaakt door dat er geen wachtwoord of mail werd opgevraagd, terwijl deze wel verplicht waren. 

***

#### Evalueren:
Er zijn nog een paar kleine dingen die toegepast moeten worden uit belang van de gebruiker:
* Wachtwoord resetten
* Wachtwoord vergeten, en verificatie per mail.

Naast deze kleine dingen is alles wat er nog moet komen een "finishing touch" aan de back-end. Echter lijkt het mij handig om eerst ervoor te zorgen dat alles goed werkt en dat alle errors uit de code zijn verwerkt. 
Maar, met onze ogen gericht op verbeteringen zijn extra mogelijkheden als SMS verificatie, of de vertaling van de website gebaseerd op iemands taal voorkeur nog altijd van belang en zal ik ook verder onderzoek naar blijven doen. 

***

#### Samen ontwerpen:
* Deze week is er veel samengewerkt tussen de back-end en de front-end. Samen hebben we met het team gekeken naar het registratie formulier en hoe deze verbonden is met de back-end en de data wordt opgeslagen in de database.
* Ook hebben we elkaar geholpen met de wiki, waarin we elkaar ondersteuning hebben gegeven in de formulatie 

De feedback sessie van deze week bestond voornamelijk uit het kijken naar elkaars Wiki. Hierin heb ik wat suggesties gegeven in een poging hun te helpen hun wiki te verbeteren. 

### Bronnen

## Week 7:
### Wat heb ik gedaan deze week per competentie:
#### Orienteren en begrijpen:
Samen hebben we deze week gekeken naar alle benodigdheden. Ik heb geprobeerd dit wat te pushen, omdat we niet erg bekend leken te zijn met elkaars focuspunten. Hieruit hebben we een klein gesprek gehad waar de volgende verbetering/toevoegingspunten zijn gekomen:

<img width="548" alt="Screenshot 2024-06-03 at 13 56 55" src="https://github.com/dutchcalcifer/CMD-Block-Tech-Group-3/assets/124315220/4232dc6f-e470-4edf-9da4-61a9cd1f96f3">

***

#### Verbeelden en conceptualiseren: 


Reset-password is een package voor die gebruikt kan worden met mail. 




# Feedback & Hulpvragen:
## Feedback vragen:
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
Een session is een manier om (op korte termijn) data op te slaan wanneer een gebruiker interactie met de site heeft. Een cookie kan geen data in een database opslaan, maar slaat het op in de browser client, zoals hun voorkeur, etc. Dit is voor lichte sites erg prettig, maar voor grote sites is een echte sessie handig, waarin ze de cookies opslaan in de database. Voor ons zou een cookie-session genoeg zijn geweest, maar omdat wij in de back-end wilde oefenen hoe het zou zijn voor een groter bedrijf, hebben we besloten te gaan met het opslaan van de session. 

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
Het is erg lastig om in de tijd die we hebben een telefoon verificatie goed toe te passen. Dit komt om verschillende redenen zoals dat we ook een phone number check nodig zouden hebben, wat ook erg lastig wordt, gezien er geen SMS support is van NPM. Daarnaast zou er eigenlijk ook dan een phone number auto correction & andere vormen van 2 step verification langs komen, die we niet willen gebruiken. 

## GridFS & File storage systems:
* https://bsonspec.org/
* https://www.mongodb.com/developer/products/mongodb/storing-large-objects-and-files/
* https://www.mongodb.com/docs/manual/core/inmemory/
* https://www.mongodb.com/docs/database-tools/mongofiles/#mongodb-binary-bin.mongofiles
* https://www.mongodb.com/docs/manual/core/gridfs/

### Conclusie: 
Al is een online File Storage beter, zowel voor beveiliging, als voor kwaliteit van de server, maar de enige goede manier om dit te verkrijgen is door een betaalde server te creëeren. Dit is iets wat we niet gaan doen voor een school project, dus houden we het toch maar op `Multer` een NPM ondersteunde package die helpt bestanden op te slaan in de code. 


