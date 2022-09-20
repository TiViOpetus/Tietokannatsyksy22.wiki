# Tulosjoukko
Kyselyn tulokset muodostavat ns. tulosjoukon (result set). Tulosjoukkoa voi käyttää toisen kyselyn ehtona, jolloin kyseessä on alikysely (sub query). Tulosjoukkoja voidaan myös käsitellä joukko-opillisilla (set theory) operaatioilla.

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