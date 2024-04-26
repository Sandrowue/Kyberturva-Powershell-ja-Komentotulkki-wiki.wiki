# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttöjåärjestelmän peruskommentojen avulla. Suurin osa toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä olevat verkkoasetukset saadaan komennolla `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`.
* Uudet asetukset pyydetään kommennolla `ipconfig /renew`

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch), Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviiva parametrin edessä. Esim. `arp -a`. Kommennot voivat myös olla useammasta osasta koostuvia, esim. `route print`.