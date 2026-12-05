# Inschakelen, uitschakelen en bevestiging

Per gebied biedt de integratie de standaard Home Assistant-acties voor **Afwezig** (volledig inschakelen), **Thuis** (deelschakeling 1), **Nacht** (deelschakeling 2) en **Uitschakelen**. Voor elke actie is een viercijferige pincode nodig. Het paneel bepaalt wat deze gebruiker in dit gebied mag doen.

## Verloop van één actie

| Stap | Wat gebeurt er? |
| --- | --- |
| 1. Aanmelden | HA controleert het formaat van de ingevoerde pincode, sluit de vorige bedieningssessie en opent een nieuwe verbinding. Het serienummer moet overeenkomen. |
| 2. Namen bijwerken | De client vraagt de actuele gebiedsnamen op. Bij een aanmeld- of leesfout in deze fase wordt de alarmopdracht niet verzonden. |
| 3. Bevoegdheid | De client leest de actuele gebiedsrechten en vraagt het paneel een tijdelijke bedieningscontext te openen voor deze actie en dit gebied. |
| 4. Opdracht | In die context stuurt de driver de gekozen actie eenmaal. Voor inschakelen controleert hij de teruggegeven controlestatus of vraagt hij die apart op. Bij afronden probeert de driver de tijdelijke context te sluiten. De TCP-sessie blijft beschikbaar om te lezen. |
| 5. Teruglezen | HA leest gebieden en zones terug. Bij inschakelen accepteert de integratie zowel de gevraagde eindstand als `arming`. Bij uitschakelen is `disarmed` de verwachte stand. |

HA serialiseert bediening en periodiek uitlezen per centrale. Daardoor kunnen twee gelijktijdige HA-opdrachten geen berichten door elkaars sessie heen sturen. De centrale kan intussen wel van stand veranderen, bijvoorbeeld door bediening op het paneel of vanuit een andere app.

## Tijdens de uitlooptijd

Zodra de centrale de uitlooptijd meldt, verschijnt **Bezig met inschakelen**. Pas bij de betreffende eindstand toont HA volledig of gedeeltelijk ingeschakeld. Wie in v1.0.0 tijdens de uitlooptijd kiest voor **Uitschakelen**, geeft daarvoor opnieuw de pincode op. De inschakelopdracht wordt direct verstuurd. De integratie voegt geen eigen wachttijd toe.

## Als de bevestiging achterloopt

Een geaccepteerd protocolantwoord, een teruggelezen gebiedsstand en een SIA-schakelmelding zijn drie afzonderlijke waarnemingen. De ontvanger kan een schakelmelding ook krijgen als de bediening buiten HA plaatsvond. Een code voor een geslaagde programmeersessie bewijst op zichzelf geen wijziging van de alarmstand.

Een mogelijk verloop bij afbreken van de uitlooptijd is dat de eerste uitlezing nog `arming` geeft en de volgende `disarmed`. In v1.0.0 kan HA daarom al een melding onder **Meldingen** tonen terwijl de centrale de gevraagde eindstand kort daarna wel bereikt. Bekijk de nieuwste gebiedsstand en het tijdstip voordat je een actie herhaalt. Een latere bevestigde HA-actie voor hetzelfde gebied ruimt de melding op.

Bij een ontbrekend antwoord verstuurt de integratie de bedieningsopdracht nooit automatisch opnieuw. Bij een verbroken sessie blijft de alarm-entiteit bedienbaar voor een nieuwe poging met pincode. De PAC-online-indicator geeft afzonderlijk weer of online-tests binnenkomen.

[Coördinatie en foutafhandeling](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/coordinator.py) · [Alarm-entiteit](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/alarm_control_panel.py) · [Gesimuleerde paneelsessie](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_session.py)
