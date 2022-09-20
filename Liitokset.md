# Taulujen väliset liitokset
Silloin, kun kyselyssä tai näkymässä haetaan tietoja useammasta taulusta, pitää määritellä, miten taulut liittyvät toisiinsa. Pelkkä relaation määrittely ei yleensä riitä. Poikkeuksena on Microsoft SQL Server, joka muuttaa relaatiot automaattisesti sisäliitoksiksi (inner join). Muita tietokantoja käytettäessä liitokset määritellään joko graafisesti tai kirjoittamalla ne SQL-skriptiin.

![image](https://user-images.githubusercontent.com/24242044/191183953-7483f10f-27b6-46cc-a745-47bc4b0a7fac.png)

## Sisäliitos
Sisäliitoksessa tulosjoukkoon tulee tauluista vain ne rivit (tietueet), joissa vastinkenttien arvot ovat samat.

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a INNER JOIN opiskelija b ON a.nimi = b.nimi
```
Tulosjoukko on seuraava:

![image](https://user-images.githubusercontent.com/24242044/191189366-0cbf9b36-ffc1-46e8-aabd-662c35cb1495.png)



Esimerkissä ryhmä-taulun nimi-kentässä ja opiskelija-taulun nimi-kentässä pitää olla sama arvo, jotta tiedot päätyvät tulosjoukkoon (result set).
Ilman liitosehtoa saataisiin järjettömiä tuloksia eli ns. karteesinen tulo (Cartesian product). Seuraavassa esimerkissä liitosehtoa ei ole määritelty ja tuloksena on ryhmä-taulun rivimäärä x opiskelija-taulun rivimäärä tuloksia. Tämä on ns. ristiliitos (cross join) johon ei käytännössä koskaan pyritä.

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a, opiskelija b
```

Tulosjoukko näyttää tältä:

![image](https://user-images.githubusercontent.com/24242044/191190464-fc6572a0-cbc2-4b45-9340-fe71a1bebec7.png)

## Ulkoliitokset
Joskus halutaan toisesta taulusta kaikki rivit ja toisesta vain vastinrivit. Tällöin käytetään ulkoliitoksia. Niitä on kolme eri tyyppiä.

### Vasen ulkoliitos
Vasenta ulkoliitosta (left outer join) käytettäessä kyselyn vasemmasta taulusta halutaan kaikki rivit ja oikeanpuoleissta vain vastin rivit. Seuraavassa esimerkissä vasen ulkoliitos:

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a LEFT OUTER JOIN  opiskelija b ON a.nimi = b.nimi
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/24242044/191193420-895a03da-2527-444e-8738-4d4f4d0c76e7.png)

Noora Niemisellä on ryhmä, mutta siinä ei vielä ole opiskelijoita (etunimi ja sukunimi ovat NULL-arvoja)

### Oikea ulkoliitos
Oikealla ulkoliitoksella saadaan esimerkin opiskelija-taulun kaikki rivit ja vastin rivit ryhmä-taulusta. Opiskelijaa, jolla ei ole ryhmää ei voi syöttää, koska ryhmän nimi on pakollinen (not null).

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a RIGHT OUTER JOIN  opiskelija b ON a.nimi = b.nimi
```
Tulosjoukosta puuttuu nyt Noora Nieminen, koska hänen ryhmäänsä ei ole millään opiskelijalla.

### Täydellinen ulkoliitos
Jos halutaan molemmista tauluista kaikki rivit, käytetään täydellistä ulkoliitosta (full outer join):

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a FULL OUTER JOIN  opiskelija b ON a.nimi = b.nimi
```
![image](https://user-images.githubusercontent.com/24242044/191204051-4f0ebe8b-9726-42a2-9460-ec8f34d11bb0.png)

## Luonnollinen liitos
Jotkut tietokannan hallintajärjestelmät tukevat luonnollista liitosta (natural join). Siinä taulut liitetään toisiinsa saman nimisten kenttien perusteella eikä `ON`-määrettä käytetä lainkaan. Luonnollinen liitos vastaa sisäliitosta.

```sql
SELECT a.nimi, a.vastuuopettaja, b.etunimi, b.sukunimi 
FROM ryhma a NATURAL JOIN  opiskelija b 
```
> ☠️ Luonnollinen liitos on poistettu monista tietokannanhallintajärjestelmistä, koska se käyttää taulujen kaikkia saman nimisiä kenttiä ja tulosjoukko saattaa olla puuta-heinää. Vältä käyttöä ja korvaa se sisäliitoksella, jos joudut muokkaamaan toisen tekemää SQL-koodia.