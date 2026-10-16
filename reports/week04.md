# Johdanto

Infrastructure as Code (IaC) tarkoittaa infrastruktuurin hallintaa, jossa IT-infrastruktuuri, kuten palvelimet, verkkoasetukset ja tietokannat, määritellään ja hallitaan tekstitiedostojen avulla manuaalisen konfiguraation sijaan. Eli käytännössä palvelimen asetuksia ja verkkolaitteiden konfiguraatioita voidaan hallita automaattisesti tiedostoihin kirjoitettujen määritysten avulla sen sijaan, että käytettäisiin esimerkiksi laitteiden manuaalista konfigurointia.

Perinteisesti ylläpitäjä kirjautuisi jokaiselle palvelimelle erikseen ja asentaisi käsin tarvittavat ohjelmistot. Infrastructure as Coden avulla saman toimenpiteen voi helposti määritellä koodiin ja suorittaa usealle laitteelle automaattisesti. Se helpottaa ja nopeuttaa ihmisen tekemää työtä. Tällainen infrastruktuurin automaatio nopeuttaa konfigurointia ja tarjoaa läpinäkyvyyttä, mikä voi auttaa yrityksen muita tiimejä työskentelemään tehokkaammin. Automaatio myös vähentää inhimillisten virheiden riskiä, kuten virheellisten manuaalisten konfiguraatioiden syntymistä. Se taas lisää luotettavuutta ja voi vähentää ympäristön käyttökatkoja.

Tässä harjoituksessa käsiteltävä Ansible on yksi Infrastructure as Code -periaatteita hyödyntävistä työkaluista. Playbook ja inventory ovat kaksi keskeisintä Ansiblen osaa. Inventoryn avulla määritellään hallittavat laitteet ja niiden ryhmät ja playbookien avulla määritellään laitteille suoritettavat tehtävät. Ansiblea hyödynnetään tässä harjoituksessa muun muassa SNMP:n ja Node Exporterin asennusten automatisointiin. Ne ovat hyviä käytännön esimerkkejä siitä, miten IaC:ta voi hyödyntää.

# Inventory

## Mitä laitteita inventory sisältää?

| Ryhmä | Laitteet | Tarkoitus |
|------------|------------|------------|
| routers | r1, r2, r3 | Reitittimet |
| clients | client1, attacker, branch-client | Asiakaskoneet |
| servers | web1, db1 | Palvelimet |
| monitoring | prometheus, grafana, zabbix, cadvisor | Valvontapalvelut |
| management | ansible | Hallintakontti |

Inventorysta löytyy myös muita ryhmiä, joiden avulla laitteita on mahdollista käsitellä eri tarkoituksia varten.

Esimerkiksi:

- ubuntu_hosts, joka sisältää neljä Ubuntu-konetta, client1, web1, db1, branch-client.
- user_network, joka sisältää käyttäjäverkon laitteet client1 ja attacker.
- server_network, joka sisältää web1:n ja db1:n.
- branch_office, joka sisältää branch-clientin.
- linux_hosts, joka yhdistää useita Linux-konttien ryhmiä.
- node_exporter, joka kokoaa laitteita Node Exporterin käyttöönottoa varten, se sisältää routers-, clients- ja servers-ryhmät. 

## Miten ryhmät on muodostettu?

Inventorysta löytyy kolme erilaista tapaa määritellä ja ryhmitellä laitteita.

**Tavallinen ryhmä:**

```ini
[routers]
r1 ansible_host=clab-hamk-verkonhallinta-golden-r1
r2 ansible_host=clab-hamk-verkonhallinta-golden-r2
r3 ansible_host=clab-hamk-verkonhallinta-golden-r3
```
Tässä `routers`-ryhmään lisätään kolme laitetta ja `ansible_host` kertoo osoitteen, johon Ansible ottaa yhteyden.

**Ryhmän yhteiset muuttujat:**

```ini
[routers:vars]
ansible_network_os=frr
ansible_connection=network_cli
ansible_user=admin
ansible_become=yes
ansible_become_method=enable
```
Yhteisillä muuttujilla voidaan määrittää yhteiset yhteysasetukset kaikille ryhmän laitteille ilman, että samoja asetuksia kirjoitetaan jokaisen laitteen kohdalle erikseen.

**Ryhmien yhdistäminen toisiinsa:**

```ini
[linux_hosts:children]
clients
servers
monitoring
management
```
Tässä näkyy linux_hosts-yläryhmä, joka sisältää neljä aliryhmää. Näin yhdellä ryhmänimellä komento voidaan kohdistaa useisiin eri laiteryhmiin yhtä aikaa.

## Mitä hyötyä ryhmistä on?

Jos ajatellaan esimerkiksi tässä tehtävässä kohtaa 4.3, jossa on tarkoitus asentaa SNMP kolmeen koneeseen, olisi todella työlästä asentaa se erikseen jokaiseen. Ansiblen playbookien avulla on mahdollista automatisoida asennukset ja inventoryn ryhmien avulla automaatio on mahdollista kohdistaa haluttuihin laitteisiin.
Ryhmistä on siis valtavasti hyötyä, kun komentoja voidaan kohdistaa usealle laitteelle yhtä aikaa, ja myös hallinta onnistuu keskitetysti ja yhteisiä asetuksia on helppo asettaa.

# Suorita ensimmäinen playbook

Aluksi siirryttiin playbook-hakemistoon ja suoritettiin `ping.yml`-playbook komento.

```bash
cd /ansible/playbooks
ansible-playbook -i ../inventory.ini ping.yml
```
Komennon tarkoitus on testata Linux-konttien hallintayhteyksiä ja reitittimien komentojen suorittamista. Kyseinen playbook sisältää kaksi erillistä osiota. Ensimmäisessä osassa se testaa `linux_hosts`-ryhmän laitteiden yhteyksiä. Sen tarkoitus on tarkistaa, pystyykö Ansible muodostamaan hallintayhteyden ja suorittamaan testimoduulin kohdelaitteella.

Toisessa osiossa testataan `routers`-ryhmän reitittimiä suorittamalla niillä `show version`-komento. Kyseisen komennon tulos tallennetaan muuttujaan ja jos suoritus onnistuu, playbook tulostaa viestin laitteen tavoitettavuudesta.

Ensimmäisellä kerralla Linux-kontit palauttivat kaikki kuitenkin `unreachable`-virheilmoituksen. Alla olevissa kuvissa näkyy osa kohdista, jokainen kontti palautti saman tuloksen.

![Ansible ping testi1](images/ansible_ping1.png) 
![Ansible ping testi play recap1](images/ansible_playrecap1.png)

Tässä kohtaa oli tiedossa, että ainakin osaan konteista olisi pitänyt pystyä muodostamaan yhteys. Niinpä piti selvittää, miksi SSH-yhteyttä ei voitu muodostaa mihinkään niistä. Ihan aluksi tarkastettiin `web1`-kontin SSH-palvelimen olemassaolo komennolla:

```bash
docker exec clab-hamk-verkonhallinta-golden-web1 sh -c 'command -v sshd'
```
Tuloksena oli `/usr/sbin/sshd` eli SSH-palvelimen ohjelma kyllä löytyi. Seuraavaksi tarkastettiin palvelun tila:

```bash
docker exec clab-hamk-verkonhallinta-golden-web1 service ssh status
```
Tuloksena selvisi, että `ssh not running`. Tästä syystä SSH-yhteyden muodostaminen epäonnistui alussa. SSH-palvelin käynnistettiin manuaalisesti komennolla:

```bash
docker exec clab-hamk-verkonhallinta-golden-web1 service ssh start
```
Sama tehtiin konteille `db1`, `attacker`, `client1` ja `branch-client`.

Seuraavaksi suoritin saman `ping.yml`-playbookin uudelleen kuin alussa ja tulos muuttui.

![Ansible ping testi2](images/ansible_ping2.png) 
![Ansible ping testi play recap 2](images/ansible_playrecap2.png)

Nyt kaikki viisi Linux-konttia, joiden SSH-palvelimet käynnistettiin, vastasivat onnistuneesti. Muissa viidessä se epäonnistui edelleen. Reitittimien show version -komennon suorittaminen epäonnistui taas siksi, että Ansible ei löytänyt tarvitsemaansa Paramiko-kirjastoa.

Näistä tuloksista voidaan päätellä, että Ansible tarvitsee toimivan hallintayhteyden kohdelaitteisiinsa. Näiden Linux-konttien tapauksessa SSH-palvelimen käynnistäminen mahdollisti yhteystestin onnistumisen. Lisäksi eri laitetyyppien hallintaan voidaan tarvita erilaisia Ansible-moduuleja ja ohjelmistoriippuvuuksia.

# Esimerkkiplaybookit

## SNMP Playbook

| Moduuli | Tehtävä |
|------------|------------|
| apt | Päivittää pakettilistan ja asentaa tarvittavat paketit. |
| copy | Kirjoittaa SNMP:n asetustiedoston. |
| sysvinit | Hallitsee tilaa ja käynnistää SNMP-palvelun, huolehtii myös palvelun uudelleenkäynnistämisestä handlerissa. |
| shell | Tarkistaa pgrep-komennolla, että SNMP-prosessi on käynnissä. |
| debug | Tulostaa vahvistusviestin. |

Alkuperäisessä SNMP playbookissa käytettiin `service`-moduulia, mutta kun playbookia yritettiin suorittaa komennolla: 

```bash
ansible-playbook -i ../inventory.ini install-snmp.yml
```
Playbookin suoritus SNMP-palvelun käynnistysvaiheessa kuitenkin epäonnistui, jolloin Ansible palautti virheilmoituksen `service is in unknown state`. `Service`-moduuli pyrkii käyttämään kohdejärjestelmän omaa palvelunhallintaa, kuten `systemd`:tä, mutta Docker-konteissa ei välttämättä ole käynnissä varsinaista `init`- tai `systemd`-järjestelmää, mikä aiheuttaa virheen.

![Playbookin epäonnistunut suoritus](images/playbook_failed.png)

Tämän vuoksi `service`-moduuli korvattiin `sysvinit`-moduulilla, joka ohjaa palveluita suoraan `SysV`-käynnistysskriptien avulla. Kyseinen muutos sai komennon toimimaan oikein.

![Playbookin onnistunut suoritus](images/playbook_ok.png)

Lopuksi tehtiin vielä kokeilu, että SNMP varmasti toimii komennolla:

```bash
ansible ubuntu_hosts -i /ansible/inventory.ini -m shell -a 'snmpget -v2c -c public localhost 1.3.6.1.2.1.1.5.0'
```
Kyseinen komento suorittaa snmpget-kyselyn kaikkiin neljään konttiin Ansiblella. Kyselyllä haluttiin hakea laitteiden `sysName.0`-tieto, joka onnistuessaan vahvistaa, että SNMP-agentit ovat käynnissä ja vastaavat kyselyihin, eli silloin SNMP toimii. Se palautti kyseisen tulosteen:

![Playbookin toiminnan tarkistus](images/playbook_test.png)

Tästä nähdään että neljä konttia tosiaan vastaavat, ja palauttivat onnistuneesti oman nimensä.

**Muuttujat:**

SNMP-playbookista löytyy `vars`-lohko:

```YAML
vars:
    snmp_community: public
```  
Sen avulla on määritelty muuttujan `snmp_community` arvoksi `public`. Tuota muuttujaa käytetään SNMP-asetustiedoston muodostamisessa:

```YAML
content: |
    rocommunity {{ snmp_community }}
```
Näin samaa asiaa ei tarvitse kirjoittaa montaa kertaa useaan eri paikkaan. Ja jos arvoa tarvitsee myöhemmin muuttaa, on muutos helpompi tehdä vain yhteen kohtaan.

**Handlers:**

Handlerit eli käsittelijät, ovat tehtäviä, jotka suoritetaan vain silloin, kun jokin toinen tehtävä on saanut aikaan oikeasti muutoksen ja ilmoittanut kyseisestä muutoksesta notify-määrityksellä.

Tässä SNMP playbookissa, jos `snmpd.conf`-tiedoston sisältö muuttuu, handler `restart snmpd` käynnistää SNMP:n uudelleen. Jos tiedoston sisältöön ei tule muutoksia, handleria ei suoriteta.

## Node Exporter Playbook

| Moduuli | Tehtävä |
|------------|------------|
| apt | Päivittää pakettilistan ja asentaa tarvittavat wget- ja tar-paketit. |
| file | Luo asennushakemiston. |
| get_url | Lataa Node Exporterin. |
| unarchive | Purkaa ladatun paketin. |
| copy | Kopioi suoritettavan ohjelman asennushakemistoon. |
| shell | Käynnistää Node Exporterin taustaprosessina. |
| uri | Tarkistaa, vastaako Node Exporter HTTP-pyyntöön. |
| debug | Tulostaa vahvistusviestin. |

Node Exporterin playbook suoritettiin komennolla:

```bash
ansible-playbook -i ../inventory.ini install-node-exporter.yml
```
Kyseinen komento onnistui.

![Playbookin suoritus](images/NEplaybook_install.png)

Node Exporterin toiminta tarkastettiin vielä komennolla 

```bash
ansible ubuntu_hosts -i /ansible/inventory.ini -m uri -a 'url=http://localhost:9100/metrics status_code=200'
```
Kyseisellä komennolla ansible testaa, vastaako Node Exporterin HTTP-rajapinta pyyntöön jokaisessa `ubuntu_hosts`-ryhmän kontissa.

![Node Exporter toiminta testi](images/NE_test.png)

Jokaisesta kontista tuli HTTP-200 vastauskoodi, mikä vahvistaa, että Node Exporterin mittarirajapinta on tavoitettavissa ja vastaa pyyntöön.

**Muuttujat:**

Node Exporter playbookista löytyy myös `vars`-lohko:

```YAML
vars:
    node_exporter_version: "1.9.1"
```
Kyseistä muuttujaa käytetään esimerkiksi ladattavan tiedoston URL-osoitteessa ja puretun hakemiston nimessä. Tällä tavoin ohjelman versiota on helppo vaihtaa yhdestä kohdasta.

**Miksi handlers puuttuu?**

Node Exporter ei tarvitse erillistä handleria toimiakseen, sillä sen käynnistäminen tapahtuu suoraan `shell`-komennolla. Playbook pysäyttää mahdollisen aiemman Node Exporter -prosessin ja käynnistää sen uudelleen jokaisella suorituskerralla. Siksi erillistä handleria tähän toimintoon ei tarvita. Toisin kuin SNMP, jonka playbookissa handleria hyödynnetään siihen, että palvelu saadaan käynnistymään uudelleen, jos jokin sen konfiguraatiotiedostossa muuttuu.

# Oma playbook

## Web-palvelin

Valitsin alkuun tehtävän A, koska minulla on aiempaa kokemusta HTML-merkintäkielestä. Oli kiinnostavaa yhdistää se tällaiseen tehtävään.

Aluksi luotiin playbook `/ansible/playbooks` hakemistoon:

```bash
nano install-webserver.yml
```
Tämän jälkeen playbookille kirjoitettiin sisältö, jonka tehtävänä olisi automatisoida Nginx-palvelimen asennus ja käyttöönotto kontissa `web1`.

```YAML
---
- name: Install and configure Nginx web server
  hosts: web1
  become: true

  vars:
    webserver_name: web1

  tasks:

    - name: Update package cache
      apt:
        update_cache: yes

    - name: Install Nginx package
      apt:
        name: nginx
        state: present

    - name: Create index.html
      copy:
        dest: /var/www/html/index.html
        content: |
          <!DOCTYPE html>
          <html>
          <head>
            <title>Web Server</title>
          </head>
          <body>
            <h1>Welcome to {{ webserver_name }}</h1>
            <p>This page was created using Ansible.</p>
          </body>
          </html>

    - name: Start and enable Nginx
      sysvinit:
        name: nginx
        enabled: yes
        state: started

    - name: Verify Nginx web server
      uri:
        url: http://localhost:80
        status_code: 200
      register: result

    - name: Display verification
      debug:
        msg: "Nginx running on {{ webserver_name }}. HTTP status: {{ result.status }}"
```  
Kyseinen playbook siis:

- päivittää pakettilistan ja asentaa Nginxin.
- luo `index.html`-tiedoston, joka sisältää verkkosivun, josta näkyy palvelimen nimi. Palvelimen nimen näyttämiseen käytetään `webserver_name`-muuttujaa.
- käynnistää Nginxin ja ottaa sen käyttöön `sysvinit`-moduulilla.
- tarkistaa `uri`-moduulilla, että web-palvelin varmasti vastaa HTTP-pyyntöön.
- tulosti vahvistusviestin, jossa näkyvät palvelimen nimi ja HTTP-testin palauttama tilakoodi.

Playbook suoritettiin komennolla:


```bash
ansible-playbook -i ../inventory.ini install-webserver.yml
```
Suoritus onnistui, se palautti seuraavan tuloksen:

![Oman playbookin onnistunut suoritus](images/web_playbook.png)

`PLAY RECAP`-kohdassa näkyy `ok=7` eli seitsemän tehtävää, mukaan lukien järjestelmätietojen kerääminen onnistuivat. Sen lisäksi se kertoo kohdassa `changed=4`, että neljässä tehtävässä tehtiin muutoksia. Ja ehkä tärkein kohta, `failed=0` tarkoittaa, että yksikään tehtävä ei epäonnistunut, ja `unreachable=0` tarkoittaa, että hallintayhteys konttiin toimii.

Ennen `PLAY RECAP`-yhteenvetoa näkyy myös playbookin tulostama vahvistusviesti. `debug`-moduuli tulosti onnistuneesti tilakoodin 200, jonka `uri`-moduuli palautti tarkastettuaan web-palvelimen HTTP-yhteyden, sekä palvelimen nimen. 

![Oman playbookin task todiste](images/web_playbook_task.png)

## Tietokantapalvelin

Halusin seuraavaksi kokeilla tätä toistakin tehtävää, ihan harjoituksen vuoksi, jotta tämä playbookien toiminta jäisi kunnolla mieleen.

Aluksi playbook luotiin hakemistoon `/ansible/playbooks`, kuten aikaisempikin komennolla:

```bash
nano install-database.yml
```
Tämän jälkeen playbookille kirjoitettiin sisältö, jonka tehtävänä olisi vuorostaan asentaa ja käynnistää MariaDB-tietokantapalvelin koneelle `db1`. Ja sen jälkeen luoda testitietokanta.

```YAML
---
- name: Install and configure MariaDB database server
  hosts: db1
  become: true

  vars:
    database_name: testdb

  tasks:

    - name: Update package cache
      apt:
        update_cache: yes

    - name: Install MariaDB-server package
      apt:
        name: mariadb-server
        state: present

    - name: Install python3-pymysql
      apt:
        name: python3-pymysql
        state: present

    - name: Start and enable MariaDB
      sysvinit:
        name: mariadb
        enabled: yes
        state: started

    - name: Create database
      community.mysql.mysql_db:
        name: "{{ database_name }}"
        state: present
        login_unix_socket: /run/mysqld/mysqld.sock

    - name: Verify MariaDB is working
      command:
        cmd: mariadb-admin ping
      register: result
      changed_when: false

    - name: Display verification
      debug:
        msg: "MariaDB status: {{ result.stdout }}."
```
Tämä kyseinen playbook siis:

- päivittää pakettilistan ja asentaa MariaDB:n ja `python3-pymysql`-kirjaston.
- käynnistää MariaDB:n ja ottaa sen käyttöön `sysvinit`-moduulilla. Ja jos ympäristö tukee sitä, `enabled: yes` ottaa käyttöön palvelun automaattisen käynnistyksen.
- luo tietokannan nimeltä `testdb` käyttämällä muuttujaa `database_name`. Lisäksi se määrittelee paikallisen Unix-socketin, jonka kautta MariaDB-yhteys muodostetaan.
- tarkistaa MariaDB-palvelimen toiminnan `command`-moduulilla suorittamalla komennon `mariadb-admin ping`.
- tulosti vahvistusviestin, joka näyttää MariaDB:n tarkistuskomennon palauttaman tuloksen.

Playbook suoritettiin komennolla:

```bash
ansible-playbook -i ../inventory.ini install-database.yml
```
Suoritus onnistui, se palautti seuraavan tuloksen:

![Toisen oman playbookin onnistunut suoritus](images/database_install.png)

`PLAY RECAP`-kohdassa näkyy `ok=8`, eli kahdeksan tehtävää, mukaan lukien järjestelmätietojen kerääminen onnistuivat. Sen lisäksi se kertoo kohdassa `changed=3`, että kolmessa tehtävässä tehtiin muutoksia. Ja ehkä tärkein kohta, `failed=0` tarkoittaa, että yksikään tehtävä ei epäonnistunut, ja `unreachable=0` tarkoittaa, että hallintayhteys konttiin toimii. Tässä pitää huomioida, että playbookiin lisättiin onnistuneen suorituksen jälkeen vielä `changed_when: false`-määritys. Siksi yllä olevassa kuvakaappauksessa näkyy edelleen `changed=3`.

Ennen `PLAY RECAP`-yhteenvetoa näkyy myös että playbook suoritettiin onnistuneesti, koska se palauttaa oikein `MariaDB status: mysqld is alive` todisteen.

Kokeilin lisäksi komentoa:

```bash
ansible db1 -i /ansible/inventory.ini -m command -a 'mariadb -e "SHOW DATABASES;"'
```
Jonka tarkoituksena on näyttää kaikki `db1`-kontissa olevat tietokannat. Tuloksessa näkyy myös playbookilla luotu `testdb`-tietokanta, se vahvistaa että MariaDB-palvelin suoritti onnistuneesti SQL-kyselyitä ja testitietokannan luominen onnistui.

![Testi playbookin toiminnasta](images/show_databases.png)

# Järjestelmätietojen kerääminen

Järjestelmätiedot kerättiin komennolla:

```bash
ansible all -i ../inventory.ini -m setup
```
Kyseinen setup-moduuli kerää kohdelaitteiden järjestelmätietoja eli Ansible-faktatietoja.

| Laite | Käyttöjärjestelmä | IP-osoite | Prosessorien määrä | Muistin määrä |
|------------|------------|------------|------------|------------|
| r1 | Ubuntu 24.04 | Ei palautunut | 1 | 15 565 MB |
| r2 | Ubuntu 24.04 | Ei palautunut | 1 | 15 565 MB |
| r3 | Ubuntu 24.04 | Ei palautunut | 1 | 15 565 MB |
| web1 | Ubuntu 24.04 | 172.20.20.6 | 1 | 15 565 MB |
| db1 | Ubuntu 24.04 | 172.20.20.7 | 1 | 15 565 MB |
| client1 | Ubuntu 24.04 | 172.20.20.3 | 1 | 15 565 MB |
| branch-client | Ubuntu 24.04 | 172.20.20.4 | 1 | 15 565 MB |
| attacker | Kali Linux 2026.3 | 172.20.20.2 | 1 | 15 565 MB |
| prometheus | Ei saatu tietoja | - | - | - |
| grafana | Ei saatu tietoja | - | - | - |
| zabbix | Ei saatu tietoja | - | - | - |
| cadvisor | Ei saatu tietoja | - | - | - |
| ansible | Ei saatu tietoja | - | - | - |

Järjestelmätietojen kerääminen onnistui kahdeksasta laitteesta, viidestä  Linux-kontista ja kolmesta reititinkontista. Viiden muun kontin kohdalla Ansible palautti `UNREACHABLE`-virheen, koska SSH-yhteyden muodostaminen niihin kontteihin epäonnistui. Virheilmoituksessa näkyy `Connection refused`, eli yhteys porttiin 22 torjuttiin kokonaan. Tämä saattaa johtua siitä, ettei kyseisissä konteissa ole SSH-palvelinta käytössä, tai se ei syystä tai toisesta ole käynnissä. Kontit voivat kuitenkin toimia muuten normaalisti, vaikkei niissä SSH-palvelinta olisikaan. Myös Ansible-kontti toimii kyllä hallintakoneena, vaikka SSH-yhteys siihen epäonnistui.

Lisäksi Ansible palautti jokaiselle kyselyyn vastanneelle laitteelle yhden fyysisen prosessorin. Lisäksi tulosteessa näkyi kahdeksan prosessoriydintä ja 16 loogista prosessoria. Voikin huomata, että kaikilla laitteilla, jotka vastasivat onnistuneesti, on sama määrä prosessoreita ja muistia. Tämä johtuu todennäköisesti siitä, että Docker-kontit näkevät yhteisen WSL2-isäntäympäristön resursseja. Näin ollen myöskään näytetyt prosessorimäärät eivät välttämättä kuvaa jokaiselle kontille erikseen varattuja prosessoreita, vaan WSL2-isäntäympäristön prosessoriresursseja.

# Vertailu

| Käsin tehty asennus | Ansiblella tehty asennus | 
|------------|------------|
| Komennot kirjoitetaan ja suoritetaan yksitellen. | Playbook suorittaa määritellyt tehtävät automaattisesti. |
| Jokaiselle laitteelle täytyy suorittaa samat työvaiheet erikseen. | Sama playbook voidaan suorittaa useille laitteille samanaikaisesti. |
| Asetuksiin voi tulla vahingossa eroja, koska ne on aina määriteltävä erikseen. | Samat määritykset voidaan ottaa käyttöön kaikissa kohdelaitteissa kerralla. |
| Jos asennus halutaan toistaa, pitää jokainen työvaihe tehdä uudelleen. | Jos asennus halutaan toistaa, playbook voidaan suorittaa uudelleen yhdellä komennolla. |
| Sopii yksittäisiin, pieniin muutoksiin. | Erityisen hyödyllinen suuremmissa ympäristöissä. |

Automaatiosta on paljon hyötyjä, erityisesti isoissa verkkoympäristöissä, mutta myös pienemmissä, jos tiettyjä prosesseja halutaan nopeuttaa. Näitä asennuksia voi verrata aikaisemmassa tehtävässä tehtyyn SNMP:n asennukseen, jossa palvelun asentaminen useisiin kontteihin tarkoitti samojen komentojen toistamista. Ansiblen playbookeilla tämä on sujunut paljon jouhevammin. Ansiblen avulla palvelun asentaminen useaan konttiin onnistui yhdellä komennolla, koska playbook kohdistettiin inventoryssa määriteltyyn `ubuntu_hosts`-ryhmään. Playbookit mahdollistavat myös asetusten muuttamisen helposti usealle laitteelle yhtä aikaa, ilman automaatiota jokaisen laitteen asetuksia pitäisi muuttaa yksitellen.

Lisäksi Ansiblen playbookeihin voidaan lisätä varmistuksia, että ns. turhia asennuksia ei tule tehtyä. Jos playbookin määrittelee oikein, se tarkastaa, onko jo kyseinen asennus kontissa. Jos paketti on jo asennettuna, ei sitä yritetä asentaa enää uudelleen. On kuitenkin otettava huomioon, että automaation käyttöönotto vaatii osaamista, ja ymmärrystä, miten verkkoympäristö toimii. Täytyy tarvittaessa osata paikantaa oikeat moduulit ja ongelmat jos jotain ilmenee. Esimerkiksi tässä tehtävässä SNMP-playbookin `service`-moduuli ei toiminut Docker-ympäristössä odotetusti, vaan se piti vaihtaa `sysvinit`-moduuliin, jotta se saatiin toimimaan.

Joskus pärjätään ilman automaatiota, mutta on tilanteita, joissa se voi olla välttämätöntä. Ajatellaan esimerkiksi isoa organisaatiota, jolla on satoja tai jopa tuhansia verkkolaitteita ja palvelimia. Jos jokaiselle niistä pitäisi tehdä tietoturvapäivitykset käsin, kuluisi siihen valtavasti aikaa ja resursseja ja samalla inhimillisten virheiden mahdollisuus kasvaisi huomattavasti. Jotta kaikkien verkkolaitteiden ja palvelinten ylläpitäminen olisi yhä tehokasta ja turvallista, on paljon parempi käyttää automaatiota. Näin myös järjestelmien asetukset pysyvät yhdenmukaisina.

# Yhteenveto

Tässä tehtävässä tuli opittua jopa melko laajasti, mitä automaatio verkkoympäristössä tarkoittaa. Sen hyötyjä, haasteita ja sitä, miten se yleisesti toimii. Playbookien rakentaminenkin alkoi sujua, kun pääsi toiseen tehtävään kiinni. Tässä tuli myös tutustuttua vielä syvemmin, miten verkkoyhteyksiin ja Ansible-ympäristöön liittyviä ongelmia voidaan selvittää. Tämä tuli esille esimerkiksi silloin, kun mietin, miten nuo esimerkkiplaybookit saa toimimaan ensimmäistä kertaa.

Raportin teko alkoi myös sujumaan paremmin tällä kertaa. Tutustuin syvemmin siihen, miten erilaiset Markdown-merkinnät toimivat ja mitä ne tarkoittavat. Ja sitä kautta, miten tällainen raportti kannattaisi rakentaa toimivaksi kokonaisuudeksi ja miten erilaisia Markdown-muotoiluja voi hyödyntää.