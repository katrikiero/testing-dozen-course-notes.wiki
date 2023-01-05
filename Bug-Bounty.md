## Crowdsourcing testing

**[Testlio](https://testlio.com)**

**[Utest](https://www.utest.com)**

**[Hackrfi](https://hackr.fi)**

Ohjelmien kautta voi tehdä testausta ja tehdystä työstä saa eri tasoisia palkkioita riippuen löydetyn bugin tasosta.

## Bugbounty

Testaaminen (ja bugbounty) on laillista jos on mukana ohjelmassa. Kaikkea verkossa olevaa ei saa testata miten haluaa, koska se voi olla laitonta. Ohjelmissa kerrotaan, että mitä osioita sivustoista tai apeista saa testata.

[Video aiheesta](https://www.youtube.com/watch?v=2e-DI9HH4AA)

## SQL injections

Testejä voi lähteä harjoittelemaan aloittamalla yhden haavoittuvuuden (bug class) testauksesta ja tutkimisesta. Valitsen ensimmäiseksi luokaksi SQL-haavoittuvuudet (SQL injections).

Siitä löytyy myös [Github repo](https://github.com/payloadbox/sql-injection-payload-list).

Muita Bug classeja, joihin palaan myöhemmin:

CGI
XML
PHP

## Työkaluja

Burp suite:lla pystyy selvittämään mitä pyyntöjä (request) ja vastauksia (response) koneet lähettävät toisilleen. Niistä selviää mm. sivuston käyttämä palvelimen tyyppi ja PHP-versio. Vanhat versiot voivat sisältää haavoittuvuuksia. jotka pystyy hakkeroimaan.

[Opetusvideo Burp-suiten käytöstä](https://youtu.be/IWWYNDiwYOA)


