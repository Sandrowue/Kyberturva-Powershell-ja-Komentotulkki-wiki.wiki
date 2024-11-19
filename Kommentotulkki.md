# Windows-komentotulkki
Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot muistuttavat pitkälti vanhoja **DOS**käyttöjärjeselmä (Disk Operating System) komentoja. Tästä syystä puhutaan usein DOS-kommennoista.

# PowerShell-tulkki
Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikieli, jonka on tarkoitus korvatat vanhempi komentotulkki, josta puuttuvat kunnolliset ohjelmarakenteet, kuten silmukat. PowerShell on tarkoitettu komentojen suorittamisen automatisointiin ja siinä voi halutessaan käyttää Powershell komentojen sijaan tutumpia DOS- tai Linux-komentoja.

| Tarkoitus | CMD/DOS | PowerShell | Linux/Unix | 
|---|---|---|---|
Luo uuden hakemiston esim. `md libraries` | md | mkdir | mkdir 
Vaihtaa hakemistoa, esim. `cd C:\User\Adm` `.` on nykyinen hakemisto, `..` ylemmän tason hakemisto. | cd | Set-Location | cd
Poistaa hakemiston, esim. `rd huuhaa` | rd | Remove-Item | rd / rmdir 
Näyttää hakemiston sisäällön, esim `dir C:\Users\Adm\Pictures` | dir | Get-ChildItem | ls 
Tulostaa tekstitiedostojen sisällön, esim. `type requirements.txt` | type | Get-Content | cat
Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old` | copy | Copy-Item | cp 
Poistaa tiedoston, esim. `del requirements.txt` | del | Remove-Item | rm

> :warning: Samasta PowerShell komentosovelmasta (Commandlet) saattaa olla useita aliaksia.
Esimerkiksi Remove_Item poistaa sekä hakemistoja(kansio) että tiedostoja. Siksi siihen on tehty aliakset sekä tiedoston että hakemiston poistamista varten. Alkuperäisessä DOS-käyttöjärjestlmässä tarvittiin erilliset komennot tiedoston ja kansion poistamiseen.

> :bulb: PowerShell mahdollistaa myös CMD-komentojen ja ohjelmien suorittamisen `&`-merkin avulla, esim. `&Excel.exe` käynnistää Excel-sovelluksen.

## Ohjausmerkit
Komentotulkissa, PowerShell-skripteissä ja Linux terminaalissa käytetään ohjausmerkkejä. Ne ilmenevät seuraavasta taulukosta:
| Tarkoitus | Symbooli | Suomi | Englanti |
|---|---|---|---|
Komennon tulosten ohjaaminen seuraavalle kommennolle | &#124; | Putki(tus) | Pipe(line)
Kommennon tulosten ohaaminen tiedostoon | > | uudelleen ohjaus | redirect
Kommennon syötteen lukeminen tiedostosta (ei toimi kaikkien komentojen yhteydessä) | < | tiedoston luku | read
Viitataan siihen hakemistoon, jossa ollaan. Tarvitaan esim. `.ps1`-tiedostojen ajamiseen esim. `.\Activate.ps1` | . | nykyinen hakemisto | current directory
käytetään siirtyessä ylemmän tason hakemistoon `cd ..` | .. | isäntähakemisto | parent directory
Windows: käyttäjän profiilipolku, Linux: käyttäjän Home-kansio | ~ | kotihakemisto | home directory
Muuttujan tunniste | $ | dollari | dollar
ulkoisten ohjelmien suoritus, esim. `& Notepad.exe` | & | et-merkki | and sign 