**English** · [Nederlands](#nederlands)

# SIA+ via Osborne-Hoffman to the local receiver

The optional receiver (PAC) runs in Home Assistant. The panel initiates a TCP connection to the configured receiver port. SIA+ includes readable names when supplied by the panel. The OH receiver runs independently of the ATS-IP control session.

## Connection and acknowledgement

1. Choose **Configure** and match the panel’s port, SIA account and online test interval. The receiver checks the source address against the configured panel address. When migrating, first disable the previous receiver on that port. If the port is busy, the receiver retries after 30 seconds.
2. The bundled Osborne-Hoffman receiver reads and decrypts incoming messages over TCP, identifies the message type and checks the configured account, including for online tests. The ATS-IP key and user PIN serve the separate control channel.
3. The receiver sends the corresponding protocol reply. Only accepted messages with a positive acknowledgement enter Home Assistant processing. The acknowledgement confirms receiver acceptance.
4. The integration processes the event, updates entities and publishes `sia_event_<port>_<account>`. Existing automations can continue listening to that name.

## Fields

| Field | Meaning |
| --- | --- |
| `code`, `description` | SIA code and description from the bundled table. Informational events may leave alarm state unchanged. |
| `sequence`, `reference` | Sequence number and event reference when present. |
| `panel_timestamp`, `received_at` | Panel time and Home Assistant receipt time. Receipt time is recorded in UTC. |
| `area`, `area_source` | Prefer `ri`, then `partition`. An explicit default area can supply a missing value with source `configured`. |
| `message`, `names` | Original text and non-empty single-quoted names in transmission order. The list can be empty. |
| Home Assistant event | Includes `code`, `account`, `sequence`, `ri`, `partition`, `message`, `timestamp`, `sia_code` and optional `extended_data`. Derived `names` and `area_source` appear in sensor attributes. |

For example, code `OP` with area 2 and text `006*'Voorbeeld'NM` reports **Disarmed** for area 2 with the name **Voorbeeld**. The number in the text does not select the area. A report without an area or configured default remains in the general overview.

## Event handling in v1.0.0

| SIA codes | Effect |
| --- | --- |
| `RP` | Record test receipt, set the receiver online and restart the timer. Keep the last substantive report. |
| `CL CA CB CP CQ CS` | Armed. Possible fallback to `armed_away`. |
| `CG CF NE NF` | Partially armed. These codes cannot distinguish part arm 1 from 2, so they supply no specific Home Assistant alarm state. |
| `NL` | Night mode. Fallback to `armed_night`. |
| `OP OA OB OG OQ OR OS NP NO` | Disarmed. Fallback to `disarmed`. |
| `BA PA JA TA` | Set the area fallback to `triggered`. |
| `BR PR TR` | Clear the area alarm fallback without inferring an armed or disarmed state. |
| `AT / AR` | Panel mains power lost / restored. |
| `GA FA KA / GH FH FR KH` | Smoke or fire indication active / restored for the assigned area. |
| `WA / WH` | Water indication active / restored for the assigned area. |

## Online status and priority

Only an accepted `RP` sets the receiver online. The timeout in seconds equals the configured interval in minutes × 60 plus 30. A one-minute interval means offline after 90 seconds without a test. Other messages leave the deadline unchanged. Recovery requires a fresh `RP`.

An unambiguous direct area reading takes priority. Otherwise Home Assistant may use an explicit area state from the receiver while it is online. A timeout invalidates current fallback states but retains the last arm or disarm report and timestamp as history. A new test alone cannot restore an old area state.

The latest message sensor shows the most recent substantive event. Each area’s arm or disarm sensor retains only its most recent switching report. Check the alarm entity for current state and the timestamped receiver sensor for the last message sent by the panel.

[pac.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/pac.py) · [_pysia](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0/custom_components/aritech_ats1000aip/_pysia) · [test_pac.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_pac.py)

---

## Nederlands

# SIA+ via Osborne-Hoffman naar de PAC

De optionele PAC is een lokale ontvanger in Home Assistant. De Aritech-centrale maakt zelf de TCP-verbinding naar de ingestelde PAC-poort. SIA+ voegt leesbare namen toe aan gebeurtenissen. Die tekst hangt af van wat het paneel meestuurt. De OH-ontvanger draait onafhankelijk van de ATS-IP-sessie voor bediening.

## Verbinding en bevestiging

1. Kies **Configureren** bij de integratie en stel poort, SIA-account en online-testinterval in overeenkomstig het paneel. De ontvanger koppelt het bronadres van een verbinding aan het geconfigureerde paneeladres. Bij migratie moet de vorige ontvanger op dezelfde poort eerst worden uitgeschakeld. Bij een bezette poort probeert de PAC na 30 seconden opnieuw te luisteren.
2. De meegeleverde OH-ontvanger verzorgt de Osborne-Hoffman-uitwisseling over TCP. Hij leest en ontsleutelt het binnenkomende bericht, herkent het berichttype en zoekt het geconfigureerde account op. Ook voor OH-online-tests wordt het account gecontroleerd. De ATS-IP-paneelsleutel en gebruikerspincode hebben een eigen functie op het bedieningskanaal.
3. De ontvanger stuurt het bijbehorende protocolantwoord. Alleen een geaccepteerd bericht met een positieve ontvangstbevestiging gaat door naar de HA-verwerking. Die bevestiging zegt dat de PAC het bericht heeft geaccepteerd.
4. De integratie verwerkt de gebeurtenis, werkt de betrokken entiteiten bij en publiceert een HA-event met de naam `sia_event_<poort>_<account>`. Bestaande automations die naar dit event luisteren, kunnen op dezelfde naam blijven werken.

## Wat de velden betekenen

| Veld | Interpretatie in de integratie |
| --- | --- |
| `code`, `description` | SIA-gebeurteniscode en de omschrijving uit de meegeleverde codetabel. Een ondersteunde gebeurtenis kan informatief zijn zonder de alarmstand te veranderen. |
| `sequence`, `reference` | Volgnummer en gebeurtenisreferentie uit het ontvangen bericht, voor zover aanwezig. |
| `panel_timestamp`, `received_at` | Tijd uit het paneelbericht en tijd van ontvangst in HA. De ontvangertijd wordt in UTC vastgelegd. |
| `area`, `area_source` | Gebiedsnummer uit `ri`, anders uit `partition`. Bij ontbreken kan een expliciet ingesteld standaardgebied worden gebruikt. De herkomst is dan `configured`. |
| `message`, `names` | De oorspronkelijke berichttekst en de niet-lege namen tussen enkele aanhalingstekens, in de aangeleverde volgorde. Zonder tekst kan de lijst leeg zijn. |
| HA-event | Bevat onder meer `code`, `account`, `sequence`, `ri`, `partition`, `message`, `timestamp`, `sia_code` en eventueel `extended_data`. De afgeleide `names` en `area_source` staan in de sensorattributen. |

Een fictieve melding met code `OP`, gebied 2 en de tekst `006*'Voorbeeld'NM` levert voor gebied 2 de schakelmelding **Uitgeschakeld** en de naam **Voorbeeld** op. Het getal in de tekst bepaalt het gebied niet. Zonder gebiedsnummer of ingesteld standaardgebied blijft de melding wel in het algemene overzicht beschikbaar.

## Welke meldingen veranderen welke entiteit?

| SIA-code | Verwerking in v1.0.0 |
| --- | --- |
| `RP` | Registreert de ontvangsttijd van de online-test, zet **PAC online** aan en start de bewakingstimer opnieuw. De laatste inhoudelijke melding blijft zichtbaar. |
| `CL CA CB CP CQ CS` | Schakelmelding **Ingeschakeld**. Kan als terugvalstand `armed_away` opleveren. |
| `CG CF NE NF` | **Deels ingeschakeld**. Deze codes maken geen onderscheid tussen deelschakeling 1 en 2. De PAC levert daarvoor geen specifieke HA-alarmstand. |
| `NL` | **Nachtstand**, met terugvalstand `armed_night`. |
| `OP OA OB OG OQ OR OS NP NO` | **Uitgeschakeld**, met terugvalstand `disarmed`. |
| `BA PA JA TA` | Zet de PAC-terugvalstand voor het betreffende gebied op `triggered`. |
| `BR PR TR` | Wist de alarmterugvalstand voor het betreffende gebied. Het systeem leidt daar geen nieuwe in- of uitgeschakelde stand uit af. |
| `AT / AR` | Netspanning afwezig / hersteld, op paneelniveau. |
| `GA FA KA / GH FH FR KH` | Rook-/brandindicatie actief / hersteld voor het toegewezen gebied. |
| `WA / WH` | Waterindicatie actief / hersteld voor het toegewezen gebied. |

## Onlinebewaking en voorrang

Alleen een geaccepteerde `RP` zet de online-indicator op **Verbonden**. De wachttijd bedraagt het ingestelde testinterval in minuten × 60, plus 30 seconden. Bij een interval van één minuut wordt de PAC na 90 seconden zonder test **Offline**. Andere berichten verschuiven die deadline niet. Na een onderbreking is een nieuwe `RP` nodig om weer online te komen.

Een eenduidige directe gebiedsstatus heeft voorrang. Ontbreekt die, dan kan HA een expliciete gebiedsstand uit de PAC gebruiken zolang de PAC online is. Bij een time-out vervallen deze actuele terugvalstanden. De laatst ontvangen schakelmelding en het tijdstip blijven als historie zichtbaar. Een nieuwe online-test alleen herstelt geen oude gebiedsstand.

**PAC laatste melding** toont de laatste inhoudelijke gebeurtenis. **PAC schakelmelding gebied N** bewaart alleen de laatste schakelmelding voor dat gebied. Wie wil weten of het huis *nu* op scherp staat, leest de alarm-entiteit. Wie wil weten welk bericht het paneel heeft verstuurd, leest de PAC-sensor met het ontvangsttijdstip.

[PAC en codemapping](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/pac.py) · [Meegeleverde OH-ontvanger](https://github.com/RPJacobs/ha-aritech-ats1000aip/tree/v1.0.0/custom_components/aritech_ats1000aip/_pysia) · [PAC-tests](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_pac.py)
