## **Sovelluksen kuvaus**<br>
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

**Kohderyhmä**<br>
Keskeiset ominaisuudet

**Käyttäjät ja käyttötapaukset**<br>
Käyttäjäroolit<br>
Käyttötapaukset<br>


**Vaatimukset**<br>
Toiminnalliset vaatimukset<br>
Muut vaatimukset<br>

**Tekninen toteutus**<br>
Teknologiat<br>
REACT, mongoDB, vite
Arkkitehtuuri<br>
Tietokanta ja integraatiot

**Käyttöliittymä**<br>
Näkymät<br>
Käyttöliittymäkuvat

**Testaus**<br>
Testaus<br>
Tulokset<br>

**Julkaisu ja ylläpito**<br>

**Jatkokehitys**<br>