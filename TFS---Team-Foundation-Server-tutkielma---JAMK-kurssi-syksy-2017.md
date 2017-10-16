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

TFS/VSTS testaus suunnitteluun tutustuttiin käyttämällä Azuressa toimivaa WebAccess palvelua joka kuuluu mm aiemmin tunnettuun MSDN kehittäjä tilaukseen. Sen nimi vaihtui toista vuotta sitten mutta idea ko tilaamisen sisällössä on sama.

TFS pohjautuu ajatukselle jossa testisuunnitelma tehdään suite-menetelmällä, eli kukin iso projekti koostuu test suite -kokonaisuuksista. Suite kasataan jollekin seuraavista kolmesta menetelmästä:

* Static Suite
* Requirements suite (User stories)
* Requirements suite (User stories)
* Query-based suite

Static suite pohjautuu ajatukselle että testit saattavat olla ilman vaatimuksia luotuja. Vaatimukset voi luoda tai olla luomatta testi tapauksille.

Requirements suite (User stories) vaihtoehdossa lähtökohta on että testit tehdään aina vaatimuksia tai käyttäjä tarinoita vastaan. Vaatimusten on siis oltava olemassa ensin jotta testi suunnitelma ja siinä olevat testi tapaukset voidaan linkittää vaatimuksiin. 

Query-based suite -tavassa oletetaan että sekä vaatimukset ja testi tapaukset ovat kaikki olemassa ja tässä vaiheessa ne vain linkitetään toisiinsa ja annetaan käyttäjille oikeudet kantaan.

Valitsemalla Requirements suite -pohjaisen vaihtoehdon päästään filtteröinti näkymään jossa kannassa olevat vaatimukset (käyttäjä tarinat tässä tapauksessa) voidaan etsiä. Valitsemalla ne vaatimukset jotka täyttävät määritykset luo TFS/VSTS niihin pohjautuvan testi suunnitelman.

Testi suunnitelmaan voidan lisätä uudet testi tapaukset (new test case). Osa testi templaten pohjan parametreistä tulee suoraan edellisten valintojen pohjalta vaatimukseen liittyen ja niiden lisäksi seuraavat parametrit tulee määrittää testi tapaukselle:


* Nimi
* Tag (suositeltava)
* Askeleet (steps)
* Prioriteetti status
* Yhteenveto
* Automaatiot
* Graafiset esitykset testi historiasta
* Linkit ulkoisiin dokumentteihin
* Liitteet

Linkkeihin voi kytkeä esimerkiksi SharePoint kannassa olevan kohdan ohjeeksi testaajalle. Liitteisiin voidaan laittaa testattavaan asiaan liittyvät dokumentit myös. On suositeltavaa käyttää linkitystä mikäli dokumentit ovat jo järjestelmässä.

Uusien testi tapausten luomisen lisäksi on mahdollista linkittää jo olemassa olevat testitapaukset. Kun testi tapaus on valmin suljetaan ja talletetaan se save and close -vaihtoehdolla oikeasta yläkulmasta. Huomaa että ko optio ei aktivoidu ennenkuin testi tapauksella on nimi.

Luodaan muutama uusi testi tapaus tälle kyseiselle vaatimukselle. Sen jälkeen testi voidaan ajaa aktivoimalla ko testitapaus, painamalla hiirellä oikean nappulan kautta ”Run” optio. Testi avaa uuden ikkunan johon voi askel-askeleelta raportoida testin suoritus vaiheet sekä valita pass tai fail valinnoista kussakin askeleessa.

Askel-askeleelta raportoinnin aikana merkitän kuhunkin kohtaan onko testi pass vai fail. Tarpeen vaatiessa voidaan vikaantuneeseen kohtaan merkitä lyhyt selostus sekä bugi raportti. TFS/VSTS avaa valmiin bugi raportti pohjan jossa näkyy askel-askeleelta testi sekvenssi sekä paikka jossa virhe tulee. Test suite tasolla näkyy kyseinen testi tapaus joka ei mennyt läpi punaisella vikaantumis rastilla varustettuna.

## 1.3 Pohdinta

Tehtävässä tuli vertailla TFS/VSTS palvelua TestLink sovellukseen. Jälkimmäistä on käsitelty toisessa harjoituksessa melko syvällisesti joten sen ominaisuuksia ei tässä harjotuksessa esitellä erikseen. Keskitytään arvioimaan TFS/VSTS palvelua nyt saatujen kokemusten pohjalta ja aiempaan TestLink harjoitukseen jossa luotiin ominaisuudet, käyttötapaukset sekä niitä vastaan määritellyt hyväksyntä-, toiminnalliset- ja ei-toiminnalliset testit.

Molemmat palvelut toimivat nykyään pilvessä. TFS on siirtymässä VSTS muotoon suuremmassa määrin, osa käyttäjistä tulee kuitenkin perinteiden takia olemaan paikallisen palvelimensa ympärille rakentavia joten nopeaa muutosta kokonaan VSTS:ään ei ole nähtävissä. Siten molemmat ovat tavallaan yhtä lailla tulevaisuuteen nojaavia palveluja. 

Avoimeen lähdekoodiin perustuva TestLink on toki niille osapuolille jotka niin haluavat vapaasti muuteltavissa ja mukautettavissa omaankäyttö tarpeeseen. Tätä mahdollisuutta TFS/VSTS ei anna, lähdekoodia ei ole saatavissa kyseisestä palvelusta. Läheskään kaikki toimijat eivät koe järkeväksi lähteä investoimaan koodin muuttamisiin joten lähdekoodin puutteellisuus ei todennäköisesti ole iso asia useille yrityksille. Niillä yrityksillä jotka todella haluavat mukauttaa järjestelmänsä on resurssit omasta takaa tehdä koko järjestelmä alusta alkaen eivät ne ole sidoksissa kumpaankaan palveluun.

Sekä TFS/VSTS että TestLink pohjautuvat yhtälailla nykyaikaisiin vaatimusten ja ominaisuuksien kautta tehtäviin testien määrittelyyn. TestLink vaikuttaa pilvessä olemisen kannalta hieman vähemmän hyödyntävän kyseistä potentiaali verrattuna TFS/VSTS:ään. Siinä missä kaupallisempi toteutus nojaa erilaisiin lisäsovelluksiin alkaen tietokannan sisältöön kytkeytymisestä, raportoinnista hallintaan sekä datan analysoinnista vaikuttaa TestLink olevan enemmän ”stand alone” tyyppinen ratkaisu. Toki siinä on käyttötarkoitukseensa soveltuvat ominaisuudet ja raportointi vaikuttaa olevan myös hyvin hallittu. 

Käytäjä ystävällisyydessä näiden kahden välillä TFS/VSTS vie voiton. Molemmat ovat tietokantaan perustuvia joten sen osalta käyttötottumukset pitää hakea tietokanta sovellusten käyttökokemuksien perusteella. TFS vaikkakin on edelleen tietokantamainen peittää sitä enemmän kuin Testlink. Jälkimmäinen on ja toimii selkeästi kuin tietokanta kenttineen. Myös sen rajoitukset ovat selvästi nähtävissä siten että TestLink tarjoaa vähemmän luokituksia ja kytkentä mahdollisuukisa kuin TFS/VSTS. 

Toiminta varmuudessa omien kokemusten pohjalta TFS on omaa luokkaansa. Etäkäytössä se pysyy pystyssä melko varmasti kun sitä vertaa omiin käyttökertoihin. TestLink puolestaan teki tuollakin lyhyehköllä harjoitelulla mm sellaiset virheet kuten näkymän päivittämättä jättämisen. Seurauksena oli kahteenkin kertaan taistelua testien luomisessa käyttötapausten alle. Puolen tunnin testien syöttämisen jälkeen kanta päivitti itsensä ja esiin tuli lukuisia testialoituksia jotka piti käsin poistaa kannasta. TFS ei nykyisellään tee tuollaisia virheitä vaan kanta päivittyy myös käyttöliittymässä sen mukaan kun päivityksiä tehdään. Siinä suhtessa TFS/VSTS on noista kahdesta selkeästi vakaampi toteutus.

Kokonaisuudessaan TFS/VSTS palvelussa näkyy isomman kehitystalon resurssien käyttö. Asiakkaita on osana isompaa kokonaisuutta enemmän luoden paremmat mahdollisuudet jatkokehitykselle. Myös järjestelmän testaukseen on saatavilla enemmän kaupallisia resursseja kuin TestLinkiin. TestLinkin ollessa entinen Nokian testityökalu on sen nykyisellä ylläpitäjällä omat haasteensa kuinka pitää palvelu toiminnassa ja kehittää sitä. Toki käytettävissä olevia open source kehittäjiä lienee olevan saatavilla, mutta kullakin open source instanssilla on omat prioriteettinsa ja tarpeensa jotka säätelevät palvlun kehittymistä. TFS/VSTS pohjautuu kaupalliseen tuotteeseen jolla on edelleen iso käyttäjäkunta ja kehitys on hyvin aktiivista juuri tällä hetkellä. Suomessa ollessani oli käytössä edullisempi versio TFS/VSTSstä ja nykyinen kaupallinen versio täysine toiminteineen on ihan oman tasoisensa käyttäjäkokemus. 

On selkeästi havaittavissa että pilveen siirtyminen on ollut hyvä liike TFS/VSTS:lle. TestLink lienee aina ollut enemmän pilvessä aiemmin kuin TFS/VSTS mutta laaja-alainen sovellettavuus ja kytkettävyys muihin sovelluksiin TFS/VSTS:n osalta on toista luokkaa kuin TestLinkin. Raportointi työkalut ja integroitumis aste yleisesti käytettyihin Office työkaluihin on helppoa toteuttaa kun molempien alueiden kehittäjät ovat samasta talosta. Jatkokehittämisen kannalta väli tulee vain kasvamaan TFS/VSTS:n pystyessä integroitumaan entistä tehokkaammin uusiin tuleviin Office työkaluversioihin. Siten TestLinkin tulevaisuuden kannalta sen vahvuus sattaa löytyä vahvemmasta kytkeytymisestä OpenOffice työkaluihin jossa on saavutettavissa parempi yhteensopivuus sekä mahdollisuus vaikuttaa jatkokehitykseen.

Pilven kannalta TFS/VSTS pystyy paremmin tukemaan isoja organisaatioita johtuen sen geopoliittisesta kytkeytyvyydestä eri palvelinten kesken. Raportointi työkalujen audiovisuaalinen käyttömahdollisuus antaa viitteitä siitä mihin suuntaan Microsoft on viemässä testiraportointia jatkossa. Myös testauksen nopeus ja sen kautta löydettävien bugien korjaaminen tulee olemaan entistä suuremmassa merkityksessä jatkossa ja silloin järjestelmien helppokäyttöisyys tule esille monella tapaa. Lisäksi Microsoftin järjestelmien tunnettuus edesauttaa sen todennäköisyyttä tulla valituksi testi suunnittelu ja raportointi työkaluksi.

Notkeiden (Agile) kehitysmenetelmien osalta TFS/VSTS nojaa selkeämmin tukemaan käyttäjiä kuin TestLink. Erot Agile/Scrum/CMMI prosessien osalta on paremmin pystytty ottamaan huomioon TFS/VSTS:ssä. Palvelua on mukautettu niin että kun valitaan käytetty prosessi taipuu työkalu siihen paremmin. TestLinkissä tulee ohjata itse kehittämällä testi tapaukset ja luonalla ne kantaan toimintaa siihen suuntaan joka prosessin kannalta on valittu.

Yhteenvetona todettakoon että molemmilla palveluilla pystyy suunnittelemaan tuotteen testauksen pohjautuen olemassa oleviin vaatimuksiin. TestLink vaatii nyt ja todennäköisesti jatkossakin suhteessa enemmän käsityötä ja räätälöintiä jotta sen avulla saa talletettua testitapaukset sekä tehtyä haluamansa raportit. TFS/VSTS puolestaan jatkaa integoritumistaan yleisiin Microsoft Office työkaluihin tehden siitä niin suunnittelun kuin aikataulutuksen kannalta helpomman käyttää. Molempiin joutuu opiskelemaan järjestelmän käytön, tietokanta sovellukset ja palvelut ovat ainakin toistaiseksi eroavia tyypillisten sovellusten käyttöliittymistä ja etenkin käyttö logiikasta.


## 1.4 TFS tutkielma video


[TFS tutkielma video](https://youtu.be/aPg1yhwZPcw )



**LÄHTEET**

TechTarget N.d. Visual Studio Team System, Viitattu 12.10.2017

http://searchwindevelopment.techtarget.com/definition/Visual-Studio-Team-System


Microsoft-1 03.02.2017. Visual Studio, Choose a process, Viitattu 12.10.2017

https://docs.microsoft.com/en-us/vsts/work/work-items/guidance/choose-process


Microsoft-2, Tools and clients that connect to VSTS and TFS 3.2.2017. Viitattu 12.10.2017

https://docs.microsoft.com/en-us/vsts/user-guide/tools


Microsoft-3, Key concepts for working with VSTS and TFS 3.2.2017. Viitattu 12.10.2017

https://docs.microsoft.com/en-us/vsts/user-guide/concepts?toc=/vsts/user-guide/toc.json&bc=/vsts/user-guide/breadcrumb/toc.json


Microsoft-4 About VSTS and Team Foundation Server 3.2.2017. Viitattu 12.10.2017

https://docs.microsoft.com/en-us/vsts/user-guide/about-vsts-tfs?toc=/vsts/user-guide/toc.json&bc=/vsts/user-guide/breadcrumb/toc.json


CNBC, 31.8.2017. Microsoft just made it easier for programmers to use archrival Amazon’s cloud, Viitattu 13.10.2017

https://www.cnbc.com/2017/08/31/microsoft-launches-aws-integrations-for-team-foundation-server-vsts.html


Microsoft 05.04.2017. VSTS – Scrum process work item types and work flow, Viitattu 13.10.2017. 

https://docs.microsoft.com/en-us/vsts/work/work-items/guidance/scrum-process-workflow?toc=/vsts/work/work-items/toc.json&bc=/vsts/work/breadcrumb/toc.json


Youtube 05.02.2015. TFS 2013 Tutorial: 40 – How to create Test Case Plan using TFS 2013 Web Access, Viitattu 13.10.2017

https://www.youtube.com/watch?v=a52j8exXzMM


Youtube 05.02.2015. TFS 2013 Tutorial: 42 – How to create requirement work item using TFS 2013 Web Access, Viitattu 13.10.2017

https://www.youtube.com/watch?v=xUfyeV88lJY


