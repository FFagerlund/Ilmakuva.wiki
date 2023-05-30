# SQL asennus
Perus asetuksilla Kirjautumiseen pystyy käyttämään SQL ja Windows käyttäjää. SQL Admin: KIINTEISTO\peruna

lisättiin Serverin Domainiin
## SQL Porttien salliminen
Inbound rule 1433
Outbound rule 1433


Verkkoprotokolla

Napsauta hiiren kakkospainikkeella "TCP/IP":iä ja valitse "Ominaisuudet".

Siirry "Protokolla"-välilehteen ja varmista, että "Käytössä" on asetettu arvoon "Kyllä".

Siirry "IP-osoitteet"-välilehteen ja selaa alaspäin osioon, jossa haluat sallia yhteydet.

"IPAll"-osiossa määritä haluttu porttinumero "TCP-portti"-kenttään (esim. 1433 oletusportille).

Klikkaa "OK" tallentaaksesi muutokset.

## ICMP
Ei saanut pingattua Serveriä mutta kun kävi antamassa tämän säännön pingaus toimi.

MsSQL server pingaus salliminen

ICMP-liikenteen salliminen Windowsin palomuurissa:

Avaa Windows Defenderin palomuuri.

Vasemmanpuoleisessa ruudussa valitse "Saapuvat säännöt".

Oikeanpuoleisessa ruudussa napsauta "Uusi sääntö..." luodaksesi uuden saapuvan säännön.

Uuden saapuvan säännön avustajassa valitse "Mukautettu" ja napsauta "Seuraava".

Jätä kaikki vaihtoehdot tarkistamatta "Ohjelma" -näytössä ja napsauta "Seuraava".

"Protokolla ja portit" -näytössä valitse "ICMPv4" protokollaksi. Voit valita myös "ICMPv6", jos se on sovellettavissa. Napsauta "Seuraava".

Valitse "Minkä tahansa IP-osoitteen" tai määritä IP-osoitealue, josta aiot pingata SQL-palvelinta. Napsauta "Seuraava".

"Toiminta" -näytössä valitse "Salli yhteys". Napsauta "Seuraava".

Jätä kaikki profiilit valittuna (Domain, Private, Public). Napsauta "Seuraava".

Anna säännölle nimi, esimerkiksi "Salli ICMP-ping-pyyntö". Voit lisätä myös kuvailevan tekstin halutessasi. Napsauta "Valmis".
