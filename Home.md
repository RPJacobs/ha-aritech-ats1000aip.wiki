**English** · [Nederlands](#nederlands)

# Aritech ATS1000A-IP with Home Assistant

This wiki describes the protocol implemented in **v1.0.0**. Home Assistant opens an ATS-IP session to control the panel. Independently, the panel connects to a local alarm receiver (PAC) in Home Assistant to report events.

| Connection | Initiator → receiver | Purpose |
| --- | --- | --- |
| ATS-IP over TCP | Home Assistant → ATS1000A-IP | Identity, names, permissions, area and zone status, and control using a panel user’s PIN. Default driver port 32000. |
| SIA+ via Osborne-Hoffman (OH) over TCP | Panel → Home Assistant | Arm and disarm reports, alarms, names embedded in messages and periodic online tests. The listening port is configurable. |

An online test can succeed while the control session is closed. Direct panel reads can also succeed while the receiver gets no online tests.

## Reading guide

1. [ATS-IP transport and sessions](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/ATS%E2%80%90IP%E2%80%90transport) covers framing, checksums, identification and session lifetime.
2. [Areas and zones](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/Gebieden%E2%80%90en%E2%80%90zones) explains discovery, permissions and how status bits map to entities.
3. [Alarm control](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/Alarmbediening) follows a command from PIN entry to state confirmation, including exit delays and uncertain outcomes.
4. [SIA+ and the local receiver](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/SIA%E2%80%90Plus%E2%80%90en%E2%80%90PAC) covers the OH receiver, event codes, names, area assignment and online status.

## Maintaining the driver

Use the tagged ATS1000A-IP source below for field offsets and error handling. Framing tests use fixed vectors. Session tests simulate a panel on loopback. Home Assistant tests cover subsequent actions after a failure and receiver message processing.

[v1.0.0](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0) · [tests](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0/tests)

---

## Nederlands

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
