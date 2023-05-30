Ohjeet Windows 10-työaseman, Linux SRV1- ja Linux SRV2-järjestelmien käynnistämiseen:

Käynnistä Windows 10-työasema, Linux SRV1 ja Linux SRV2.
WebODM-selaimen avaaminen Windows 10-työasemalla:

Avaa selain Windows 10-työasemassa.
Siirry WebODM:n etusivulle. Riittää, että pääset etusivulle.
Kirjaudu sisään WebODM:ään seuraavilla käyttäjätunnuksilla: Käyttäjätunnus: administrator, Salasana: Q2werty.
Projektin luominen ja kuvien prosessointi WebODM:ssä:

Kun olet kirjautunut sisään WebODM:ään, napsauta etusivun oikeassa yläkulmassa olevaa "+ ADD PROJECT" -painiketta.
Anna projektille nimi ja napsauta sitten "+ Create Project" -painiketta.
Paina projektin kohdalla oikealla olevaa "select images" -painiketta.
Valitse haluamasi kuvat (voit valita useita kuvia painamalla Ctrl-näppäintä samalla kun valitset) ja paina "OPEN" -painiketta.
Valitse "Option"-kohdasta haluamasi kuvankäsittelyvaihtoehto (esimerkiksi "fast orthophoto").
Napsauta oikeassa alakulmassa olevaa "Review" -painiketta.
Napsauta "Start Processing" -painiketta ja odota, kunnes kuva on käsitelty.
Kun kuva on käsitelty, "Tasks", "viewmap" ja "Edit" -kohdissa on plusmerkki (+). Napsauta plusmerkkiä, jolloin avautuu lisää vaihtoehtoja.
Napsauta "Download assets" -kohdassa olevaa nuolen kuvaa ja sen jälkeen "ALL ASSETS". Tämä lataa ZIP-tiedoston "Downloads"-kansioon.
Pura ZIP-tiedosto.
QGIS:n käyttäminen:

Avaa QGIS käyttämällä työpöydän pikakuvaketta.
Napsauta isoa lukevaa "New Projekt" -painiketta oikealla tai vasemmassa yläkulmassa napsauta "Project" ja valitse "New".
Avaa tiedostonhallinta ja siirry purkamasi ZIP-tiedoston sijaintiin. Avaa kansio ja vedä kaikki .json-päätteiset tiedostot vasemman alakulman "Layers"-ruutuun QGIS:ssä.
Kun haluat tallentaa QGIS-projektin PostgreSQL-palvelimelle, voit käyttää kahta tapaa: Tapa 1 (kohta 17) tai tapa 2 (kohdat 18-20).
Tapa 1: Tallentaminen PostgreSQL-palvelimelle (kohta 17):

Napsauta "Project" -valikkoa yläpalkissa ja valitse "Save to".
Valitse "PostgreSQL" ja napsauta "OK".
Tapa 2: Tallentaminen PostgreSQL-palvelimelle (kohdat 18-20):

Napsauta tehtäväpalkista "Database", mikä avaa DB Managerin.
Valitse DB Managerista "PostGIS". Tarvittaessa napsauta hiiren oikealla painikkeella "Connect" ja anna käyttäjätunnus "postgres" ja salasana "Q2werty".
Kun kohde on valittuna sinisellä, paina "Import Layer/File" -painiketta.
Onnea! Voit nyt tehdä uuden dokumentaation näiden ohjeiden pohjalta.