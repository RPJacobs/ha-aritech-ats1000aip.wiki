# Gebieden, zones en statusbits

Een gebied is de eenheid die de centrale in- of uitschakelt. Een zone is een ingang die aan één of meer gebieden kan zijn toegewezen. De driver bouwt de inventaris op tijdens configuratie of herconfiguratie. Per bedienbaar gebied ontstaat een alarm-entiteit. Voor bijbehorende zones maakt HA binaire sensoren aan.

## Inventarisatie

1. De client vraagt voor het objecttype een geldigheidsmasker op. Bit 0 van de eerste byte hoort bij index 1. De overige bits en bytes lopen in dezelfde volgorde door.
2. De client leest de namen in blokken van 16 bytes per naam. Het antwoord bevat de index van het eerste object. De tekst eindigt bij de eerste nulbyte, met UTF-8-decodering en vervanging van ongeldige tekens.
3. Voor gebieden onderzoekt de driver indices 1–8. Voor zones zijn de ondersteunde reeksen 1–128 en 257–368. Op firmware die het geldigheidsmasker met een ondersteunde foutcode weigert, leest de client de beschikbare naamblokken. Een toegekend slot kan leeg zijn.
4. Per gebied vraagt de client het rechtenmasker op. Een gebied zonder deze rechten valt af. Bij zones leest hij vervolgens het lidmaatschapsmasker om de koppeling met de bevoegde gebieden te bepalen.
5. Als de driver zonekoppelingen heeft gevonden, behoudt hij de gekoppelde gebieden. Een overig slot met rechten neemt hij alleen mee als de actuele stand leesbaar is en afwijkt van ‘uitgeschakeld’. Zonder gevonden zonekoppelingen blijft de initiële lijst van bevoegde gebieden staan.

Het rechtenmasker gebruikt bit `0x01` voor volledig inschakelen, `0x02` voor deelschakelingen en `0x04` voor uitschakelen. HA gebruikt de inventaris voor de knoppen. De client vraagt de benodigde bevoegdheid opnieuw op vóór het sturen van een bedieningsopdracht.

## Status per gebied

De offset hieronder telt vanaf byte nul van de **ontsleutelde antwoordpayload**, zonder CRC of framegrenzen. Bij een gebiedsstatus controleert de driver eerst antwoordtype, minimale lengte en de geretourneerde objectindex.

| Betekenis | Byte | Masker | HA-stand |
| --- | ---: | --- | --- |
| Alarm actief | 5 | `0x08` | `triggered` |
| Uitlooptijd loopt | 12 | `0x04` | `arming` |
| Volledig ingeschakeld | 5 | `0x01` | `armed_away` |
| Deelschakeling 1 | 5 | `0x02` | `armed_home` |
| Deelschakeling 2 | 14 | `0x08` | `armed_night` |
| Uitgeschakeld | 5 | `0x04` | `disarmed` |

Een alarm heeft de hoogste prioriteit, de uitlooptijd de tweede. Daarna moet precies één eindstand zijn gezet. Bij nul of meerdere eindstanden geeft de directe lezing geen eenduidige stand. Als ‘uitgeschakeld’ en ‘uitlooptijd’ tegelijk actief zijn, toont de driver `arming`.

In een zonestatus is bit `0x01` van byte 5 de actuele activatiestatus. In het afzonderlijke configuratieantwoord voor een zone bevat byte 23 het gebiedslidmaatschap. Bit 0 hoort bij gebied 1. Het entiteitsattribuut `ats_area_numbers` bevat de gekoppelde gebiedsnummers.

## Naam, identiteit en verversing

De identiteit van een entiteit bestaat uit serienummer, objecttype en index. Bij elke alarmactie leest HA de gebiedsnamen opnieuw. Een naamswijziging op het paneel kan daardoor in HA verschijnen met behoud van entiteits-ID. Een zelf gekozen weergavenaam in HA heeft voorrang. Voor gewijzigde zonekoppelingen of nieuw toegevoegde objecten kun je de inventaris opnieuw laten inlezen via **Herconfigureren**.

Tijdens een actieve sessie plant HA periodiek een uitlezing om de 15 seconden. Een objectgebonden paneelfout laat alleen dat object zonder directe waarde. Als de verbinding wegvalt, sluit de driver de sessie. De alarm-entiteit kan dan onder voorwaarden terugvallen op een PAC-melding. De voorwaarden staan in [SIA+ en de PAC](https://github.com/RPJacobs/ha-aritech-ats1000aip/wiki/SIA%E2%80%90Plus%E2%80%90en%E2%80%90PAC).

[Inventaris en velddecodering](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/protocol.py) · [Prioriteit van statusbits](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/area.py)
