# 1. Johdanto

Ympäristön tarkoitus on toimia harjoitusverkkona, jonka avulla voimme tutustua verkon rakenteese>
Ympäristössä on reitittimiä, palvelimia, asiakaskoneita ja erilaisia valvonta- ja hallintatyökal>
harjoitella verkon rakenteen kartoittamista ja esimerkiksi tarkastella IP-osoitteita ja reitityk>
vaikka verkon valvonta ja automatisointi toimii. Samalla voimme harjoitella myös verkon dokument>
turvallisesti.

---

# 2. Verkkokaavio

![Verkkokaavio](images/topology.drawio.png)

---

# 3. Laiteluettelo

| LAITE | TARKOITUS |
|---------|---------|
| r1 | Tämä on reititin, jonka tehtävä on välittää liikennettä eri verkkojen välillä. |
| r2 | Tämä on reititin, jonka tehtävä on välittää liikennettä eri verkkojen välillä. |
| r3 | Tämä on reititin, jonka tehtävä on välittää liikennettä eri verkkojen välillä. |
| client1 | Kyseessä on testi- ja asiakastietokone. |
| attacker | Kali-Linux kone, jota käytetään tietoturvan testaamiseen. |
| web1 | Kyseessä on web-palvelin, joka tarjoaa verkkopalvelua. |
| db1 | Tietokantapalvelin. |
| branch-client | Sivutoimipisteen asiakastietokone. |
| ansible | Kone, jota käytetään verkon hallinnan ja konfiguroinnin automatisointiin. |
| prometheus | Ohjelma, joka kerää valvontametriikkaa. |
| grafana | Ohjelma, joka visualisoi valvontatietoa. |
| zabbix | Valvontajärjestelmä verkolle ja palveluille. |
| cadvisor | Kerää tietoa eri konttien suorituskyvystä ja käytöstä. |
| syslog | Kerää ja tallentaa verkkoympäristön lokiviestejä. |

---

# 4. IP-suunnitelma

| VERKKO | TARKOITUS | YHDYSKÄYTÄVÄ |
|---------|---------|---------|
| 10.10.10.0/24 | Käyttäjä- ja testikoneiden verkko | r1, 10.10.10.1 |
| 10.10.20.0/24 | Palvelimien verkko | r2, 10.10.20.1 |
| 10.10.30.0/24 | Sivutoimipisteen laitteiden verkko | r3, 10.10.30.1 |
| 10.10.99.0/24 | Verkon hallinta ja valvonta | r2, 10.10.99.1 |
| 10.255.12.0/30 | r1–r2 välinen yhteys | - |
| 10.255.23.0/30 | r2–r3 välinen yhteys | - |

## Verkkoihin kuuluvat laitteet
| VERKKO | LAITTEET |
|---------|---------|
| 10.10.10.0/24 | r1, client1 ja attacker |
| 10.10.20.0/24 | r2, web1 ja db1 |
| 10.10.30.0/24 | r3 ja branch-client |
| 10.10.99.0/24 | r2, ansible, cadvisor, syslog, prometheus, grafana, zabbix |
| 10.255.12.0/30 | r1 ja r2 reitittimet |
| 10.255.23.0/30 | r2 ja r3 reitittimet |


## Tärkeitä IP-osoitteita
| LAITE | IP-OSOITE |
|---------|---------|
| r1 | 10.10.10.1 |
| r2 | 10.10.20.1 |
| r2 (hallintaverkko) | 10.10.99.1 |
| r3 | 10.10.30.1 |
| client1 | 10.10.10.101 |
| attacker | 10.10.10.200 |
| web1 | 10.10.20.101 |
| db1 | 10.10.20.102 |
| ansible | 10.10.99.10 |
| prometheus | 10.10.99.20 |
| grafana | 10.10.99.30 |
| zabbix | 10.10.99.40 |
| branch-client | 10.10.30.101 |
| r1 - r2 | 10.255.12.1 / 10.255.12.2 |
| r2 - r3 | 10.255.23.1 / 10.255.23.2 |

---

# 5. Reitityksen analyysi

## Ping-testit
Testataan yhteys web-palvelimelle:

```text
ping -c 4 10.10.20.101

PING 10.10.20.101 (10.10.20.101) 56(84) bytes of data.
64 bytes from 10.10.20.101: icmp_seq=1 ttl=62 time=0.207 ms
64 bytes from 10.10.20.101: icmp_seq=2 ttl=62 time=0.051 ms
64 bytes from 10.10.20.101: icmp_seq=3 ttl=62 time=0.059 ms
64 bytes from 10.10.20.101: icmp_seq=4 ttl=62 time=0.059 ms

--- 10.10.20.101 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3208ms
rtt min/avg/max/mdev = 0.051/0.094/0.207/0.065 ms
```

Testataan yhteys sivutoimipisteen clientille:

```text
ping -c 4 10.10.30.101

PING 10.10.30.101 (10.10.30.101) 56(84) bytes of data.
64 bytes from 10.10.30.101: icmp_seq=1 ttl=61 time=0.253 ms
64 bytes from 10.10.30.101: icmp_seq=2 ttl=61 time=0.065 ms
64 bytes from 10.10.30.101: icmp_seq=3 ttl=61 time=0.071 ms
64 bytes from 10.10.30.101: icmp_seq=4 ttl=61 time=0.058 ms

--- 10.10.30.101 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3223ms
rtt min/avg/max/mdev = 0.058/0.111/0.253/0.081 ms
```

Molemmat testit onnistuivat ilman pakettihävikkiä, joten client1:llä on toimiva yhteys sekä palvelinverkkoon että sivutoimipisteen verkkoon.

## Traceroute
```text
traceroute to 10.10.30.101 (10.10.30.101), 30 hops max, 60 byte packets
 1  10.10.10.1 (10.10.10.1)  0.433 ms  0.334 ms  0.317 ms
 2  10.255.12.2 (10.255.12.2)  0.304 ms  0.280 ms  0.265 ms
 3  10.255.23.2 (10.255.23.2)  0.250 ms  0.224 ms  0.204 ms
 4  10.10.30.101 (10.10.30.101)  0.187 ms  0.161 ms  0.140 ms
```

Traceroute osoittaa että liikenne kulkee nyt client1:ltä branch-clientille r1:n, r2:n ja r3:n kautta.

## Reittitauluanalyysi
Client1:n reititystaulu oli

```text
default via 10.10.10.1 dev eth1
10.10.10.0/24 dev eth1 proto kernel scope link src 10.10.10.101
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.9
```

Client1 on yhteydessä verkkoon 10.10.10.0/24 eth1-liitännän kautta. Sen IP-osoite on 10.10.10.101
ja oletusyhdyskäytävä on 10.10.10.1. Jos kohteelle ei löydy tarkempaa reittiä, liikenne lähetetään oletusyhdyskäytävälle.
Eth0-liitäntä kuuluu Containerlabin hallintaverkkoon 172.20.20.0/24.

---

# 6. Yhteenveto

Dokumentaatiossa eniten aikaa meni tehtäväpohjaan kirjoittamiseen PowerShellissä,
koska se ei ollut kauhean tuttua. Lisäksi aikaa vei tulosten tutkiminen ja sen selvittäminen,
mitä eri kohdissa piti etsiä ja miten komennoista saatuja tuloksia tulkitaan. Tuli myös
etsittyä tietoa siitä, mitä komentoja käytetään millaistenkin tulosten saamiseksi ja
mitä kaikkea tarvitsen verkon tulkinnassa.

Dokumentaatio auttaa IT-asiantuntijaa hahmottamaan verkon rakennetta paremmin ja nopeammin.
Se myös selkeyttää sitä. Tällaisen avulla on helppo selvittää esimerkiksi laitteet, verkot
ja IP-osoitteet ilman, että kaikkea tarvitsee selvittää ja hakea uudelleen. Hyvä ja selkeä
dokumentaatio auttaa myös vianetsintää, ylläpitoa ja muutoksien tekemistä verkkoon, jos
sellainen on joskus tarpeen.
