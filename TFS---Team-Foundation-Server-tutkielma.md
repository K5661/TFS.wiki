# Ominaisuus A 

Spostin lähettäminen automaattisesti kaikille tallentamisen tai kommentoinnin jälkeen 

 * Ominaisuuden vastuuhenkilö: Koodaaja 5
 * Status (Ehdotus/Hyväksytty/Hylätty)

## Kuvaus

JALOn tulee tukea automaattista spostin lähetystä kuhunkin vaiheeseen kuuluville aktoreille. 
Esivaatimuksena on että käyttäjä on tallentanut tai tarkistanut joka vaiheessa vaaditut sposti osoitteet.

| Automaattinen spostin lähettäminen|
| :-------------|
| **Actor: Oppilas**|
| 1. JALO pystyy lähettämään automaattisesti kaikille asianomaisille spostin kun jotain talletetaan/kommentoidaan|
| 2. Kun käyttäjä palauttaa uuden version dokumentistaan kysyy JALO automaattisesti halutaanko tämä tiedottaa muille spostilla? |
| 3. JALO tarjoaa käyttäjälle kysymyksen "Haluatko lähettää muille spostin muutoksesta?" sekä KYLLÄ / EI painikkeet|
| 4. Painamalla "KYLLÄ" JALO tallentaa dokumentin sekä lähettää spostit asianosaisille|
| 5. Painamalla "EI" JALO tallentaa dokumentin mutta ei lähetä sposteja kenellekään|
| 6. JALO palaa samaan tilaan jossa oltiin ennen toiminteen käynnistämistä |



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
