# Osa 1

Ihan alkuun Wireshark käynnistettiin. Verkkoliikennettä kaapattiin wifin kautta, sillä se on tavallisesti kotikoneessa käytössä. Sitten avattiin `https://www.yle.fi`-sivusto.

## Display filter

Kaappaus pysäytettiin, ja ensimmäisenä kokeiltiin suodattaa liikennettä display filterillä:

```text
dns.qry.name contains "yle.fi"
```
Alla olevassa kuvakaappauksessa on osa tuloksista.

![Ylen DNS-kyselyn vastaukset](images/wireshark1.png)
![DNS-vastauksen tarkemmat tiedot](images/wireshark2.png)

Kuvakaappauksista voidaan huomata, että suodatin näyttää DNS-kyselyitä ja vastauksia, joissa kysytty verkkotunnus sisältää `yle.fi`-tekstin. Jälkimmäisestä kuvasta voi nähdä, että `www.yle.fi` palautti useita IPv4-osoitteita, kuten `52.85.154.29` ja `52.85.154.9`.

Kokeilin seuraavaa näyttösuodatinta, kun yritin etsiä oikeaa IP-osoitetta. 

```text
tls.handshake.extensions_server_name contains "yle.fi"
```
Kyseisellä suodattimella löytyi Ylen verkkotunnuksiin liittyviä TLS-kättelyitä. `www.yle.fi`-osoitteen `Client Hello`-paketista voidaan havaita, että selain muodosti yhteyden IPv6-osoitteeseen.

Jotta saimme selville IP-osoitteen GeoIP sijainnin, piti Wiresharkissa ottaa käyttöön MaxMindin `GeoLite2-City.mmdb`-tietokanta. Sen kautta pystyttiin tutkimaan Ylen TLS-yhteyden IPv6-pakettia.

![IPv6:n Destination-osoite ja sijainti](images/wireshark3.png)

Kuten kuvakaappauksesta näkyy, Wireshark ilmoittaa GeoIP-sijainniksi Yhdysvallat (US) ja oman koneeni yhteyden sijainniksi Suomen (FI).

## Capture filter

Seuraavaksi kokeiltiin capture filteriä. Wiresharkiin asetettiin ennen kaappauksen tekemistä suodatin:

```text
port 443
```
![Capture filter](images/wireshark4.png)

Suodatin rajasi tallennettavan liikenteen paketteihin, joiden lähde- tai kohdeportti on 443. Kaappauksessa näkyy TCP- ja TLS-liikennettä.

Capture filter siis rajaa tallennettavat paketit jo kaappausvaiheessa, kun taas display filter suodattaa jo tallennettujen pakettien näkymää. 

# Osa 2

## DNS

Aluksi tutkittiin `learn.hamk.fi`-osoitteen DNS-liikennettö käyttämällä näyttösuodatinta:

```text
dns.qry.name contains "learn.hamk.fi"
```
Sen avulla onnistuttiin löytämään `learn.hamk.fi`-osoitteen DNS-vastaus, joka palautti IP-osoitteen `195.148.239.84`. Vastauksen TTL-arvo oli 1611 sekuntia. TTL kertoo kuinka kauan DNS-tietuetta voidaan säilyttää välimuistissa.

![DNS](images/wireshark7.png)

DNS-vastauksen Authoritative nameservers -osiosta löytyi `hamk.fi`-vyöhykkeen SOA-tietue, jossa ensisijaiseksi nimipalvelimeksi ilmoitettiin `ns1.hamk.fi`. Muita auktoritatiivisia nimipalvelimia ei saatu selville kyseisestä kaappauksesta.

![DNS2](images/wireshark8.png)

## TLS

Ensin etsittiin `learn.hamk.fi`-osoitteeseen liittyviä TLS-kättelyitä käyttämällä näyttösuodatinta:

```text
tls.handshake.extensions_server_name contains "learn.hamk.fi"
```
![Cipher Suites](images/wireshark5.png)

Suodattimella löytyi kolme `Client Hello`-pakettia. Ensimmäisen paketin tiedoista näkyi, että selain ehdotti palvelimelle 15 eri salausmenetelmää (Cipher Suites). Näistä esimerkiksi `TLS_AES_128_GCM_SHA256`, `TLS_CHACHA20_POLY1305_SHA256` ja `TLS_AES_256_GCM_SHA384` ovat `TLS 1.3` -yhteyksissä käytettäviä vaihtoehtoja.

Seuraavaksi etsittiin palvelimen `Server Hello` -viestiä näyttösuodattimella:

```text
tls.handshake.type == 2
``` 
![Server Hello](images/wireshark6.png)

Palvelimen vastauksesta selvisi, että se valitsi salausmenetelmäksi `TLS_AES_128_GCM_SHA256`. Lisäksi `supported_versions`-kentästä näkyi, että yhteydessä käytetään `TLS 1.3` -protokollaa.

# Osa 3

## Docker-kontin käynnistäminen

Aluksi luotiin `~/site`-hakemisto ja sinne `index.html`-tiedosto seuraavilla komennoilla:

```bash
mkdir -p ~/site
echo "<h1>Week05 HTTP Basic Auth</h1>" > ~/site/index.html
```
Seuraavaksi Docker kontti käynnistettiin:

```bash
docker run -d --name week05-auth -e AUTH_USER=tllabra -e AUTH_PASS=Testi12345 -v "$HOME/site:/var/www" -p 8081:80 tjarvenpaa/basic_auth
```
Kontti käynnistettiin porttiin `8081`, koska portti `8080` oli jo käytössä. Komennossa `AUTH_USER` ja `AUTH_PASS` määrittävät harjoituksessa käytettävät kirjautumistunnukset. `-v` liittää paikallisen `~/site`-hakemiston kontin `/var/www`-hakemistoon ja `-p 8081:80` ohjaa liikenteen paikallisesta portista 8081 kontin porttiin 80.

## Verkkoliikenteen kaappaus

Liikenne kaapattiin Windowsissa Wiresharkilla käyttäen `Adapter for loopback traffic capture` -verkkosovitinta. Tässä harjoituksessa ei nyt käytetty tcpdumpia, vaan kaappaus tehtiin suoraan Wiresharkilla.

Kaappauksen käynnistämisen jälkeen selaimessa avattiin osoite `http://localhost:8081` ja kirjauduttiin kontille määritetyillä harjoitustunnuksilla. Tämän jälkeen kaappaus pysäytettiin.

## Liikenteen suodatus ja tunnusten etsiminen

Ensimmäisenä liikennettä rajattiin näyttösuodattimella:

```text
tcp.port == 8081
```
Suodattimella voitiin tarkastella Docker-kontin porttiin 8081 liittyvää liikennettä.

Seuraavaksi käytettiin näyttösuodatinta:

```text
http.authorization
```
Tämä suodatin näytti HTTP-pyynnöt, joissa esiintyy `Authorization`-otsake.

Suodatuksella löytyi `GET`-pyyntö, jonka tarkemmista tiedoista löytyi `Authorization: Basic` -kenttä. Wiresharkin `Credentials`-kentässä näkyivät käyttäjätunnus ja salasana.

Kaappauksessa näkyivät myös HTTP-vastaukset `401 Unauthorized` ja `200 OK`. Ensimmäinen tarkoittaa, että palvelin vaatii tunnistautumista, ja jälkimmäinen kertoo pyynnön onnistumisesta.

![Kaappaus](images/wireshark9.png)

## Havainnot

HTTP Basic Authentication välittää tunnistautumistiedot Base64-koodattuina. Base64 ei kuitenkaan ole salausmenetelmä, joten tunnukset voidaan selvittää salaamattomasta HTTP-liikenteestä.

Harjoitus osoitti, miksi kirjautumistietojen välittämisessä tulee käyttää suojattua HTTPS-yhteyttä.
