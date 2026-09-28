## 1. Johdanto

SNMP on lyhenne sanoista Simple Network Managment Protocol. Se on tietoliikenneprotokolla, jota käytetään TCP/IP-verkkojen laitteiden ja palveluiden valvontaan ja hallintaan.
Sen avulla voidaan vaikka kysellä verkossa olevan laitteen tilaa, käyttöastetta ja verkkorajapintojen tietoja. Laite itse voi myös lähettää valvontapalvelimelle automaattisia hälytyksiä.
SNMP muodostuu kahdesta pääkomponentista, SNMP Agentista ja SNMP Managerista.
SNMP Agent toimii valvottavassa laitteessa ja se vastaa valvontapalvelimen kyselyihin.
SNMP Manager puolestaan kerää tietoja agentilta ja käyttää niitä verkon valvontaan.

## 2. Asennus

### SNMP-agentin asennus

SNMP-agentti asennettiin 'web1' -palvelimelle. Aloitin kirjautumalla Docker-konttiin komennolla:

```bash
docker exec -it clab-hamk-verkonhallinta-golden-web1 bash
```

Sen jälkeen päivitin pakettilistan:

```bash
apt update
```

Ja asensin SNMP:n ja SNMP-agentin snmpd komennolla:

```bash
apt install snmp snmpd -y
```

Asennuksen jälkeen tarkistin SNMP-agentin tilan. Kokeilin ensin komentoa 'systemctl status snmpd', mutta se ei toiminut, koska Docker-kontissa ei ollut systemd-init-järjestelmää käynnissä.
Joten tarkastelin palvelun tilaa toisella komennolla.

```bash
service snmpd status
```

Tulokseksi tuli 'snmpd is not running', mikä tarkoittaa että SNMP-agentti ei ollut käytössä. Käynnistin sen komennolla:

```bash
service snmpd start
```

Jonka jälkeen tarkastin tilan uudelleen aikaisemmalla komennolla. Tämän jälkeen statuksena näkyi 'snmpd is running', joten palvelu käynnistyi onnistuneesti.
Nyt SNMP-agentti on asennettu ja käynnissä web1-palvelimella.

### SNMP:n konfigurointi

Muokkasin ensin SNMP-agentin asetuksia tiedostossa '/etc/snmp/snmpd.conf'. Avasin tiedoston komennolla:

```bash
nano /etc/snmp/snmpd.conf
```

Konfiguraatiosta oli tarkoitus etsiä rocommunity-määritys ja yhteisön nimeksi vaihtaa 'public'.
Alkuperäisestä määrityksestä 'rocommunity public default -V systemonly' poistin 'default -V systemonly' -rajoituksen. '-V systemonly' rajoitti luettavat tiedot vain tiettyyn SNMP-näkymään. Nyt kun rajoitus on poistettu, voidaan hakemaan laajemmin agentin tarjoamia tietoja.

Muutosten tekemisen jälkeen tallensin tiedot ja käynnistin SNMP-palvelun uudelleen komennolla:

```bash
service snmpd restart
```
Lopuksi tarkastin että SNMP-agentti on käynnissä oikein komennolla:

```bash
ps aux | grep snmpd
```

Tuloksessa näkyi että SNMP-agentti oli käynnissä oikein. Alla on kuva komennon tuloksesta:

![SNMP-agentti käynnissä](images/SNMPrunning.png)

## 3. Kerätyt tiedot

Ensimmäinen SNMP-kysely tehtiin ansible-palvelimelta web1-palvelimelle komennolla:

```bash
snmpwalk -v2c -c public web1 system
```
Komennolla haettiin ja saatiin SNMP:n system-haarasta järjestelmää koskevia perustietoja.


- Järjestelmän nimi: web1
- Käyttöjärjestelmä: Linux web1 6.18.33.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun 18 21:54:43 UTC 2026 x86_64
- Uptime: 0:03:21.26

![SNMP-järjestelmätiedot](images/SNMPsystem_info.png)

Seuraavaksi järjestelmätiedot haettiin yksittäisillä SNMP-kyselyillä, eli snmpget-komennoilla. snmpget hakee yhden määritellyn OID:n arvon kerrallaan, toisin kuin snmpwalk, joka hakee kokonaisen OID-haaran tietoja.

### Järjestelmän nimi

![Järjestelmännimi](images/SNMPsysname.png)

Järjestelmän nimeksi saatiin web1.

### Järjestelmän kuvaus

![Järjestelmänkuvaus](images/SNMPsysdescr.png)

Järjestelmän kuvaus paljastaa, että kyseessä on Linux-järjestelmä.

### Käyttöaika

![Käyttöaika](images/SNMPsysuptime.png)

Järjestelmän käyttöajaksi saatiin 17 minuuttia 24 sekuntia.

## 4. Verkkorajapinnat

![Verkkorajapinnat](images/SNMPverkkorajapinnat.png)
 
Kyselyllä löytyi kolme verkkorajapintaa:

- lo
- eth0
- eth1

lo on laitteen sisäinen loopback-rajapinta. eth0 yhdistää laitteen verkkoon. eth1 on toinen Ethernet-rajapinta.

## 5. OID-analyysi

| OID | Tarkoitus |
|------|------|
| sysName.0 | Hallittavan järjestelmän/laitteen nimi |
| sysDescr.0 | Hallittavan järjestelmän/laitteen kuvaus |
| sysUpTime.0 | Aika siitä eteenpäin, kun laitteen SNMP-agentti on viimeksi käynnistetty/alustettu |
| ifDescr | Verkkorajapinnan kuvaus |
| ifOperStatus | Verkkorajapinnan nykyinen toimitila |

## 6. Usean laitteen valvonta

| Laite | Nimi | Käyttöjärjestelmä | Uptime |
|---------|---------|---------|---------|
| web1 | web1 | Linux web1 6.18.33.2-microsoft-standard-WSL2, x86_64 | 1 day, 3:54:10.77 |
| db1 | db1 | Linux db1 6.18.33.2-microsoft-standard-WSL2, x86_64 | 0:07:27.62 |
| branch-client | branch-client | Linux branch-client 6.18.33.2-microsoft-standard-WSL2, x86_64 | 0:00:51.67 |

## 7. Pohdinta

SNMP:n avulla voidaan kerätä tietoa usealta eri laitteelta keskitetysti ilman että jokaiselle laitteelle tarvitsee kirjautua erikseen. Se on varsin hyödyllinen työkalu verkonhallinnassa.
Sen avulla voidaan mm. tarkastaa laitteiden tila, havaita ongelmia ja seurata esimerkiksi verkkoliikennettä. Tässä tehtävässä haimme myös laitteen nimen, järjestelmän kuvauksen, käyttöajan ja verkkorajapintojen nimet ja tilat sen kautta.
Kerättävä tieto riippuu siitä, mitä kyseinen laite ja sen SNMP-agentti tarjoavat.

Yhteisöpohjainen SNMPv2 käyttää community stringiä(tässä tehtävässä 'public') tunnistautumiseen. Sen ongelma on heikko tietoturva. SNMPv2 ei tarjoa varsinaista käyttäjäkohtaista tunnistautumista, eikä liikenteen salausta.
Jos joku sattuu saamaan community stringin tietoonsa ja pääsee verkon SNMP-palveluun käsiksi, hän voi helposti saada käsiinsä laitteen tietoja. Sen lisäksi tehtävässä käytetty 'public' on hyvin yleinen oletusarvo, joten sitä ei olisi hyvä käyttää oikeissa tuotantoympäristöissä.

SNMPv3 sopii paremmin tuotantoympäristöihin tai sellaisiin verkkoihin, joissa käsitellään mahdollisia arkaluontoisia tai tärkeitä tietoja. SNMPv3 tukee käyttäjäkohtaista tunnistautumista ja viestien salausta, joten se on v2:sta turvallisempi.
Tulee mieleen että SNMPv3 voisi olla parempi esimerkiksi hyvinvointialueen verkossa, jossa tietoturvavaatimukset ovat muutenkin korkeat.