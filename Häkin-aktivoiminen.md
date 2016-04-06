### Käyttötapaus 2: Häkin aktivoiminen

Käyttäjä liittää ostamansa häkin omaan PetCapsule-tunnukseen.

![usecase häkin aktivointi](https://www.lucidchart.com/publicSegments/view/94bcc3a4-7d34-41d4-a69d-91331968c7b8/image.png)


###Laatija	Tatu Viitikko

  * 10.2.2016 / 1.0
  * PetCapsule-häkin aktivointi/yhdistäminen sivuston tunnuksiin.
	
### Käyttäjäroolit

  * rooli 1	käyttäjä/asiakas	Luku- ja kirjoitusoikeudet omiin tietoihin
  * rooli 2	tukihenkilö	        Täydet oikeudet

### Esitiedot/ehdot	

  * Käyttäjä omistaa PetCapsule-häkin.
  * Käyttäjä on kirjautunut tunnuksillaan sivustolle.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä klikkaa Yhdistä häkki tunnukseen-kohtaa
  * 2	Sivusto pyytää häkin aktivointitunnusta
  * 3	Käyttäjä syöttää tunnuksen joka on tullut häkin mukana
  * 4   Sivusto aktivoi häkin ja liittää sen kirjautuneeseen tunnukseen

### Poikkeukset
 
  *  P1  Mikäli koodi on kirjoitettu väärin, ei aktivointi luonnollisesti onnistu.
  *  P2  Myös jos koodi on jo aktivoitu toiseen käyttäjään, ei aktivointi onnistu

### Lopputulos	

Käyttäjän ostama häkki on nyt aktivoitu ja liitetty tunnukseen. Häkin tietoja pystyy nyt seuraamaan PetCapsule Hubista.

### Käyttötiheys

Häkin aktivointi tapahtuu kerran.