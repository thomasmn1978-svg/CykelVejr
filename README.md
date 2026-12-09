# CykelVejr – rutevejr for cykelryttere

En enkelt HTML-side, der viser vejrudsigten langs en GPX-rute på de tidspunkter, du forventes at passere hvert punkt.

Designet er bygget til både computer og smartphone: på mobil ligger alt i et ark nederst, som kan trækkes op og ned, og siden følger telefonens lyse eller mørke tema.

## Funktioner

- **Upload eller træk en GPX-fil** ind på kortet (både `<trk>`-spor og `<rte>`-ruter understøttes).
- **Starttid og gennemsnitsfart** bestemmer passagetiden for hvert vejrpunkt og forventet ankomst.
- **Vejr pr. punkt** fra MET/YR: temperatur, nedbør med sandsynlighed, vind, vindstød og vindretning.
- **Modvind / medvind / sidevind** beregnet ud fra kørselsretningen på ruten ved hvert punkt, inkl. hvor stor en del af vinden der rammer dig forfra, bagfra eller fra siden.
- **Vejroversigt** for hele turen med temperaturspænd, mest nedbør, kraftigste vindstød, hårdeste modvindspunkt og forslag til påklædning.
- **Vindfarvet rute** på kortet: rød for modvind, grøn for medvind, gul for sidevind – og hvor stor en andel af turens km hver type udgør.
- **Bedste starttid**: prøver alle hele timer de næste 48 timer og foreslår de tre starttider med mindst regn, modvind, kulde og mørke. Ét klik på "Vælg" bruger tiden.
- **Dagslys**: advarer hvis du starter før solopgang eller kommer i mål efter solnedgang.
- **Højdeprofil** med vejrpunkterne markeret. Klik på profilen for at tilføje et vejrpunkt.
- **Auto-punkter** tilføjer vejrpunkter med jævne mellemrum langs ruten med ét klik.
- **Ruteinfo**: distance, køretid, forventet ankomst og højdemeter (hvis GPX-filen har højdedata).
- **Huskes til næste gang**: seneste rute, egne punkter og fart gemmes lokalt i browseren.
- Klik på et vejrpunkt i listen for at finde det på kortet.

## Brug

Åbn `index.html` i en browser – der kræves ingen build eller server.

## Datakilder

- Vejr: [MET Norway Locationforecast](https://api.met.no/) (YR)
- Kort: [OpenStreetMap](https://www.openstreetmap.org/)-data med kortstil fra [CARTO](https://carto.com/attributions)
- Stednavne: Nominatim (max 1 opslag pr. sekund)
- Biblioteker: Leaflet og flatpickr
