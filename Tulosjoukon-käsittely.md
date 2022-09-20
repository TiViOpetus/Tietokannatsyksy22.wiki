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
