# 1. Johdanto

Prometheus on avoimen lähdekoodin monitorointijärjestelmä, joka kerää ja tallentaa dataa palvelimista, sovelluksista ja muista infrastruktuurista. Se kerää tietoja, kuten esimerkiksi miten CPU:ta ja muistia on käytetään, jolloin ympäristöjä on helpompi valvoa.
Prometheus itse ei suoraan pysty keräämään käyttöjärjestelmän sisäisiä resursseja vaan se hakee valmista dataa HTTP-yhteydellä. Jotta päästään syvemmälle, voidaan ottaa käyttöön esimerkiksi Node Exporter, joka tarjoaa tietoja muun muassa CPU:n käytöstä, muistista, levytilasta ja verkkoliikenteestä. Node Exporter on Prometheuksen kehittäjäyhteisön ylläpitämä apuohjelma joka lukee käyttöjärjestelmän tietoja ja kääntää ne Prometheuksen ymmärtämään muotoon.

Jotta Prometheuksen tietoja voidaan tarkastella visuaalisesti, käytetään Grafanaa. Grafana on työkalu, joka esittää datan graafisesti dashbordeillaan. Näin erilaisia muutoksia, ongelmia ja järjestelmän kuormituksia on helpompi havaita.

# 2. Node Exporterin käyttöönotto

Ensin kirjauduttiin web1-koneelle. Sen jälkeen päivitettiin pakettilista ja asennettiin tarvittavat työkalut komennoilla:

```bash
apt update
apt install wget tar -y
```
Sen jälkeen selvitettiin Node Exporterin uusin versio, v1.12.1, ja ladattiin se:

```bash
wget -qO- https://api.github.com/repos/prometheus/node_exporter/releases/latest | grep tag_name
wget https://github.com/prometheus/node_exporter/releases/download/v1.12.1/node_exporter-1.12.1.linux-amd64.tar.gz
```
Paketti purettiin sitten komennolla:

```bash
tar xvf node_exporter-*.linux-amd64.tar.gz
```
Tämän jälkeen siirryttiin purettuun hakemistoon ja käynnistettiin Node Exporter:

```bash
cd node_exporter-1.12.1.linux-amd64
./node_exporter
```
Avattiin toinen terminaali, nykyinen jätettiin taustalle, tarkoituksena tarkastaa vastaako Node Exporter. Komento:

```bash
curl http://localhost:9100/metrics
```
palautti suuren määrän Node Exporterin keräämiä mittareita. Nämä mittarit osoittavat että Node Exporter on käynnissä ja vastasi onnistuneesti portissa 9100.
Tulosteessa näkyy laitteisto- ja järjestelmätason mittareita. Näitä ovat esimerkiksi suorittimeen, muistiin, levytilaan, verkkoon ja järjestelmän kuormaan liittyvät mittarit. Näitä oli enemmän kuin mitä kuvakaappaukseen mahtuu.
Kuvakaappauksessa näkyy muun muassa uusien prosessien luontikertojen määrä käynnistyksen jälkeen (node_forks_total), järjestelmän kuormitukseen (node_load...) ja muistiin (node_memory...) liittyviä mittareita.

![Node Exporterin testit](images/NodeExporter_toiminta.png)

# 3. Prometheus

Kokeiltiin myös avata Prometheus selaimessa ja tarkastaa "targets" kohdasta web1 tila. Se on UP, joten Prometheus pystyy lukemaan Node Exporterin keräämiä metriikoita palvelimelta.

![Prometheus targets](images/Prometheus_palvelin.png)

Seuraavaksi kirjauduttiin Grafanaan ja laitettiin tiedonlähteeksi Prometheus. Yhteyttä kokeiltiin palvelimen osoitteella:

```text
http://prometheus:9090
```
Yhteys oli onnistunut ja Grafana toimi oikein. 

![Prometheus grafana](images/Prometheus_yhteys.png)

# 4. Dashboard

Grafanaan luotiin dashboard nimeltä "Golden Topology Monitoring".

Grafanan dashboard on käyttöliittymä, joka kokoaa valitut mittarit, lokit tms. visuaalisiksi kaavoiksi ja paneeleiksi joiden avulla järjestelmän tilaa ja muutoksia on helppo seurata. Luotuun dashboardiin lisättiin CPU:n, muistin ja levytilan käyttöä, sekä saapuvaa ja lähtevää liikennettä kuvaavat paneelit.
Valituissa paneeleissa mittarit on esitetty aikasarjakaavioina. Paneeleista voi valita myös erilaisia näkymiä mm. erilaisia mittareita, lämpökarttoja ja taulukoita.

![Golden Topology Monitoring](images/Dashboard.png)

# 5. Kuormitustesti

## Levykuormitus

Web1-palvelimelle ajettiin ensin levykuormitus komennolla:

```bash
dd if=/dev/zero of=testfile.img bs=1M count=500
```
joka loi noin 500 Mt kokoisen tiedoston. Grafanan dashboardissa "Disk usage %" paneelissa levytilan käyttö nousi noin 6.15%:sta noin 6.20%:iin. Muutos on selvästi nähtävissä mittarista.

![Levykuormitus-testi](images/diskusage.png)

## CPU-kuormitus

Ensin CPU-kuormitusta tuotettiin komennolla:

```bash
yes > /dev/null
```
Se tuotti seuraavan tuloksen:

![CPU-kuormitustesti1](images/cpukuormitusyes.png)

Komento kuormittaa yhtä CPU-säiettä lähes täydellä teholla. Muutos jäi melko pieneksi, koska yhden säikeen kuormitus vaikuttaa vain osaan järjestelmän kokonaisesta CPU-kapasiteetista. Näin ollen muutos ei ole yhtä suuri kuin useita ytimiä yhtä aikaa kuormittaessa.

CPU:n prosenttiarvot näyttävät tässä jostain syystä negatiivisia arvoja, vaikka CPU:n käyttö itsessään ei voi olla negatiivista. Paneeli reagoi kuitenkin ihan selvästi kuormituksen muutoksiin, joten siinä mielessä se toimii. Jos dashboardia käytettäisiin oikeassa tuotantoympäristössä, pitäisi tarkastaa miksi arvot näyttävät negatiivista.

Sen jälkeen kokeiltiin kuormitusta komennolla:

```bash
stress-ng --cpu 4 --timeout 60s
```
![CPU-kuormitustesti2](images/cpukuormitusstress-ng.png)

Komento kuormittaa neljää CPU-ydintä 60 sekunnin ajan. Nyt käyrässä näkyy selkeä ja nopeampi nousu kuin aikaisemmin, se osoittaa että useamman CPU-säikeen samanaikainen kuormittaminen vaikutti järjestelmän kokonaiskuormitukseen huomattavasti enemmän.

Testin aikana myös verkkoliikenteessä näkyi selvä muutos. Saapuva liikenne kasvoi huomattavasti ja lähtevä liikennekin nousi hieman. Käytetyt komennot eivät kuitenkaan varsinaisesti aiheuta verkkokuormaa, joten ne eivät ihan suoraan selitä liikenteen kasvua.
Liikenteen kasvu ajoittui samaan aikaan CPU-kuormituksen kanssa. Mahdollisia syitä tähän voisi olla ympäristön muu samanaikainen liikenne, monitorointi ja konttien välinen kommunikointi.

Alla olevista kuvista näkee verkkoliikenteen muutoksen, joka ajoittuu samaan aikaan CPU:n kuormituksen kanssa.

![NetworkTransmit](images/kuormitusnetworkT.png) ![NetworkReceive](images/kuormitusnetworkR.png)

# 6. SNMP vs Prometheus

| Ominaisuus | SNMP | Prometheus |
|------------|------|------------|
| Tiedonkeruu | SNMP-manageri hakee tietoja laitteen SNMP-agenteilta. Laitteet voivat lähettää myös trap-hälytyksiä. | Prometheus hakee metriikat itse määritellyistä kohteista HTTP-yhteydellä. |
| Käyttöönotto | Vaatii SNMP-agentin ja community stringin tai SNMPv3-tunnistautumisen määrittämisen. | Vaatii Prometheuksen sekä tarvittaessa jonkin exporter-ohjelman, kuten Node Exporterin. |
| Mittarien määrä | Riippuu siitä, mitä MIB- ja OID-tietoja laite tukee. Mittarien määrä voi olla hyvinkin laaja etenkin verkkolaitteissa. | Mittareita on tyypillisesti paljonkin, erityisesti palvelimista, sovelluksista ja konttiympäristöistä. |
| Visualisointi | SNMP ei tarjoa sisäänrakennettua visualisointia, siihen tarvitaan erillinen hallinta- tai monitorointityökalu. | Prometheuksessa voi tehdä peruskyselyitä ja graafejakin, mutta useimmiten varsinaiseen visualisointiin käytetään Grafanaa. |
| Hälytysmahdollisuudet | Hälytyksiä voidaan toteuttaa esimerkiksi SNMP trap-viesteillä. | Hälytyksiä voidaan määrittää Prometheuksen sääntöjen avulla ja välittää esimerkiksi Alertmanagerilla. |
| Soveltuvuus pilviympäristöihin | Toimii kyllä, mutta sopii paremmin perinteisten verkkolaitteiden ja infrastruktuurin valvontaan. | Soveltuu erittäin hyvin pilvi-, kontti-, ja dynaamisiin ympäristöihin. |

# 7. Yhteenveto

Tässä tehtävässä opin käytännössä miten Node Exporter, Prometheus ja Grafana toimivat yhdessä verkkoympäristön monitorointiketjuna. Opin sen lisäksi tekemään PromQL-kyselyitä, rakentamaan Grafana-dashboardin ja seuraamaan kuormituksen vaikutuksia eri mittareihin. Opin myös tulkitsemaan verkkoympäristön mittareita ja pohtimaan mitä ne kertovat siitä. Oli erityisen hyödyllistä kokeilla ja nähdä miten CPU:n ja levytilan kuormitus näkyvät mittareissa ja miten niistä saatua monitorointidataa voidaan käyttää järjestelmän toiminnan arviointiin.

Tässä tuli hyvin pohdittua miten hyvin Prometheus sopii jatkuvaan ja tarkkaan palvelin- ja sovellusmonitorointiin. Se kerää metriikoita säännöllisesti ja tallentaa ne, joten muutoksia voi aina tarkastella myös jälkikäteen. SNMP on vuorostaan hyödyllisempi verkkolaitteiden, kuten kytkimien ja reitittimien valvonnassa. Prometheus on vahvimmillaan palvelin-, sovellus-, kontti- ja pilviympäristöissä ja sen dataa on helppo saada visuaaliseksi esimerkiksi Grafanalla, joka taas tekee datan tulkinnasta helpompaa. Sopivan monitorointijärjestelmän valinta riippuu siis siitä, millaista ympäristöä halutaan valvoa. Käytännössä samassa ympäristössä olisi mahdollista käyttää molempia.

Tärkeimpiä mittareita ylläpitäjälle ovat varmasti CPU:n käyttö, muistinkäyttö, levytila ja verkkoliikenne. Lisäksi erityisen hyödyllisiä ovat esimerkiksi palveluiden tila, virheiden määrä, vasteajat ja järjestelmän kuormitus. Niiden avulla on mahdollista huomata ongelmat jo ennen kuin ne alkavat vaikuttaa käyttäjiin. Tässä kyseisessä tehtävässä tehty dashboard esimerkiksi näyttäisi ylläpitäjälle web1-palvelimen CPU:n käytön, muistinkäytön, levytilan käytön, sekä saapuvan ja lähtevän verkkoliikenteen. Niistä voi ylläpitäjä muun muassa tarkastella onko palvelimella jostain syystä liian suuri kuormitus tai onko levytila täyttymässä. Itse lisäisin dashboardiin vielä vaikka uptime-tiedon, levyjen luku- ja kirjoitusnopeudet, prosessien määrän sekä palveluiden saatavuuden. Niiden lisäksi hyviä lisätä olisi varmasti verkon virheet ja pakettihävikki, mahdollisten ongelmien varalta. Noilla saisi jo laajemman kuvan palvelimen kunnosta.

Monitorointitiedosta on erityisesti hyötyä esimerkiksi vianetsinnässä, koska sen avulla voitaisiin nähdä mitä tapahtui järjestelmässä juuri ennen ongelmaa ja sen aikana. Jos esimerkiksi palvelu hidastuu, voidaan tarkastella muuttuiko CPU:n käyttö, loppuiko kenties muisti vai kasvoiko verkkoliikenne yllättäen liian suureksi. Jos tällaisia historiatietoja kerätään, voisi niitä verrata ongelmatilanteessa normaaliin tilaan ja näin rajata mahdollisia vian syitä vielä edelleen. 