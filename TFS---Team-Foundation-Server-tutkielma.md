# Team Foundation Server 

## 1.1 Team Foundation Serverin perusteet

Team Foundation Server (TFS) sekä Visual Studio Team Services (VSTS) on Microsoftin kehittämiä tuotteita pääasiallisesti ohjelmisto kehitykseen jota voidaan käyttää seuraavissa prosesseissa:

* Lähdekoodin hallintaan
* Raportointiin
* Vaatimusten hallintaan
* Automatisointiin buildien osalta
* Laboratorion hallintaan 
* Testaus hallintaan
* Julkistus hallintaan


TFS on nykyisin käytettävissä kahdella eri tavalla: paikallisasennuksella palvelimelle ja on-line tilassa eli pilvessä. Pilven käyttöä suositellaan sen mahdollistaessa päivitysten tapahtuvan automaatisesti ilman käyttäjän tarvetta huolehtia niistä. Tämä vähentää myös paikallisten administraattoreiden tarvetta koska palvelimet ohjelmistoineen ja konesaleineen toimii keskitetysti internetin takana. Keskitetyn hallinnan avulla yritykset säästävät rahaa vähentyneiden henkilöstö ja laitesali kulujen kautta.

Pilvipalvelussa toimiva TFS jota siis kutsutaan Visual Studio Team Services (VSTS) on ollut tähän asti ainoastaan Azure palvelussa toimiva mutta viime aikoina Microsoft on avannut mahdollisuuksia pilvipalveluidensa hyödyntämiseen myös muilla kuin Azure platformillaan. Tämä muodostaa uuden mahdollisuuden koodin kehittäjille hyödyntää Microsoftin tuotteita mm Amazon Web Services (AWS) palvelussa. Tämän voisi kuvitella aiheuttavan entistä enemmän liiketoiminnan kasautumista yhteen toimijaan kuten Amazoniin. Erilaiset muutokset liiketoiminta ympäristöissä isojen yritysten osalta pitävät tosin palapelin liikenteessä, eli kaikki ei ole keskittymässä AWS:ään kuten elokuinen ilmoitus Targetilta, yhdeltä Amerikan suurimpiin kuuluvalta vähittäismyynti liikkeeltä, siirtyä pois ASW:stä johtuen Amazonin siirtymisestä retail-kauppaan Whole Foodsin oston jälkeen osoitti. Yksi potentiaalinen hyötyjä on Microsoftin Azure pilvipalvelu jossa VSTS myös sijaitsee edelleen. 

(Microsoft-4, 3.2.2107)

(CNBC, 31.8.2017.)

TFS:llä koodin hallinta tapahtuu joko Microsoftin Team Foundation Version Control (TFVC) ohjelmiston tai sitten avoimen lähdekoodin Git ohjelmiston avulla. Pääasiallisesti TFS on rakennettu Microsoftin Visual Studio kehitys ympäristön yhteyteen mutta sitä voi toi käyttää muiden ohjelmisto kehitys ympäristöjen (Integrated Development environment – IDE) kanssa. TFS:llä pystytään hallitsemaan koko tuotekehityksen elinkaarta ja se tarjoaa automaatio ja monitorointi työkalun ohjelmiston kehitykseen. Sitä voidaan soveltaa myös laite raudan kehitys hankkeissa josta on tehty pilotti hankkeita mm Microsoftilla. Tuettavista kehitys vaiheista voidaan tunnistaa seuraavat vaiheet:

* Integraatio
* Testaus
* Julkistus
* Infrastruktuurin hallinta

Pyrkimys TFS:n käytöllä on nopeuttaa ohjelmistokehityksen syklejä ja siten se on tyypillisesti käytössä ohjelmisto hankkeissa joissa käytetään Scrum, Agile tai CMMI menetelmiä. Agile voi myös sisältää Scrum menetelmän sisällään. Tätä tapaa on sovellettu mm projektissa jossa olen ollut mukana ja siten keskityn tässä kuvaamaan TFS asioita Agile menetelmän ja siinä käytetyn Scrum prosessin mukaan.

(Microsoft-3 3.2.2017)

Kuvassa 1 esitetään TFS:ssä Agilen kanssa käytetty Scrum prosessin vaiheet. Tässä tuotte pohjautuu ”Epic” kertomuksille tuotteen toiminnasta ja ne ovat edelleen jaettuina  ominaisuuksiin (Feature). Tästä eteenpäin prosessissa tulee eteen backlog joka on käytetystä prosessista riippuvainen, joko käytetään puhtaassa Agilessa PBI (product backlog item), Agilen ja Scrum prosessin risteytyksessä käyttäjä tarinat (User stories) tai CMMI:n vaatimukset (requirements) nimityksiä. Kaikki nimitykset kuvaavat toimitettavaa asiakasarvoa ja niihin liittyvää tarvittavaa työtä. Alla olevassa kuvassa käytetään ”User stories” eli käyttäjä tarina lähetymis tapaa Agile/Scrum mallin mukaan.

![Kuva 1 - Agile ja Scrum prosessi TFS:ssä](https://www.lucidchart.com/publicSegments/view/20138b01-8c5d-43b6-81fa-979359e9f8c0/image.png)

(Microsoft-1 3.2.2017)

TFS rakentuu siten skaalattavalle monikerros arkkitehtuurille, jossa primäärinen struktuuri koostuu sovellus kerroksesta joka hoitaa prosessi logiikan ja myös Microsoftin Team Web Access (TWA) löytyy tästä kerroksesta. TWA on menetelmä jonka avulla mm Azuren käyttäjät voivat ottaa TFS:n käyttöönsä kuten tässä harjoituksessa tehdään. Data- ja sovellus kerrokset voivat olla samalla koneella, datan tallentamiseen käytetään tietokanta sovelluksia kuten Microsoft SQL Server. TFS:n data voidaan jakaa myös geograafisesti laajalle, sen mahdollistaa Project Collection kerros. Kyseisessä kerroksessa sijaitsevat Team Project palvelimet joissa toimivat SQL tietokannat voivat sijaita eri puolilla maailmaa. 

Raportointi TFS sovelluksesta tapahtuu kasaamalla kaikista palvelimista data yhteen varasto tietokantaan (Data Warehouse) joka tasaa datan analysointia ja raportointia varten Analysis Services toiminnolle. 

TFS voidaan myös integroida SharePoint palvelin farmille. Data warehouse tai Analysis Service raportoinnin vahvistamiseksi voidaan käyttää SQL Server Reporting työkalua. Mikäli tarvitaan enterprise tason projekti suunnittelua on TFS integroitavissa Microsoft Project Serverin kanssa joka mahdolistaa enterprise tason tuoteportfolio- ja resurssihallinnan sekä projektin seurannan.

Client rajapintojen kannalta TFS tarjoaa Java SDK:n sekä .NET Framework SDK:n. Niiden lisäksi TFS pystyy kommunikoimaan lähes minkä tahansa työkalun kanssa joka pystyy kutsumaan web service palveluja. Käyttäjä voi myös tilata TFS:ltä järjestelmähälytykset jotka lähetetään mikäli esimerkiksi tehtävää (work item) muutetaan tai build valmistuu. Hälytysten muotoa ja määrää voi kehitys tiimi itse hallita ja tehdä päätökset millaiset hälytykset rakennetaan. Hälytyksille voidaan rakentaa myös liiketoimintaan liittyviä sääntöjä tai muita skenaarioiden mukaisia liipaisevia hälytyksiä.
Erilaisia client eli palvelimen asiakas sovelluksia eri käyttötarpeisiin on olemassa mm seuraavat:

* Microsoft Excel
* Microsoft Project
* Microsoft PowerPoint
* Visual Studio
* Microsoft Test Manager


Edellisistä Excel ja Project tukevat kaksi suuntaista datan siirtoa eli käytännössä Project:iin voidaan laittaa aikataulutus joka sitten ladataan TFS:ään jossa tapahtuu kehittäjien statuksien päivitys ja lopuksi data saadaan takaisin Project:iin ilman että projektin vetäjän tarvitsee erikseen pyytää järjestelmää keräämään raporttia.

Geograafisesta tiimien hajautumisesta johtuvaa hallinnallista ongelmaa TFS:ssä on pyritty ratkaisemaan lisäämällä Feedback Client työkalu. Kyseisellä työkalulla on mahdollista audio visuaalisesti tallentaa sovelluksen toimintaa, tehdä kuvaruudun kaappausta ja lisätä kontekstuaalista informaatiota joka voidaan lähettää kehitystiimille osoituksena ko asioista.

(Microsoft-2 3.2.2017)
(TechTarget N.d.)


## 1.2 TFS testaus suunnittelu




## Tärkeimmät ominaisuuteen liittyvät käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

[Use Case 1 - JALOon rekisteröityminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1)

[Use Case 2 - Lopputyöaiheen hyväksyttäminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-2)
   

## Mahdolliset käyttäjätarinat (User Storys)

    Oppilaana on helpompi käyttää järjestelmää sen tukiessa kussakin vaiheessa keille pitää lähettää viestiä.
    Ohjaajana saan nopeutettua omia työtehtäviäni kun spostin riveille ei tarvitse yhtenään
    kirjoittaa alusta alkaen kaikkea.

## Ominaisuuteen liittyvät käyttöliittymä näkymät tai mockup

## Ominaisuuteen liittyvät toiminnalliset vaatimukset

|Vaatimus: Käyttäjän rekisteröidessä itsensä järjestelmään JALO kerää sposti tiedot niiden henkilöiden osalta jotka järjestelmä automaattisesti allokoi oppilaan työhön |
|Vaatimus: Käyttäjän tulee syöttää JALOon kuhunkin asiaan liittyvien aktoreiden sposti osoitteet kun henkilöitä pitää liittää annettuihin kenttiin (mm vertais arvioija)|
|Vaatimus: Mikäli käyttäjällä ei ole mahdollista syöttää sposti osoitetta liitettävälle henkilölle, lähettää JALO viimeistään kolmen päivän kuluttua sposti ilmoituksen puuttuvasta sposti osoitteesta Oppilaalle|


## Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

    Uuden spostin lähetys saa kestää < 1.5 s JAMKin sisällä lähetettäessä

## Ominaisuuteen liittyvät rajaukset

    Tervehdysviestin muodon on noudatettava etukäteen muodostettavaa sposti formaattia

## Ominaisuuteen liittyvät testitapaukset
|Testi|	Testin lähde |	Kuka vastaa|
|:-:|:-:|:-:|
|Testitapaus 1 [Spostin lähettäminen, Oppilas](https://github.com/K5661/TTOS100-Reppu/wiki/Testi-tapaus-1)| [Use Case 1 - JALOon rekisteröityminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1) | Testaaja 2|
|Testitapaus 2 [Spostin lähettäminen, Koulutus Vastaava](https://github.com/K5661/TTOS100-Reppu/wiki/Testi-tapaus-2) | [Use Case 1 - JALOon rekisteröityminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1) |Testaaja 2 |
|Testitapaus 3 | |
|Testitapaus 4 | |
|Testitapaus 5 | |
|Testitapaus 6 | |


* Aikataulu 30.11.2017
* Status 	Ei testattu
* Hyväksytty/ Hylätty 	-
