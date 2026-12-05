# Aritech ATS1000A-IP met Home Assistant

Deze wiki beschrijft het protocol zoals de integratie het gebruikt in **v1.0.0**. De centrale heeft twee onafhankelijke verbindingen. Voor bediening opent Home Assistant een ATS-IP-sessie naar de centrale. Voor doormelding opent de centrale zelf een verbinding naar de lokale particuliere alarmcentrale (PAC) in Home Assistant.

| Verbinding | Initiatiefnemer → ontvanger | Wat levert zij op? |
| --- | --- | --- |
| ATS-IP over TCP | Home Assistant → ATS1000A-IP | Identiteit, namen, rechten, gebieds- en zonestatus en bediening met de pincode van een paneelgebruiker. Standaardpoort van de driver is 32000. |
| SIA+ via Osborne-Hoffman (OH) over TCP | Centrale → Home Assistant | Schakelmeldingen, alarmen, namen in de berichttekst en periodieke online-tests. De luisterpoort is instelbaar. |

Een geslaagde online-test kan dus samengaan met een gesloten bedieningssessie. Ook kan HA de centrale rechtstreeks uitlezen terwijl er geen online-test bij de PAC binnenkomt.

## Leesroute

1. **[ATS-IP-transport en sessies](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/ATS%E2%80%90IP%E2%80%90transport)** beschrijft een frame op de lijn, de checksum, identificatie en de levensduur van een aangemelde sessie.
2. **[Gebieden en zones](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/Gebieden%E2%80%90en%E2%80%90zones)** beschrijft hoe HA objecten ontdekt, bevoegdheden controleert en statusbits naar entiteiten vertaalt.
3. **[Alarmbediening](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/Alarmbediening)** volgt één gebruikersopdracht vanaf de pincode tot de teruggelezen stand, inclusief uitlooptijd en onzekere uitkomst.
4. **[SIA+ en de PAC](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/SIA%E2%80%90Plus%E2%80%90en%E2%80%90PAC)** beschrijft de OH-ontvanger, SIA-codes, namen, gebiedstoewijzing en de online-indicator.

## Voor wie de driver onderhoudt

De pagina’s documenteren de geïmplementeerde functies voor de ATS1000A-IP. De broncode bij de tag is het referentiepunt voor veldposities en foutafhandeling. De framingtests gebruiken vaste testvectoren. De sessietests bootsen een centrale na op loopback. De HA-tests controleren onder meer herhaald bedienen na een fout en de verwerking van PAC-berichten.

[Broncode v1.0.0](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0) · [Tests v1.0.0](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0/tests)
