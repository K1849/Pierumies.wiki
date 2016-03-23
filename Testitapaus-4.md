### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ville, Tatu, Jenna
  * Testitapauksen hyväksyjä: Pierumies
  * Luontipvm : 23.03.2016
### Päivityshistoria

* versio 0.1 - 26.06.2015 - Ville, Tatu, Jenna - testitapaus luotu

### Testin kuvaus

Tarkistetaan että PetCapsuleHub näyttää oikean määrän jäljellä olevia ruokanappuloita.

### Testin tavoite

Tavoitteena selvitää mikä vikana, jos PetCapsuleHub näyttää väärän määrän jäljellä olevia ruokanappuloita.

### Linkit

  * Vaatimus: [] Ruokanappuloiden määrä pitää voida nähdä etänä PetCapsuleHubista   
  * Käyttötapaus: [Ruokintalaite]
  * Ominaisuus: [Ruokintalaite]

### Alkutilanne (Pre-state): 

Ruokintalaite täynnä, Hub näyttää oikean määrän ruokanappuloita

### Testiaskeleet (Test Steps)

 1. Lisätään automaattiin 1kg ruokanappulaa
 2. Määrätään automaatti antamaan 500g eli 50% ruuasta häkkiin(kissalle)
 3. Mitataan jäljelle jäävä ruokamäärä ja punnitaan sen erillisellä vaa'alla.
 4. Toista edelliset eri ruokamäärillä. (Esim. 200g, 100g, 50g)

### Huomioitava testin aikana

 * *Huomioi:* Erillinen vaaka tulee olla luotettava.

### Testin lopputilanne (End-State)

 * Ruokinta-automaatti näyttää oikean määrän jäljellä olevasta ruuasta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Ruokinta-automaatin näyttämä tulos täsmää erillisen vaa'an lukemaan.
FAIL Ruokinta-automaatin näyttämä tulos ei täsmää erillisen vaa'an näyttämään lukuun.