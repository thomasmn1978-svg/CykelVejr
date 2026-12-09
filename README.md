# CykelVejr – rutevejr for cykelryttere

En enkelt HTML-side, der viser vejrudsigten langs en GPX-rute på de tidspunkter, du forventes at passere hvert punkt.

## Funktioner

- **Upload eller træk en GPX-fil** ind på kortet (både `<trk>`-spor og `<rte>`-ruter understøttes).
- **Starttid og gennemsnitsfart** bestemmer passagetiden for hvert vejrpunkt og forventet ankomst.
- **Vejr pr. punkt** fra MET/YR: temperatur, nedbør med sandsynlighed, vind, vindstød og vindretning.
- **Modvind / medvind / sidevind** beregnet ud fra kørselsretningen på ruten ved hvert punkt, inkl. hvor stor en del af vinden der rammer dig forfra, bagfra eller fra siden.
- **Vejroversigt** for hele turen med temperaturspænd, mest nedbør, kraftigste vindstød, hårdeste modvindspunkt og forslag til påklædning.
- **Auto-punkter** tilføjer vejrpunkter med jævne mellemrum langs ruten med ét klik.
- **Ruteinfo**: distance, køretid, forventet ankomst og højdemeter (hvis GPX-filen har højdedata).
- **Huskes til næste gang**: seneste rute, egne punkter og fart gemmes lokalt i browseren.
- Klik på et vejrpunkt i listen for at finde det på kortet.

## Brug

Åbn `index.html` i en browser – der kræves ingen build eller server.

## Datakilder

- Vejr: [MET Norway Locationforecast](https://api.met.no/) (YR)
- Kort og stednavne: [OpenStreetMap](https://www.openstreetmap.org/) og Nominatim (max 1 opslag pr. sekund)
- Biblioteker: Leaflet og flatpickr
