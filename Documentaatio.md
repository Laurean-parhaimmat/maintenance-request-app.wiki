## Sovelluksen kuvaus<br>
### Tarkoitus<br>
Huoltopyyntösovellus voisi toimia tosi selkeästi niin, että siinä on kaksi käyttäjätyyppiä: asukas/käyttäjä ja huolto/ylläpitäjä. 

Käyttäjän näkökulmasta sovellus voisi toimia näin: käyttäjä kirjautuu sisään, näkee etusivulla omat huoltopyyntönsä ja niiden tilan. Hän voi painaa “Tee uusi huoltopyyntö”, valita esimerkiksi kategorian Sähkö, Vesi, Lämmitys, Ovet/Lukot, Muu, kirjoittaa lyhyen otsikon ja kuvauksen sekä halutessaan ilmoittaa asunnon numeron. Kun pyyntö lähetetään, sille tulee automaattisesti tila Uusi. 

Huollon käyttäjä näkisi kaikki avoimet pyynnöt omassa näkymässään. Kun huoltaja ottaa työn käsittelyyn, hän vaihtaa tilaksi Käsittelyssä. Kun ongelma on korjattu, tila vaihdetaan Valmis. Käyttäjä näkee saman muutoksen omasta sovelluksestaan. 

Prosessi olisi siis hyvin yksinkertainen: 
Uusi huoltopyyntö → Uusi → Käsittelyssä → Valmis 

Sovelluksessa voisi olla esimerkiksi neljä pääsivua: 
Etusivu – esimerkiksi “2 avointa huoltopyyntöä” ja viimeisimmät pyynnöt.  

Uusi huoltopyyntö – lomake uuden ilmoituksen tekemiseen.  
Omat pyynnöt – lista kaikista käyttäjän lähettämistä pyynnöistä.  
Pyynnön tiedot – tarkemmat tiedot yhdestä huoltopyynnöstä ja sen nykyinen tila.  

Ylläpitäjälle ei tarvitse tehdä kokonaan erillistä sovellusta. Kirjautumisen jälkeen rooli voisi vain määrittää, mitä hän näkee. Tavallinen käyttäjä näkee omat pyynnöt, kun taas huolto näkee kaikki pyynnöt ja saa esimerkiksi napit “Aloita käsittely” ja “Merkitse valmiiksi”. 

Tietokannankin voisi pitää todella yksinkertaisena. Yksi users-taulu käyttäjille ja yksi maintenance_requests-taulu huoltopyynnöille. Huoltopyynnössä voisi olla esimerkiksi käyttäjän ID, otsikko, kuvaus, kategoria, asunto, tila ja luontipäivämäärä. 

### Kohderyhmä<br>
Tähän tekstiä.

### Keskeiset ominaisuudet
Tähän tekstiä.

## Käyttäjät ja käyttötapaukset<br>
### Käyttäjäroolit<br>
Tähän tekstiä.
### Käyttötapaukset<br>
Tähän tekstiä.

## Vaatimukset<br>
### Toiminnalliset vaatimukset<br>
Tähän tekstiä.
### Muut vaatimukset<br>
Tähän tekstiä.

## Tekninen toteutus<br>
### Teknologiat<br>
REACT, mongoDB, vite
### Arkkitehtuuri<br>
Tähän tekstiä.
### Tietokanta ja integraatiot
* mongoDB

## Käyttöliittymä<br>
### Näkymät<br>
Tähän tekstiä.
### Käyttöliittymäkuvat
Tähän tekstiä.

## Testaus<br>
### Testaus<br>
Olisi hyvä, että testaus suoritetaan myös prosessien mukaisesti.
### Tulokset<br>
Tähän tekstiä.

## Julkaisu ja ylläpito<br>
### Julkaisu

## Jatkokehitys<br>