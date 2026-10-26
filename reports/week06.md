# Johdanto

Zabbix on avoimen lähdekoodin verkonvalvontajärjestelmä, jonka avulla voidaan seurata keskitetysti palvelimien, verkkolaitteiden ja muiden IT-ympäristön laitteiden toimintaa.

Zabbix kerää tietoja esim. suorittimen kuormituksesta, muistinkäytöstä, levytilasta ja verkkoliikenteestä. Mittaustietojen avulla on mahdollista tarkkailla järjestelmien toimintaa, tunnistaa mahdollisia ongelmia sekä muodostaa hälytyksiä poikkeavista tilanteista.

## Zabbixin käyttöliittymä

- **Hosts:** Näyttää valvontaan lisätyt laitteet ja palvelimet. Täällä voidaan määrittää esim. laitteen IP-osoite, valvontamenetelmä ja käytettävät templatet.
- **Templates:** Valmiita valvontamäärityksiä, jotka sisältävät esim. mittareita ja triggereitä. Niiden avulla uusien laitteiden valvontaa voidaan ottaa käyttöön ilman, että kaikkia mittareita tarvitsee määrittää erikseen.
- **Monitoring:** Näyttää valvottavien laitteiden ajantasaisia mittaustietoja, graafeja ja havaittuja ongelmia.
- **Dashboards:** Kojelautoja, joihin voidaan koota useita valvontatietoja samaan näkymään. Niiden avulla ympäristön tilaa voidaan seurata nopeasti.
- **Alerts:** Hälytykset ilmoittavat tilanteista, joissa määritetyt ehdot täyttyvät, esim. CPU-kuormituksen noustessa liian korkeaksi. Havaitut ongelmat näkyvät mm. Problems -näkymässä.
- **Reports:** Raportointitoimintojen avulla voidaan tarkastella esim. järjestelmän saatavuuteen, hälytyksiin ja toimintaan liittyviä tietoja.

# Hostien lisääminen

## web1

Ensin Zabbixiin lisättiin web1-palvelin, jonka IP-osoite on `172.20.20.9`. Host liitettiin `Linux servers` -ryhmään.

Valvontaan käytettiin SNMP-protokollaa, koska SNMP-agentti oli asennettu palvelimelle jo aikaisemmassa harjoituksessa. Hostille liitettiin neljä SNMPv2-templatea, joiden avulla voidaan seurata suorittimen kuormitusta, muistinkäyttöä, levytilaa ja verkkoliikennettä.

![web1](images/zabbix1.png)

## db1

Seuraavaksi Zabbixiin lisättiin db1-palvelin, jonka IP-osoite on `172.20.20.4`. Host liitettiin `Linux servers` -ryhmään kuten edellinenkin.

Valvontaan käytettiin SNMP-protokollaa ja samoja neljää SNMPv2-templatea kuin web1-palvelimella. Niiden avulla voidaan seurata CPU kuormitusta, muistinkäyttöä, levytilaa ja verkkoliikennettä.

![db1](images/zabbix2.png)

## branch-client

Kolmantena Zabbixiin lisättiin branch-client, jonka IP-osoite on `172.20.20.8`. Host liitettiin `Linux servers` -ryhmään.

Myös tämän laitteen valvontaan valittiin SNMP-protokolla ja neljä SNMPv2-templatea, joita käytettiin kahteen edelliseenkin, joiden avulla voi kerätä tietoja laitteen resursseista ja verkkoliikenteestä

![brach-client](images/zabbix3.png)

# Dashboard

![Golden Topology Status](images/zabbix4.png)

Zabbixiin luotiin Golden Topology Status -dashboard, johon lisättiin CPU-kuormituksen, muistinkäytön, levytilan ja verkkoliikenteen graafit sekä hostien saatavuustiedot. Dashboardin avulla on mahdollista tarkastella ympäristön toimintaa yhdestä näkymästä.

#  Mittarit

| Mittari | Arvo | Merkitys |
|----------|----------|----------|
| CPU utilization | 2,0666 % | Ilmoittaa prosessorin käyttöasteen. Tämän avulla voidaan havaita poikkeuksellisen korkea prosessorikuormitus. |
| Load average (1m avg) | 0,38 | Kuvaa järjestelmän keskimääräistä kuormitusta viimeisen minuutin aikana. Auttaa havaitsemaan kuormituksen kasvua. |
| Free memory | 9,94 GB | Kertoo vapaan keskusmuistin määrän. Tämän seuraaminen auttaa tunnistamaan mahdollisia muistiongelmia. |
| Total memory | 15,2 GB | Kertoo keskusmuistin kokonaismäärän. Sen avulla voidaan suhteuttaa vapaan muistin määrä järjestelmän kapasiteettiin. |
| Free swap space | 4 GB | Kertoo vapaan swap-tilan määrän. Sen seuraaminen auttaa havaitsemaan muistipainetta ja swap-tilan loppumista. |

# Triggerit

Zabbixiin luotiin kaksi triggeriä `web1`-palvelimelle. Triggerien avulla voidaan havaita poikkeavia tilanteita ja muodostaa hälytyksiä määritettyjen raja-arvojen ylittyessä.

- Nimi: High CPU utilization (over 80%)
- Ehto: CPU utilization > 80 %
- Vakavuusluokka: High

![CPU-kuormitus](images/zabbix5.png)

Triggeri aktivoituu, jos prosessorin käyttöaste ylittää 80 %. Sen tarkoituksena on havaita tilanteet, joissa palvelimen CPU-kuormitus kasvaa liian suureksi.

- Nimi: Low free disk space (below 20%)
- Ehto: Space utilization > 80 %
- Vakavuusluokka: Warning

![Levytila](images/zabbix6.png)

Triggeri aktivoituu, jos käytetyn levytilan osuus ylittää 80 %, jolloin vapaata levytilaa on alle 20 %. Sen avulla voidaan havaita levytilan loppumisen riski.

# Hälytys- ja häiriötestit

## CPU-kuormituksen simulointi

![CPU-kuormitus](images/zabbix7.png)

Ensimmäisessä testissä `web1`-palvelimelle aiheutettiin prosessorikuormitusta yes-komennolla. Kuormitusta tuotettiin 16 rinnakkaisella prosessilla kahden minuutin ajan. Testin tarkoituksena oli selvittää, aktivoituuko aiemmin luotu CPU-triggeri, kun prosessorin käyttöaste ylittää 80 %.

Zabbixin Problems -näkymään ilmestyi High CPU utilization (over 80%) -hälytys. Hälytyksen vakavuusluokka oli High ja sen tilaksi muuttui PROBLEM.

## Häiriötilanne

Toisessa testissä simuloitiin palveluhäiriötä pysäyttämällä web1-palvelimen SNMP-agentti komennolla:

```bash
docker exec clab-hamk-verkonhallinta-golden-web1 pkill snmpd
```
Testin tarkoituksena oli selvittää, miten Zabbix reagoi valvottavan palvelun toiminnan keskeytymiseen.

![Häiriö](images/zabbix8.png)

SNMP-agentin pysäyttämisen jälkeen `web1`-palvelimen SNMP-saatavuus muuttui Zabbixissa punaiseksi. Se osoitti, että Zabbix havaitsi yhteyden katkeamisen. Häiriö näkyi Zabbixin käyttöliittymässä testin aikana. Tarkkaa reagointiaikaa ei kuitenkaan mitattu. 

# Vertailu

| Ominaisuus | SNMP | Prometheus | Zabbix |
|------------|------|------------|--------|
| Tiedonkeruu | Kysyy tietoja verkkolaitteiden ja palvelimien SNMP-agenteilta. | Kerää mittaustietoja esim. Node Exporterin kautta. | Kerää tietoja mm. Zabbix-agenttien ja SNMP avulla. |
| Dashboardit | Ei omaa dashboardia, vaan tarvitsee erillisen valvontaohjelmiston. | Mittareita voidaan tarkastella Prometheuksessa, mutta Grafana tarjoaa monipuolisemmat dashboardit. | Sisäänrakennetut dashboardit, joita voidaan muokata widgeteillä. |
| Hälytykset | Tukee Trap-ilmoituksia, mutta hälytysten hallintaan tarvitaan erillinen järjestelmä. | Tukee hälytyssääntöjä ja käyttää usein Alertmanageria ilmoitusten hallintaan. | Sisäänrakennetut triggerit ja hälytystoiminnot. |
| Käyttöönotto | Vaatii SNMP-agentin asetukset ja sopivan hallintajärjestelmän. | Vaatii Prometheuksen ja tarvittavien exporterien määritykset. | Vaatii Zabbix-palvelimen sekä valvottavien hostien ja templatejen määrittämisen. |
| Skaalautuvuus | Soveltuu useiden verkkolaitteiden valvontaan hallintajärjestelmästä riippuen. | Soveltuu laajojen ympäristöjen valvontaan, erityisesti hajautetuissa järjestelmissä. | Soveltuu pieniin ja suuriin ympäristöihin. Tukee myös hajautettua valvontaa. |
| Yrityskäyttö | Käytetään yleisesti verkkolaitteiden, kuten reitittimien ja kytkimien, valvonnassa. | Soveltuu hyvin erilaisten palveluiden, sovellusten ja pilviympäristöjen monitorointiin. | Soveltuu vuorostaan hyvin yritysten palvelimien, verkkolaitteiden ja IT-infrastruktuurin keskitettyyn valvontaan. |

SNMP eroaa Prometheuksesta ja Zabbixista siinä, että se on tiedonkeruuseen ja laitteiden hallintaan tarkoitettu protokolla eikä kokonainen valvontajärjestelmä.

Prometheus sopii erityisesti mittaustietojen keräämiseen ja analysointiin. Sen avulla voidaan seurata resurssien käyttöä ja tarkastella muutoksia ajan kuluessa. Tällä kurssilla Prometheuksen mittaustietoja visualisoitiin Grafanan avulla.

Zabbix puolestaan tarjoaa kattavan valvontaratkaisun, jossa laitteiden seuranta, dashboardit ja hälytykset voidaan toteuttaa saman järjestelmän sisällä. Tässä harjoituksessa sen avulla valvottiin kolmea laitetta ja testattiin hälytysten toimintaa.

# Yhteenveto

## Pohdinta

**Mitä hyötyä keskitetystä valvonnasta on?**

Keskitetyn valvonnan avulla on mahdollista seurata useiden palvelimien ja verkkolaitteiden toimintaa samasta paikasta. Se taas helpottaa ylläpitoa, sillä jokaisen laitteen tilaa ei tarvitse tarkistaa joka kerta erikseen. Valvonnan avulla voidaan myös havaita ongelmia ajoissa ja reagoida niihin jo ennen kuin ne aiheuttavat suurempia häiriöitä.

**Mitkä mittarit ovat mielestäsi tärkeimpiä?**

Mielestäni tärkeimpiä mittareita ovat CPU-kuormitus, muistinkäyttö, levytilan käyttö sekä verkkoliikenne. Näiden avulla saadaan hyvä kokonaiskuva palvelimen toiminnasta ja käytettävissä olevista resursseista. Myös palveluiden saatavuuden seuraaminen on tärkeää, koska palvelin voi olla käynnissä, vaikka jokin sen palveluista ei toimisi.

**Millaisista tilanteista ylläpitäjän pitäisi saada hälytys?**

Ylläpitäjän olisi hyvä saada hälytys esim. silloin, kun palvelimen CPU-kuormitus nousee pitkäksi aikaa liian korkeaksi, levytila on loppumassa tai palvelin menettää verkkoyhteytensä. Myös tärkeiden palveluiden pysähtymisestä pitäisi saada ilmoitus. Hälytyksille kannattaa tosin määrittää sopivat raja-arvot, jotta turhia ilmoituksia ei synny jatkuvasti.

**Missä tilanteissa käyttäisit Prometheusta?**

Käyttäisin Prometheusta erityisesti silloin, kun halutaan kerätä ja analysoida paljon mittaustietoja palvelimista tai sovelluksista. Se soveltuu hyvin esim. järjestelmien suorituskyvyn ja resurssien käytön seuraamiseen. Prometheuksen ja Grafanan yhdistelmällä voidaan myös rakentaa monipuolisia dashboardeja, kuten teimme aikaisemmassa harjoituksessa.

**Missä tilanteissa käyttäisit Zabbixia?**

Käyttäisin Zabbixia esim. yrityksen verkkoympäristön keskitettyyn valvontaan. Sen avulla voidaan seurata palvelimien ja verkkolaitteiden toimintaa sekä määrittää hälytyksiä erilaisista ongelmatilanteista. Zabbixin etuna on se, että mittarit, dashboardit ja hälytykset löytyvät samasta järjestelmästä.

**Mitä valvontatoimintoja lisäisit tähän ympäristöön?**

Lisäisin ympäristöön esim. verkkolaitteiden ja tärkeiden palveluiden saatavuuden valvontaa. Myös verkkoyhteyksien toimivuutta ja mahdollisia virheitä olisi hyödyllistä seurata tarkemmin. Lisäksi hälytyksiä voisi lähettää automaattisesti ylläpitäjän sähköpostiin, jolloin ongelmista saisi tiedon ilman jatkuvaa Zabbixin käyttöliittymän tarkistamista.

## Kurssin tärkeimmät opit

Kurssin aikana tutustuttiin useisiin verkonhallinnassa käytettäviin työkaluihin ja menetelmiin. SNMP avulla harjoiteltiin laitteiden tietojen keräämistä, Prometheuksella ja Grafanalla mittareiden visualisointia sekä Ansiblella ylläpitotehtävien automatisointia. Wiresharkin avulla puolestaan tutkittiin verkkoliikennettä ja eri protokollien toimintaa.

Viimeisessä harjoituksessa näitä aikaisemmin opittuja asioita hyödynnettiin Zabbixin käyttöönotossa. Harjoituksessa lisättiin laitteita valvontaan, rakennettiin dashboard ja testattiin hälytysten toimintaa.

Kurssi auttoi hahmottamaan paremmin, miten verkkoympäristöjen toimintaa voidaan seurata, hallita ja ylläpitää erilaisten työkalujen avulla. Ja miten se kokonaisuudessaan toimii ja miten se ylipäänsä muodostuu. Ennen vastaavasta ei minulla juuri ollut minkäänlaista käsitystä.