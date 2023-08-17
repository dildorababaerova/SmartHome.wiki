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


##Tietokantapalvelin
Asiakas käyttää ennestään PostgreSQL-palvelinta, joten sovelluksen tietokannaksi tulee PostgreSQL 14.
| Linkki | Sisältö |
| --- | --- |

## Välityspalvelin
Asiakkaalla on käytössä Linux-pohjainen NGINX-palvelin, joka toimii reverse proxy tilassa ja välittää varsinaisen web-palvelemen tiedot asiakasohjelmistölle.
| Linkki | Sisältö |
| --- | --- |


#  Asiakasvaatimukset
Asiakas haluaa, ettää sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erillaisella laitteilla. Sää ja sähkön hintatietoja tutkitaan useimmiten älypuhelimen näytöltä. Myöhemmin on tarkoitus lanseerata tabletilta käyttävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokonelta. Varsinaisesta kotiautomaatiosta huolehditaan Raspberry Pi -mikro-ohjaimen avulla.
2. Sovelluksen pitää näyttää sänkön hinta seuraavalle 24h jaksolle. Tiedot julkaistetaan päivittäin klo.12.00
3. Sovelluksen pitää näyttää paikkakunnan sääennuste seuravalle 5:lle vuorokaudelle.
4. Käyttäjän on voitava määritellä itse sähköhinnan "kipuraja", jonka yli menevien tuntien pitää erottua selkeästi
5. Sovelluksen pitää kerätää historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät, sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan, että käyttäjät eivät tunne esim. tunne älylaitteissa käyttäviä eleitä. Niille voidaan rakentaa tuki, mutta sovellusta on voitava käyttää myös pelkien painikkeiden avulla.




