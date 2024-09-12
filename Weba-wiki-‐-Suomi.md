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

Paranneltu ja selkeämpi versio ohjeesta:

# Uutisten luominen

## 1. Uuden uutisen luominen

1. Kirjaudu sisään tiimisi käyttäjätunnuksilla sisällönhallintajärjestelmään osoitteessa: [https://cms.luuppi.fi/admin](https://cms.luuppi.fi/admin)
2. Avaa **Content Manager** sivupalkista.
3. Valitse **News**.
4. Paina **Create new entry**.

## 2. Kieliversiot

- Uutinen täytyy lisätä sekä suomen- että englanninkieliseen versioon.
- Vaihda kieliversiota oikean reunan **Locales**-valikosta.
- Muista tallentaa muutokset ennen kuin siirryt toiseen kieliversioon.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdYFhsR-zv6YK08MPK2fs6eq735LXdrA23YOv5aRfMCxHoXJX8Vq6DF9e6zgJKNoupTOwVX23DyfS6SzGWzM6nQTUa5PgVvRSi0EmciZXOMM_U9P-J28dJFx7eRKRBXHuICPfZedT6iPhl5DDmHNViwmthv?key=yqhlOM_cBjIti54cZunMmw)

## 3. Sisällön lisääminen uutiseen

1. **Otsikko**: Lisää uutisen otsikko kenttään **Title**.
2. **Kirjoittajat**: Lisää kirjoittajien nimet (etu- ja sukunimi) kohtaan **authorName**.
3. **Tittelit**: Kirjoittajien tittelit lisätään kohtaan **authorTitle** (esim. Koulutuspoliittinen vastaava).
4. **Kirjoittajakuva**: Lisää kirjoittajakuva, jos haluat, kohtaan **authorImage**.
5. **Kuvaus**: Lisää uutisen lyhyt kuvaus kohtaan **Description** (näkyy etusivulla otsikon alla).
6. **Sisältö**: Uutisen varsinainen teksti, väliotsikot ja kuvat lisätään **Content**-kenttään.

### Sisältövinkit:
- Uutisen otsikkoa ei tarvitse lisätä sisällön alkuun. Älä käytä **Heading 1**-elementtiä.
- Käytä väliotsikoita (esim. **Heading 2**, **Heading 3**) selkeyttämään tekstiä.
- Lisää kuvat valitsemalla **Image** pudotusvalikosta ja lataa kuva **Add more assets** -valinnan kautta.
- Linkit voit lisätä haluamaasi kohtaan tekstissä painamalla **linkki-kuvaketta**.
- Content Manager asettaa automaattisesti tyhjät rivit elementtien väliin, joten älä lisää niitä käsin.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfhGmVK08ts7H4TZTEz02a_aJ1fI0qzrIuu6flW8_usFHlY6CPSCrGoJQGJMhq73ablg6uDJ9sup6CrApOUscg4J0JcQ7umj13GHPgPGdgY_deGNELzDmS9amh_xasNxexh1XqzyOT-LucdWVZOvCch-b0?key=yqhlOM_cBjIti54cZunMmw)

## 4. Bannerin ja kategorian lisääminen

- **Banneri**: Lisää kansikuva kohtaan **Banner**. Kuvasuhde tulee olla 1080 x 600.
- **Slug**: Luo URL-osoitteen loppu eli **slug**. Esimerkiksi: "kopo-kuulumiset". Englanninkieliselle versiolle lisää slugiin "-en" (esim. "kopo-kuulumiset-en").
- **Kategoria**: Valitse kategoria, suomeksi esimerkiksi **Uutinen** ja englanniksi **News**.

## 5. Hakukoneoptimointi (SEO) ja jaettavuus

1. **SEO-tiedot**: Täytä **metaTitle** ja **metaDescription**, jotka näkyvät hakukoneiden tuloksissa ja jaettaessa uutinen somessa.
2. **OpenGraph**- ja **Twitter-kuvat**: Lisää halutessasi kansikuva myös näihin kenttiin, jotta uutisen esikatselukuvaksi tulee banneri, kun uutinen jaetaan sosiaalisessa mediassa. Yleisesti hyvä käytäntö on aina täyttää nämä kentät ja käyttää samaa banner-kuvaa kuvana.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeixLCVHHN_XT4qBe21M1CFRJ5SdoFnQhfvHjXMLjOHyxsE1ryZwSCtJGBLSZwUYPTxx_Mc6Sd4eCUVaO5UciHOn7I6eXiY5hs4rimGx_ySWoGHi0twANsctoNbV_5kkFdAYIUyWynaR1_VdioCuIo-N1ae?key=yqhlOM_cBjIti54cZunMmw)

## 6. Uutisluonnoksen tallentaminen ja julkaiseminen

1. Tallenna uutinen painamalla **Save**.
2. Voit esikatsella uutista Luuppi-betassa: [https://beta.luuppi.fi/fi](https://beta.luuppi.fi/fi).
3. Julkaise uutinen painamalla **Publish**. Muista julkaista molemmat kieliversiot!
4. Voit myöhemmin tehdä muutoksia uutiseen, jotka tulevat näkyviin tallennuksen jälkeen.

## 7. Mediakirjaston hyvä käyttö

- Nimeä selkeästi kaikki mediakirjastoon lisätyt kuvat, esim. **Uutisen_nimi_banneri**.
- Käytä kansioita järjestyksen ylläpitämiseksi. Luo uusi kansio **news**-kansion sisälle uutisen nimellä.

## 8. Yleisimmät virheet

- **"Drag"**-tekstit: Jos kopioit tekstiä, poista ylimääräiset "drag"-tekstit.
- **Tyhjät rivit**: Content Manager lisää automaattisesti tyhjiä rivejä, joten poista turhat tyhjät rivit.
- **Julkaisun tarkistus**: Varmista, että uutinen näkyy oikein Luupin sivuilla ja julkaisupäivä on oikea.

Jos ongelmia ilmenee, ota yhteyttä web-tiimiin webmaster@luuppi.fi.