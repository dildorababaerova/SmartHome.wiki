# Sovelluksen perusarkkitehtuuri 

Sovellus koostuu Web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arvointiin. Sivuston palvelin talentaa keräämänsä tiedot **SQL**
-pohjaiseen tietokantapalvelimeen. Sivusto toteutaan **MVC** -mallin mukaisesti **Node.js** - palvelimen avulla. Palvelimen hintatietoihin perusteella kodin sähkölaitteita voidaan ohjata **Raspberry PI** -mikrokontrollerin avulla.
![](https://github.com/dildorababaerova/SmartHome/blob/main/docs/pictures/Palvelinarkkitehtuuri.png)

| Linkki | Kuvaus |
| --- |--- |
|https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki|Perustietoja Node-pohjaisen API:n rakentamiseen|
|https://github.com/MikaVainio/Huoltotietokanta/wiki|Wikisivuilla joitakin hyödyllisiä linkkejä tukisivuihin|
|https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm|Tutoriaali Express-kirjaston käyttämisestä Node.js-palvelimessa|
|https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm|Node.js- ja Express-kirjastojen esittely MDN:n sivustolla|
| --- | --- |

