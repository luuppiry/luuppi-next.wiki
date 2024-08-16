# Tapahtumien luominen

## CMS-järjestelmään kirjautuminen
Kaikki tapahtumat hallinnoidaan Content Management System (CMS) -järjestelmän kautta, joka sijaitsee osoitteessa [https://cms.luuppi.fi/admin/auth/login](https://cms.luuppi.fi/admin/auth/login). Siirry tälle sivulle ja kirjaudu sisään käyttäjätilisi tunnuksilla.

Jos olet Luuppi Hato ja sinulla ei ole tietoa CMS-tilistä, mutta uskot, että tällaiseen sinulla pitäisi olla pääsy, ota yhteyttä WWW/IT-tiimiin [webmaster@luuppi.fi](mailto:webmaster@luuppi.fi) tai käyttötapauksestasi riippuen tapahtumavastaaviin osoitteessa [tapahtuma@luuppi.fi](mailto:tapahtuma@luuppi.fi). (tai käytä Telegramia (ツ) )

<details>

<summary>📷 Esimerkkikuva</summary>

![image](https://github.com/user-attachments/assets/0180d34b-9864-4908-86c3-ddf529ead3a7)

</details>

## CMS-järjestelmän käyttö
Tilisi oikeuksista riippuen sinulla on pääsy erilaisiin sivuihin ja ominaisuuksiin. Yleisesti ottaen sinun pitäisi kuitenkin nähdä sivupaneeli, joka näyttää tältä:

<details>

<summary>📷 Esimerkkikuva</summary>

![image](https://github.com/user-attachments/assets/bd38f53f-02e0-49e9-bb99-5f5177c60a58)

</details>

Tapahtumien luomiseen liittyvä osio on vain "Content Manager", joka nimensä mukaisesti on sisällönhallintaan tarkoitettu. Olen kirjautuneena "tapahtuma"-tilillä, joka on rajoitettu tapahtumien hallintaan, joten näen vain kaksi kokoelmaa: "Event Roles" ja "Events".

"Events"-kokoelmasta löydät kaikki tapahtumat, kun taas "Event Roles" -kokoelmassa näkyvät erilaiset roolit, joita käyttäjällä voi olla. Roolit ovat periaatteessa käyttöoikeuksia, jotka voidaan manuaalisesti määrittää tai saada tapahtumailmoittautumisen kautta. Näitä rooleja voidaan käyttää esimerkiksi laajennettujen käyttöoikeuksien myöntämiseen tai rajoittamaan tapahtumailmoittautumisia tiettyihin rooleihin.

## Uuden tapahtuman luominen

Luo uusi tapahtuma siirtymällä "events"-kokoelmaan ja napsauttamalla "Create New Entry" -painiketta.

### Pakolliset kentät:

- **NameFi**: Tapahtuman nimi suomeksi.
- **NameEn**: Tapahtuman nimi englanniksi.
- **LocationFi**: Tapahtuman sijainti suomeksi. Esimerkki: "Pii-klubi, Yliopistonkatu 58b, 33100 Tampere."
- **LocationEn**: Tapahtuman sijainti englanniksi. Esimerkki: "Pii-klubi, Yliopistonkatu 58b, 33100 Tampere."
- **StartDate**: Tapahtuman alkamispäivämäärä.
- **EndDate**: Tapahtuman päättymispäivämäärä.
- **DescriptionFi**: Tapahtuman tarkka kuvaus suomeksi.
- **DescriptionEn**: Tapahtuman tarkka kuvaus englanniksi.
- **Image**: Tämä kuva näytetään tapahtumasivulla, etusivun esikatselussa ja linkkien esikatseluissa. **Suositeltu koko**: 1200x628 pikseliä.

<details>

<summary>📷 Esimerkkikuva</summary>

![scuffed](https://github.com/user-attachments/assets/55abebd0-727d-4f8e-915a-cb74d860d37c)

</details>

### Huomio rekisteröitymiskentästä:

- **Registration**: Dokumentaatio tästä kentästä on tällä hetkellä työn alla. **Älä käytä tätä kenttää ennen lisäohjeita.**

## Viimeistely
Heti kun napsautat "Save", tapahtuman pitäisi näkyä välittömästi verkkosivustolla.

## Hyvä tietää / Suosituksia
- **Lisää kuva aina, kun mahdollista:** Erityisesti suuremmissa tapahtumissa kuvan lisääminen antaa mukavan visuaalisen ilmeen.
- **Tee tapahtumia vain kunnollisilla kuvauksilla:** Välttääksesi sekaannuksia ja mahdollisia ongelmia, on suositeltavaa olla luomatta tapahtumaa, ennen kuin sinulla on kunnollinen tapahtumakuvaus. Sellaisten paikkamerkkien kuin "TBA" (ilmoitetaan myöhemmin) käyttäminen pitkään voi vähentää tapahtuman näkyvyyttä, vaikeuttaa sen löytymistä ja johtaa vanhentuneisiin linkkiesikatseluihin välimuistin vuoksi.
- **Pidä suomen- ja englanninkieliset tekstit synkronoituna:** Varmista aina, että tapahtumatietojen suomen- ja englanninkieliset versiot ovat yhtenäiset. Jos et ole varma englannin kielen taidoistasi, voit käyttää esimerkiksi ChatGPT:tä käännöksiin.
- **Vältä tapahtumien poistamista, ellei se ole tarpeellista:** Poista tapahtumia vain, jos se on ehdottoman välttämätöntä.
- **Älä käytä turhia välejä rich textissä:** Kun käytät niin sanottua "rich text"-editoria on suositeltavaa olla käyttämättä "tyhjiä rivejä". Ideana on käyttää "heading"-elementtejä jotka lisäävät jo itsessään tyhjää tilaa automaattisesti. Kokonainen tyhjä rivi luo melko ison tyhjän tilan tekstiin => näyttää tyhmältä. Tarkista aina muokkauksien jälkeen sivun ulkoasu.

> [!TIP]
> TUNI-tunnuksilla pystyy käyttämään ilmaiseksi [Microsoft-copilottia](https://copilot.microsoft.com/), jolla voi AI-generoida suhteellisen laadukkaita tapahtumakuvia (pohjautuu DALL-E). Hyvä "last resort" jos ei muuten tapahtumalle saa mitään kuvaa.