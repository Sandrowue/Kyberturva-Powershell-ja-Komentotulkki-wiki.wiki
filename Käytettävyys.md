# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttöjåärjestelmän peruskommentojen avulla. Suurin osa toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä olevat verkkoasetukset saadaan komennolla `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`.
* Uudet asetukset pyydetään kommennolla `ipconfig /renew`

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch), Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviiva parametrin edessä. Esim. `arp -a`. Kommennot voivat myös olla useammasta osasta koostuvia, esim. `route print`.

## Yhteyden muodostuminen
Yhteyden muodostuminen edellyttää nienselvityksen ja reitityksen oikeaa toimintaa. Testaamiseen käytetään **PING**-komentoa (Packet Internet Gropher).

Esim. komento `ping www.raseko.fi` selvittää, vastaako Rasekon web-palvelin.

```C:\Users\WuthrichSandro>ping ict-opinnot.starasoft.intra

Pinging stara-sps19.starasoft.intra [10.66.0.21] with 32 bytes of data:
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127

Ping statistics for 10.66.0.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

DNS-palvelu toimii, koska ping kertoo palvelimen IP-osoitteen `10.66.0.21`. Myös yhteys on kunnossa koska kaikkiin neljän lähetetyyä testipakettia tulivat takaisin lähettäjälle.

> :warning: PING-komento käytää **ICMP**-protokollia (Internet Control Message Protocol), jossa ei ole porttinumeroita. Tästä syystä -NAT-palvelua käytettäessä vastauksia ei välttämättä saada, koska NAT-palvelin ohjaa vastaukset väärälle koneelle.

## DNS-vikojen selvittäminen

Kommennolla `nslookup` saa yhteyden omissa asetuksissa määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysytään Rasekon web-palvelimen tietoja.

```
C:\Users\WuthrichSandro>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> www.raseko.fi
Server:  DC1.starasoft.intra
Address:  10.66.0.2

Non-authoritative answer:
Name:    fi-rantala.seravo.com
Addresses:  2a01:4f9:3a:14d9::2
          2a01:4f9:4b:2349::2
          135.181.140.230
          135.181.132.118
Aliases:  www.raseko.fi
```
  
Vastaus saatiin oman nimipalvelimen välimuistista (non-authoritative answer). Vastauksesta selviää, että palvelimen todellinen nimi on `fi-rantala.seravo.com` ja että sillä on 2 kpl IPv6-osoitteita ja 2 kpl IPv4-osoitteita.