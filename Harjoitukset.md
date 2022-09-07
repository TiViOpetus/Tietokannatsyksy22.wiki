# Tietokannan suunnittelu

Tietokannan suunnittelu alkaa **tietotarveanalyysin** tekemisellä. Yksinkertaistettuna siinä mietitään, mitä tietoja tietokantaan halutaan tallentaa. Niitä kutsutaan **lähtötiedoiksi**. Tiedoista halutaan jalostaa käyttökelpoista informaatiota raporttien tai tekoälypohjaisten analyysien perusteella. Näitä tietoja kutsutaan **tulostiedoiksi**. Kun nämä ovat selvillä tehdään ns. **tietovarastoanalyysi**, jossa mietitään, mikä on järkevä tapa tietojen tallentamiseen: tiedostopohjainen tallennus tai tietokantaan tallentaminen. Jos päädytään tietokantaan, mietitään käytetäänkö relaatiotietokantaa vai ei-relaatiotietokantaa. 

## Relaatiotietokannat

Perinteisesti kaupallishallinnolliset tietokannat ovat olleet SQL-pohjaisia (Structured Query Language). Seuraavassa harjoituksessa rakennetaan SQL-pohjainen tietokanta koulun kannettavien tietokoneiden lainaamiseksi opiskelijoille.

### Lähtötiedot
Järjestelmään halutaan syöttää:

* opiskelijan tiedot -> henkilö- ja yhteystiedot
* ryhmän tiedot -> luokka tai muu ryhmä, jossa opiskelee
* tietokoneen tiedot -> mallitiedot ja keskeiset ominaisuudet (muisti, levytila jne.)
* lainaustapahtuman tiedot -> lainaus- ja palautuspäivä

### Tulostiedot

* Ryhmän lainaukset lukukausittain
* Lainassa olevat tietokoneet
* Lainaukset opiskelijoittain
* Eniten lainatut koneet
* Vähiten lainatut koneet