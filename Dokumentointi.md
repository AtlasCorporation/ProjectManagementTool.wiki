## 1. Asennuksessa huomioitavaa

- Tietokannan lisääminen
- Seuraavien nuget-pakettien lisääminen:
    - MarkedNet
    - DHTMLX Gantt
    - Oktokit

## 2. Tietoa ohjelmasta

ProjectManagementToolin tarkoitus on toimia kuten sen nimi antaa ymmärtää, eli se on työkalu projektinhallintaan. Sen avulla voidaan tarkkailla työn etenemistä, työtunteja ja kustannusarvioita. Hallintatyökalu tulee jokaisen sen suunnittelijan portfolion liitteeksi, jossa ohjelmoijan projektien etenemistä voidaan tarkastella. Kyseinen työkalu noudattaa kolmikerros-arkkitehtuuria.

- ####Toteutuneet vaatimukset
    - GANTT-Chart
    - Committien live feedi githubista
    - MySQL Tietokannan pystytys
    - Tunnusten tallentaminen tietokantaan
    - Työtuntien tallentaminen tietokantaan
    - UI tehty käyttäjäystävälliseksi
    - Autentikointi

- ####Ohi / Yli alkuperäis vaatimusten
    - Sisäänrakennettu markdown dokumenttien kirjoittaminen

- ####Toteutumatta jääneet vaatimukset
    - Githubin dokumentaation live feedi

- ####Toteutuneet ei-toiminnalliset vaatimukset
    - Skaalautuvuus
    - Tietoturva
    - Käytettävyys
    - Ylläpidettävyys

## 3. Kuvaruutukaappaukset tärkeimmistä käyttöliittymistä + lyhyet käyttöohjeet jollei "ilmiselvää"

## 4. Ohjelman tarvitsemat /mukana tulevat tiedostot/tietokannat

Tietokannan luontilauseet, sekä insertit löytyvät projektin juuresta kansiosta AtlasDatabase tai linkistä:

[AtlasDatabase](https://github.com/AtlasCorporation/ProjectManagementTool/tree/master/AtlasDatabase)

#### ER-Kaavio tietokannasta
![](https://github.com/AtlasCorporation/ProjectManagementTool/blob/master/Pictures/Atlast_ER.png)

## 5. Tiedossa olevat ongelmat ja bugit sekä jatkokehitysideat

## 6. Mitä opittu, mitkä olivat suurimmat haasteet, mitä kannattaisi tutkia/opiskella lisää jne

- ####Mitä opittu?
    - Tietoturvaa (XSS ja SQL injection)
    - Oktokitin käyttöä
    - MarkedNetin käyttöä
    - Gantt chart työkalun käyttöä
    - Chart-kontrollin käyttöä

- ####Haasteita
    - Tietokannan rakenteen muotoilu
    - Gantt-chartin piirtäminen
    - Tietokannan datan parsinta käyttöliittymälle

## 7. Tekijät, vastuiden ja työmäärän jakautuminen

    - Olli Nissinen
    - Aleksi Vuorela
    - Janne Möttölä

Ryhmän yhteistyö toimi hyvin ja pielestämme projekti on riittävän kattava sekä monipuolinen kiitettävään arvosanaan. Varsinkin kun huomioidaan osa-alueiden monipuolisuus ja määrä. Osa-alueet saimme jaettua hyvin ryhmän kesken.

## Työtunti jakauma
|Työtehtävä| Olli | Aleksi | Janne |
|:---:|:---:|:---:|:---:|
| Tietokanta | 12h |||
| Gantt Chart | 0h|||
| Pie Chart | 0h |||
| UI | 2h |||
| Tietoturva | 4h |||
| Kirjautuminen / Rekisteröinti | 2h |||
| Github commit feedin luku | 0h |||
| Suunnittelu | 6h |||
| Dokumentointi | 5h |||
| Integrointi | 3h |||
| Dokumentin kirjoitus työkalu | 6h |||
| Autentikointi | 0h |||
| Yht. | 40h |||

