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

Joukko-opilliset operaatiot yksinkertaistavat tulosjoukkojen käsittelyä. Kaikki SQL-tietokannat eivät tue joukko-oppia. Esimerkkejä ongelman kiertämistestä löytyy 