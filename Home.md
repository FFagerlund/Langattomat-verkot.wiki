Tehtävänä on tutustua erilaisiin langattomiin verkkoteknologioihin ja tehdä kustakin oma Wiki-sivu

# Zigbee-verkot: taajuudet / kanavat

Zigbee nimellä tunnettu pienitehoinen, lyhyen kantaman radioliikenteen standardi kuuluu WPAN-standardi perheeseen.

Zigbee-verkko koostuu kolmesta pääkomponentista: koordinaattoreista (co-ordinator), reitittimistä (router) ja päätelaitteista (end device).

Zigbee-laitteiden käyttäminen vaatii yhteensopivan keskittimen

Ensimmäiset Zigbee-spesifikaatiot määrittelivät useita erillisiä Zigbee-laiteprofiileja muun muassa kotiautomaatioon, älymittaukseen sekä terveydenhuoltoon. Vuonna 2016 julkaistun Zigbee 3.0:n merkittävin uudistus oli laiteprofiilien yhdistäminen BDB (Base Device Behavior) -mallin alle, mikä lisäsi yhteensopivuutta eri valmistajien välillä.

Zigbee verkkotopologiat 
Kolme eri verkkotopologiaa, jotka ovat tähti, puu ja verkko (mesh)




Zigbee toimii ISM (Industrial, Scientific and Medical) taajuusalueella. Sen käyttö ei vaadi erillistä lupaa.
<img width="1500" height="1100" alt="Untitled Diagrtöoaitpiajptjawam drawio" src="https://github.com/user-attachments/assets/cfe027a4-4075-4c6f-913e-e862ae61c53a" />



Thread on moderni, matalaenerginen ja luotettava mesh-verkkoteknologia älykodin laitteille. Se mahdollistaa laitteiden suoran kommunikoinnin ilman keskitettyä siltaa, mikä vähentää viivettä ja parantaa kattavuutta. Thread-verkko tarvitsee toimiakseen reunareitittimen (kuten Apple TV tai Google Nest), joka yhdistää verkon internetiin. 



## Zigbee
| Frequency Band (MHz) | Frequency Range (MHz) | Modulation Technique | Bit Rate (Kbps) | Country | Number of Channels |
|---|---|---|---|---|---|
868 |   868-868.6 | BPSK | 20 |  Europe | 1
915 | 902-928 | BPSK | 40 | USA and Australia | 1-10, 13 (North America)
2400 | 2400-2483.5 | OQPSK | 250 | Worldwide | 16

2. Thread-verkot: taajuudet / kanavat
## Thread
| Center Frequency | Frequency Range | Bandwidth | No. of Channels | Data Rate |
|---|---|---|---|---|
868.3 MHz | 868 - 868.6 MHz | 0.6 MHz | 1 MHz | 250 Kbps
915 MHz | 902 - 928 MHz | 26 MHz | 30 MHz | 250 Kbps
2450 MHz | 2400 - 2500 MHz | 100 MHz | 100 MHz | 250 Kbps 


| Käsite | Threadissä? | Selitys |
|---|---|---|
| ISM-kaista    | ✅           | 2.4 GHz radioalue    
| Access Point  | ❌           | Wi-Fi-käsite         
| Edge device   | ✅           | sensorit, lamput     
| Router        | ✅           | mesh-reititys        
| Border Router | ✅           | yhdistää internetiin 
| SSID          | ❌           | vain Wi-Fi   


3. Mikä on Matter-standardi

Thread = moderni, IP-pohjainen, avoimempi

Zigbee = vanhempi, hub-pohjainen, laajempi laitetuki



Zigbee = older wireless protocol, widely used, often needs a hub

Thread = newer wireless protocol, IP-based, more efficient and future-focused

Matter = compatibility standard that can run on top of Thread/Wi-Fi to unify devices

Matter on avoin älykkään kodin yhteysprotokolla, joka mahdollistaa viestinnän laitteiden, mobiilisovellusten ja pilvipalvelujen välillä.



Ensimmäiset Zigbee-spesifikaatiot määrittelivät useita erillisiä Zigbee-laiteprofiileja muun muassa kotiautomaatioon, älymittaukseen
sekä terveydenhuoltoon. Vuonna 2016 julkaistun Zigbee 3.0:n merkittävin uudistus
oli laiteprofiilien yhdistäminen BDB (Base Device Behavior) -mallin alle [90, s. 28],
mikä lisäsi yhteensopivuutta eri valmistajien välillä.