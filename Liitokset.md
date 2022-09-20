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
Ilman liitosehtoa saataisiin järjettömiä tuloksia eli ns. karteesinen tulo (Cartesian product)