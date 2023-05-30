WebODM-selaimen avaus Win10-työasemalla

Avaa selain Win10-työasemassa.
http://192.168.231.60/
Siirry WebODM:n etusivulle.

Kirjaudu WebODM:ään näillä käyttäjätunnuksilla:

|Käyttäjätunnus|Salasana|
|---|---|
|Admin|Q2werty|

Projektin luominen ja kuvien prosessointi WebODMssä:

paina etusivun oikeassa yläkulmassa olevaa  ADD PROJECT nappulaa.

Anna nimi ja paina "+ Create Project" -nappulaa.

Paina projektin kohdalla oikealla olevaa "select images" -nappulaa.

Valitse kuvat ja paina open.

Valitse Options kohdasta kuvankäsittelyvaihtoehto

Paina oikeassa alakulmassa olevaa "Review" nappulaa

Paina Start Processing nappulaa ja odota kuvan käsittelyä

Kun kuva on käsitelty, "Tasks", "viewmap" ja "Edit" -kohdissa on plusmerkki. Paina plusmerkkiä, jolloin avautuu lisää vaihtoehtoja.

paina "Download assets" -kohdassa olevaa nuolen kuvaa ja sen jälkeen "ALL ASSETS". Tämä lataa ZIP-tiedoston "Downloads"-kansioon.

Pura ZIP-tiedosto.

QGIS:n käyttäminen:

Avaa QGIS käyttämällä työpöydän pikakuvaketta.

paina New Projekt nappulaa yläkulmassa paina Project ja valitse New.

Avaa tiedostonhallinta ja siirry purkamasi ZIP-tiedoston sijaintiin. Avaa kansio ja vedä kaikki .json-päätteiset tiedostot vasemman alakulman "Layers"-ruutuun QGIS:ssä.

QGIS-projektin Tallennus PostgreSQL-palvelimelle

paina Project valikkoa yläpalkissa ja valitse Save to ja valitse PostgreSQL.

tai 

paina tehtäväpalkista "Database", mikä avaa DB Managerin.

Valitse DB Managerista "PostGIS". Tarvittaessa paina hiiren oikealla painikkeella "Connect" ja anna käyttäjätunnus "postgres" ja salasana "Q2werty".

Kun kohde on valittuna, paina Import Layer/File nappulaa.
