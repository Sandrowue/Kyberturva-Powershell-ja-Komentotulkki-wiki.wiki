# VMWare-verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![CyberVerkko drawio](https://github.com/Sandrowue/Kyberturva/assets/71585959/786c67a3-c40a-4762-932e-704c35755c2a)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi koneella (Rasekon Nettisivun Serveri) on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvemille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.
