### Testitapaus ID  : 1995

  * Testitapauksen suunnittelija: Ville, Tatu, Jenna
  * Testitapauksen hyväksyjä: Pierumies
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Ville, Tatu, Jenna - testitapaus luotu

### Testin kuvaus

Testataan kuinka hyvä internetyhteys tarvitaan sujuvan kuvan ja äänen välittämiseen.

### Testin tavoite

Yritetään löytää minimiyhteysnopeus, jolla kuva ja ääni välittyy sujuvasti

### Linkit

  * Vaatimus: [] Paras videokuvan laatu voidaan saavuttaa 4mb/s yhteydellä.   
  * Käyttötapaus: []
  * Ominaisuus: [Videopuhelu]

### Alkutilanne (Pre-state): 

Yhteys avattu 10mb/s yhteydellä

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet verkkoyhteyden nopeuksilla
 1. 6mb/s
 2. 5mb/s
 3. 4mb/s
 4. 3.5mb/s
 5. 3mb/s

### Huomioitava testin aikana

 * *Huomioi:* esim. Videokuva ei saa pätkiä 4mb/s tai sitä paremmalla yhteydellä.
 * *Huomioi:* esim. Alle 4mb/s yhteydellä voidaan ottaa käyttöön heikompi kuvan tarkkuus. 

### Testin lopputilanne (End-State)

- Videokuva toimii sujuvasti 4mb/s yhteydellä.
- Nopeuden laskiessa 4mb/s alle, otetaan käyttöön epätarkempi kuvanlaatu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuva ei pätki 4mb/s tai sitä paremmalla yhteydellä.
FAIL Kuva pätkii 4mb/s tai sitä paremmalla yhteydellä.