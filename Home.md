# VMWare-verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![CyberVerkko drawio](https://github.com/Sandrowue/Kyberturva/assets/71585959/9c3df0ad-0a73-498e-9881-a517e5382177)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi koneella (Rasekon Nettisivun Serveri) on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvemille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

Kun rakennetaan Windows-toimialue (domain), ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa `192.168.196.10`. Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forwarder**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3`. Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2`, koska siitä on forward-määritys luokan palvelimiin.

## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalisen verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reitittimet lopulta internettiin.

## DHCP-palvelin
VMWaren NAT.verkossa on DHCP (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-asetukset:

* IP-osoite
* verkkoosoite
* reitittimen (default gateway) IP-osoite
* DNS-palvelimen IP-osoite

Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimeen integroidun DNS-palvelimen IP- osotetta. Sikisi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia. Esimerkin **CyberWS1**-koneen asetuksiksi määritellään:

* IP-osoite: `192.168.196.30` (Jokin käyttämätön osoite jonka viimeinen numero on alle 128)
* Verkkobittien määrä: 24
* Reitittimen osoite: `192.168.196.2` (VMWaren Gateway)
* Ensisijainen DNS-palvelin: `192.168.196.10` (AD-koneen IP-osoite)

## Reititin 
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää viruaalisen verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reitittimet lopulta internttiin.

## NAT-prosessi
Reitittimeen on integroitu NAT-palvelu (Nework Adress Translation) joka muuttaa VMWare verkon käyttämät IP-osoitteet oikean koneen käyttämäksi IP-osoitteeksi.