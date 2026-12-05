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
