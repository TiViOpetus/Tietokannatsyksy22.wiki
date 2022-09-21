# Tulosjoukko
Kyselyn tulokset muodostavat ns. tulosjoukon (result set). Tulosjoukkoa voi käyttää toisen kyselyn ehtona, jolloin kyseessä on alikysely (sub query). Tulosjoukkoja voidaan myös käsitellä joukko-opillisilla (set theory) operaatioilla.

## Alikysely
Kun kyselyn ehtona käytetään toisen kyselyn tulosjoukkoa, puhutaan alikyselystä. Seuraavassa esimerkissä on alikysely:

```sql
SELECT b.etunimi, b.sukunimi, b.opiskelijanumero FROM opiskelija b
WHERE b.nimi IN 
	(SELECT a.nimi FROM ryhma a
	WHERE a.vastuuopettaja = 'Mikko Viljanen')
```
IN-lauseessa on alikysely, jolla haetaan Mikko Viljasen ohjaamat ryhmät. Nämä ovat ehtona opiskelijatietojen pääkyselyssä.
## Unioni
Unionissa yhdistetään kaksi tai useampia tulosjoukkoja. Jos jokin alkio (tietue) esiintyy useammassa tulosjoukossa, se on yhdistelmässä kuitenkin vain kerran. Seuraavassa esimerkissä yhdistetään kaksi taulu unionin avulla:

```sql
-- Pikkujoulukutsut
-- Valitaan työntekijät
SELECT a.nimi FROM toissa a

-- Yhdistetään tulosjoukko 
UNION

-- Valitaan eläkeläiset
SELECT a.nimi FROM elakkeella a
```
## Leikkaus
Leikkauksella (intersection) selvitetään kahden joukon yhteiset alkiot eli tietueet, jotka löytyvät molemmista kyselyiden tulosjoukosta:

```sql
-- Eläkkeelle kuluvana vuonna jääneet
-- Valitaan työntekijät
SELECT nimi FROM toissa 

-- Muodostetaan leikkaus
INTERSECT

-- Valitaan eläkeläiset
SELECT nimi FROM elakkeella 
```
## Erotus
Erotus (exception) poistaa tulosjoukosta toisen tulosjoukon alkiot, esimerkiksi:

```sql
-- Työntekijät, jotka eivät ole jääneet vielä eläkkeelle
-- Valitaan työntekijät
SELECT a.nimi FROM toissa a

-- Muodostetaan erotus
EXCEPT

-- Valitaan eläkeläiset
SELECT a.nimi FROM elakkeella a
```

Joukko-opilliset operaatiot yksinkertaistavat tulosjoukkojen käsittelyä. Kaikki SQL-tietokannat eivät tue joukko-oppia. Esimerkkejä ongelman kiertämistestä löytyy [ict-opinnot-sivustosta](http://ict-opinnot.raseko.fi/_layouts/15/start.aspx#/Arkisto/Forms/AllItems.aspx?RootFolder=%2FArkisto%2FTietokantojen%20perusteet&FolderCTID=0x01200052CBE0D9A848BB4797642D3AAFB5243F&View=%7B382500F7%2DF2CF%2D4098%2DB5FF%2D662CDDE4D886%7D) 

> :warning: Edellinen linkki toimii muualla paitsi opetusverkon luokissa. Jos olet luokassa url:n alkuosa pitää olla `http://ict-opinnot.starasoft.intra`

## Koostefunktiot
Silloin, kun halutaan laatia yhteenvetoja, kuten laskea rivimääriä, yhteissummia tai tilastollisia tunnuslukuja, käytetään koostefunktioita (aggregate function). Seuraavassa esimerkissä lasketaan lainassa olevien tietokoneiden määrä:

![image](https://user-images.githubusercontent.com/24242044/191434827-28092ad7-08a0-4e1c-ad3d-d8be20083585.png)


```sql
SELECT COUNT(sarjanumero) AS kpl
FROM	lainaus a
WHERE a.palautuspaiva ISNULL
```

Tulosjoukoksi saadaan lainassa olevien koneiden määrä:

![image](https://user-images.githubusercontent.com/24242044/191433677-0514cae1-52ad-4e6a-b13e-1cee91da51cd.png)

Jos haluttaisiin laskea luokittain kuinka paljon koneita on lainassa, SQL-koodi näyttäisi seuraavalta:

```sql
-- Lasketaan ryhmittäin (luokittain) lainassa olevien koneiden määrä
SELECT a.nimi, COUNT(b.sarjanumero) AS kpl

-- Määritellään taulujen välinen liitos 
FROM opiskelija a INNER JOIN lainaus b ON a.opiskelijanumero = b.opiskelijanumero

-- Määritellään ehdoksi, ettei konetta ole palautettu
WHERE b.palautuspaiva ISNULL

-- Ryhmitellään kappalemäärät luokittain
GROUP BY a.nimi
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/24242044/191437477-23da439f-8844-439a-b142-e9ab36f2a3c6.png)
