# SQL asennus
Perus asetuksilla Kirjautumiseen pystyy käyttämään SQL ja Windows käyttäjää. SQL Admin: KIINTEISTO\peruna

lisättiin Serverin Domainiin
## SQL Porttien salliminen
Inbound rule 1433
Outbound rule 1433

 Network Protocol 

Right-click on "TCP/IP" and select "Properties."

In the "Protocol" tab, ensure that "Enabled" is set to "Yes."

In the "IP Addresses" tab, scroll down to the section for the IP address on which you want to allow connections.

In the "IPAll" section, specify the desired port number in the "TCP Port" field (e.g., 1433 for the default port).

Click "OK" to save the changes.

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
