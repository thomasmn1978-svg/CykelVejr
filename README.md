# CykelVejr – rutevejr for cykelryttere

En enkelt HTML-side, der viser vejrudsigten langs en GPX-rute på de tidspunkter, du forventes at passere hvert punkt.

Designet er bygget til både computer og smartphone: på mobil ligger alt i et ark nederst, som kan trækkes op og ned, og siden følger telefonens lyse eller mørke tema.

## Funktioner

- **Upload eller træk en GPX-fil** ind på kortet (både `<trk>`-spor og `<rte>`-ruter understøttes).
- **Starttid og fart** bestemmer passagetiden for hvert vejrpunkt og forventet ankomst.
- **Bakker og vind påvirker farten** (kan slås fra): du sætter din fart på fladt uden vind, og CykelVejr sætter tempoet ned op ad bakke og i modvind og op ned ad bakke og i medvind.
- **Vejr pr. punkt** fra MET/YR: temperatur, nedbør med sandsynlighed, vind, vindstød og vindretning.
- **Modvind / medvind / sidevind** beregnet ud fra kørselsretningen på ruten ved hvert punkt, inkl. hvor stor en del af vinden der rammer dig forfra, bagfra eller fra siden.
- **"Føles som"-temperatur** (vindafkøling ud fra både vinden og din egen fart), som også bruges til forslag til påklædning.
- **Tidslinje** over turen med temperatur, "føles som", nedbør og vindtype time for time.
- **Vejroversigt** for hele turen med temperaturspænd, mest nedbør, kraftigste vindstød, hårdeste modvindspunkt og forslag til påklædning.
- **Vindfarvet rute** på kortet: rød for modvind, grøn for medvind, gul for sidevind – og hvor stor en andel af turens km hver type udgør. En lille forklaring på kortet viser farverne og siger til, når det næsten er vindstille (så er ruten grå).
- **Dagslys**: advarer hvis du starter før solopgang eller kommer i mål efter solnedgang.
- **Højdeprofil** med vejrpunkterne markeret. Klik på profilen for at tilføje et vejrpunkt.
- **Auto-punkter** tilføjer vejrpunkter med jævne mellemrum langs ruten med ét klik.
- **Ruteinfo**: distance, køretid, forventet ankomst og højdemeter (hvis GPX-filen har højdedata).
- **Gemte ruter**: alle uploadede ruter gemmes med deres vejrpunkter under fanen "Ruter", så du kan skifte mellem dem uden at uploade igen.
- **Del en tur**: del-knappen laver et link med rute, højdedata, vejrpunkter, starttid og fart, så andre kan åbne præcis samme tur.
- **Huskes til næste gang**: seneste rute, egne punkter og fart gemmes lokalt i browseren.
- Klik på et vejrpunkt i listen for at finde det på kortet.

## Brug

Åbn `index.html` i en browser – der kræves ingen build eller server.

## Datakilder

- Vejr: [MET Norway Locationforecast](https://api.met.no/) (YR)
- Kort: [OpenStreetMap](https://www.openstreetmap.org/)
- Stednavne: Nominatim (max 1 opslag pr. sekund)
- Biblioteker: Leaflet og flatpickr
