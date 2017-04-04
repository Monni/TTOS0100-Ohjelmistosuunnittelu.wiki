# Vaatimusmäärittely

Dokumentin tehtävä on määritellä projektille asetetut vaatimukset. Dokumentti on alati muuttuva, kun vaatimukset päivittyvät.

## Dokumentin versionumero

Versionumero 0.13

## Materiaalin luokittelu

Dokumentti on julkinen.

## Sisältö
* [Johdatus](#johdatus)
* [Palvelukuvaus](#palvelukuvaus)
* [Tilaaja](#tilaaja)
* [Toimittaja](#toimittaja)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Palvelun yleiset vaatimukset ja rajoitukset](#palvelun-yleiset-vaatimukset-ja-rajoitukset-general-requirements-and-restrictions)
* [Käyttötapaukset](#k%C3%A4ytt%C3%B6tapaukset)
* [Palvelun tärkeimmät ominaisuudet](#palvelun-t%C3%A4rkeimm%C3%A4t-ominaisuudet)
* [Palveluun liittyvät toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
* [Palveluun liittyvät ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset)
* [Riskienhallinta](#riskienhallinta)
* [Prototyyppi](#prototyyppi)


## Johdatus
Vaatimusmäärittely on toteutettu kurssin TTOS0100-Ohjelmistosuunnittelu -kurssin harjoitustyöksi Jyväskylän Ammattikorkeakoulussa. Projektin tilaajana toimii Karo Saharinen.

Vaatimusmäärittely on luotu ratkaisuksi tilaajan ongelmasta luoda työkalu opinnäytetöiden palautukseen ja arviointiin.
JAMKin nykyinen paperiprosessi on auttamattomasti vanhentunut ja lannistaa jo työelämään kiinnipäässeitä opiskelijoita viimeistelemästä omia opinnäytetöitään.
Opinnäytetyöprosessin muuttaminen sähköiseksi on kustannustehokasta ja helpottaa sekä nopeuttaa prosessia.

## Palvelukuvaus
Opinnäytetyön arviointityökalu (Täsmäsää). Täsmäsää on Web-pohjaisesti toimiva palvelu, mikä tarjoaa JAMKin kouluttajille mahdollisuuden opiskelijoiden opinnäytetöiden ohjaukseen ja arviointiin paperittomasti, sekä alustariippumattomasti.
Opiskelijalle palvelu tarjoaa täyden prosessin opinnäytetyön aloittamisesta, versionhallinnasta aivan opinnäytetyön viimeistelyyn saakka.

## Tilaaja
Karo Saharinen, JAMK.

## Toimittaja
Miika Avela, H4211.
Jyväskylän ammattikorkeakoulun, kolmannen vuosiasteen opiskelija.

## Asiakastarina
Olli Opiskelija on saanut Taavi Tilaajalta toimeksiannon opinnäytetyöstä.
Olli kirjautuu Täsmäsäähän, missä täyttää opinnäytetyöehdotuksen, minkä jätettyään ehdotuksen jättämisestä
välittyy tieto Kalevi Koulutusvastaavalle.
Kalevi Koulutusvastaava hyväksyy opinnäytetyöaiheen ja valitsee opinnäytetyölle kolme arvioitsijaa: Arvo Arvioijan, Aune Arvioijan, sekä Ville Vertaisarvioijan.

Olli Opiskelijalla on nyt käytössään versionhallintajärjestelmä, mihin hän lähettää aina uusimman version opinnäytetyöstään väliarvioitavaksi Arvo Arvioijalle, ennen lopullista arviointia.
Arvo Arvioija saa sähköpostin väliarviointikierroksella kulkevasta opinnäytetyöstä, minkä hän käy lukemassa ja arvostelemassa. Arvostelu synnyttää sähköpostin Olli Opiskelijalle saapuneesta väliarviosta.
Olli Opiskelija tekee ehdotetut muutokset ja lähettää sen edelleen väliarvioitavaksi. Sama toistuu kunnes Olli Opiskelijan eikä Arvo Arvioijan mielestä korjattavaa enää löydy.
Tällöin opinnäytetyö lähtee viimeiselle arviointikierrokselle, milloin Arvo Arvioija, Aune Arvioija, sekä Ville Vertaisarvioija saavat jokainen sähköpostin arviointia odottavasta opinnäytetyöstä.
Olli Opiskelija kirjoittaa itsearvioinnin opinnäytetyöstään, sekä odottaa muiden arviointeja. Kun kaikki ovat valmiina, opinnäytetyön arvosana on nähtävillä Täsmäsäässä ja Olli Opiskelija saa sähköposti-ilmoituksen luettavissa olevasta arvosanasta.


## Sidosryhmät ja profiilikuvaukset
![Stakeholders](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/blob/master/img/vaatimusmaarittely/stakeholders.jpg)

|Sidos|
|:---:|
|[Opiskelija](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#opiskelija-olli)|
|[Koulutusvastaava](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#koulutusvastaava-kalevi)|
|[Arvioija 1](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#arvioija-arvo)|
|[Arvioija 2](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#arvioija-aune)|
|[Vertaisarvioija](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#vertaisarvioija-ville)|
|[Tilaaja](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Profiilikuvaukset#tilaaja-taavi)|

## Palvelun yleiset vaatimukset ja rajoitukset (General requirements and restrictions)

    - Palvelun käyttö on täysin turvallista
    - Palveluun ladatut tiedostot pysyvät palvelussa julkaisu/arvosteluvaiheeseen saakka
    - Seuraavat henkilöt kirjautuvat palveluun ASIO/vastaavilla koulun tunnuksilla:
        - Opiskelija
        - Vertaisarvioija
        - Ensimmäinen ohjaaja/arvioija
        - Toinen ohjaaja/arvioija
        - Koulutusvastaava

## Käyttötapaukset

### Use case: Opinnäytetyön päivitys kohti viimeisintä versiota
![Use case 1](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/blob/master/img/vaatimusmaarittely/usecase1.JPG)

#### Kuvaus
Opiskelija lähettää Täsmäsäähän uusimman version opinnäytetyöstään.

#### Vaiheet
1. Käyttäjä avaa sovelluksen valitsemallaan selaimella
2. Käyttäjä kirjautuu sisään ASIO-tunnuksillaan
3. Käyttäjä lähettää uusimman version opinnäytetyöstään
4. Käyttäjä kirjautuu ulos ja sulkee selaimen

#### Poikkeukset
- Käyttäjä syöttää tunnuksensa väärin sisäänkirjautuessaan. Palvelu ei päästä käyttäjää sisään.
- Käyttäjä lähettää uusimman version opinnäytetyöstään virheellisessä tiedostomuodossa. Palvelu ei vastaanota tiedostoa ja huomauttaa käyttäjää muuttamaan sen oikeaan muotoon.

### Use case: Opinnäytetyöehdotuksen luonti ja hyväksytys
![Use case 2](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/blob/master/img/vaatimusmaarittely/usecase2.JPG)

#### Kuvaus
Tilaaja ehdottaa opiskelijalle opinnäytetyöaihetta. Opiskelija jättää aihe-ehdotuksen Täsmäsäähän.

#### Vaiheet
1. Tilaaja ehdottaa aihetta opiskelijalle
2. Opiskelija kirjautuu Täsmäsäähän
3. Opiskelija jättää opinnäytetyöaihe-ehdotuksen
4. Koulutusvastaava hyväksyy ehdotuksen ja valitsee arvostelijat
5. Opiskelija saa sähköposti-ilmoituksen hyväksytystä aihe-ehdotuksesta, sekä valituista arvostelijoista. Arvostelijat saavat sähköposti-ilmoituksen valinnastaan opiskelijan opinnäytetyöhön.

#### Poikkeukset
- Koulutusvastaava hylkää aihe-ehdotuksen. Opiskelija saa tästä sähköposti-ilmoituksen ja miettii yhdessä tilaajan kanssa uuden opinnäytetyöaiheen.
## Palvelun tärkeimmät ominaisuudet
|Ominaisuus|
|:---:|
|[Opinnäytetyön versioiden tarkastus ja palautteenanto](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Ominaisuus:-Opinn%C3%A4ytety%C3%B6n-versioiden-tarkastus-ja-palautteenanto)|
|[Muistutus arvostelijalle tarkastamattomasta työstä](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Ominaisuus:-Muistutus-arvostelijalle-tarkastamattomasta-ty%C3%B6st%C3%A4)|
|[Lopullinen opinnäytetyöarvostelu](https://github.com/Monni/TTOS0100-Ohjelmistosuunnittelu/wiki/Ominaisuus:-Lopullinen-opinn%C3%A4ytety%C3%B6arvostelu)|

## Palveluun liittyvät toiminnalliset vaatimukset

|ID|Kuvaus|
|:----:|:----:|
|TV001|Yksilöity sisäänkirjautuminen ASIO-tunnuksilla|
|TV002|Tapahtumailmoitukset sähköposti- ja/tai tekstiviestitse|
|TV003|Muistutukset arvioijille tarkastamattomista töistä|
|TV004|Palvelu käännetty usealle kielelle (FI/EN/SWE)|
|TV005|Opinnäytetyön luonti, vertaisarvioijan sekä tilaajan tietojensyöttö|
|TV006|Mahdollisuus muokata opinnäytetyön tietoja|
|TV007|Käyttäjäkohtaiset historiatiedot opinnäytetyön/-töiden tapahtumista|
|TV008|Palveluun lähetettyjen tiedostojen tulee olla luettavissa suoraan selaimelta, ilman tiedostojenlatausta|

## Palveluun liittyvät ei-toiminnalliset vaatimukset

|ID|Kuvaus|
|:----:|:----:|
|ETV001|Palvelun tulee toimia alustariippumattomasti|
|ETV002|Uptime tulee olla 99.9%|
|ETV003|Palvelun tulee toimia niin JAMKin sisäisessä verkossa, kuin ulkoverkossakin|
|ETV004|Palvelu kykenee skaalautumaan kuorman mukaan|
|ETV005|Suojattu yhteys palveluun|
|ETV006|Varmuuskopiot järjestelmästä ja tietokannasta aina tuoreita ja ulkopuolisessa palvelussa|

## Riskienhallinta

### Riskien vakavuusasteikko

|Vakavuusaste|Kuvaus|
|:---:|:---:|
|1|Lievästi vakava|
|2|Melko vakava|
|3|Hyvin vakava|

### Riskit

|ID|Kuvaus|Vakavuus|Toimenpiteet|
|:---:|:---:|:---:|:---:|
|RISK001|Palvelun serveri kaatuu|1|Käynnistetään serverit ja selvitetään syy tapauskohtaisesti, pyritään korjaamaan vianaiheuttaja|
|RISK002|Tietomurto|3|Selvitetään murron laajuus ja tietoturvaongelma, tarvittaessa palautetaan jokin aiemmista järjestelmän varmuuskopioista ja korjataan aukko|
|RISK003|Tietokanta korruptoituu|2|Palautetaan aiempi varmuuskopio uuteen tietokantaan|

### Prototyyppi
Palvelun fluidui-prototyyppi
[Prototyyppi](https://www.fluidui.com/editor/live/livePreview/cF84SXZCRnNjV2JUSFZxbkZ2UDN1OWxlZm9IQk5YcnllSA==)