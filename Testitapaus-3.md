### Testitapaus ID  : 1992

  * Testitapauksen suunnittelija: Ville, Jenna, Tatu
  * Testitapauksen hyväksyjä: Pierumies
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 26.06.2015 - Ville, Jenna, Tatu - testitapaus luotu

### Testin kuvaus

Minkä kokoisia ruokanappuloita ruokinta-automaatti pystyy käsittelemään.

### Testin tavoite

Pyritään löytämään sopiva ruokanappulakoko automaatille.

### Linkit

  * Vaatimus: [] Ruokinta-automaatin pitää pystyä syöttämään ruokanappuloita   
  * Käyttötapaus: [Käyttötapaus 9: Lisälaitteen toiminta]
  * Ominaisuus: [Ruokintalaite]

### Alkutilanne (Pre-state): 

Laite on käyttövalmiina, Ruokintalaite on asennettu

### Testiaskeleet (Test Steps)

Testataan ruokintalaitetta seuraavilla eri ruokanappuloilla.
 1. Pieni ruokanappula
 2. Keskikokoinen ruokanappula
 3. Iso ruokanappula

### Huomioitava testin aikana

 * *Huomioi:* Ruokanappula ei saa jumiutua
 * *Huomioi:* Ruokanappula ei saa rikkoutua automaatin sisälle 

### Testin lopputilanne (End-State)

-Sopiva ruokanappula löytyi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Ruokanappula menee automaatin läpi ongelmitta
FAIL Ruokanappula rikkoutuu tai jumiutuu