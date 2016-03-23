### Testitapaus ID  : TCID1993

  * Testitapauksen suunnittelija: Ville, Tatu, Jenna
  * Testitapauksen hyväksyjä: Pierumies
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Ville, Tatu, Jenna - testitapaus luotu

### Testin kuvaus

Kuinka monta samanaikaista palveluun liittämistä palvelin kestää?

### Testin tavoite

Tarkistetaan, että palvelun kuormitusaste ei hidasta liikaa laitteen aktivointia. Aktivointi testataan palvelimen ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan tunnuksen aktivoimispyyntö palveluun saa kestää normaalisti korkeintaan (10) sekuntia   
  * Käyttötapaus: [Käyttötapaus 2: Häkin aktivoiminen]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, aktivointitunnuksia luotu, palveluun kirjauduttu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa aktivoimiseen kuluva aika

### Huomioitava testin aikana

 * *Huomioi:* Aktivointi yhdelle tunnukselle vain kerran.

### Testin lopputilanne (End-State)

 - Jokainen aktivointi eri koodeilla onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Aktivointii kului aikaa =< 10 sekuntia
FAIL Aktivointiin kului aikaa  > 10 sekuntia