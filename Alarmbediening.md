**English** · [Nederlands](#nederlands)

# Arming, disarming and confirmation

Each area supports **Away** (full arm), **Home** (part arm 1), **Night** (part arm 2) and **Disarm**. Each action requires a four-digit PIN. The panel determines the user’s permissions for the area.

## A single action in v1.0.0

| Step | Behaviour |
| --- | --- |
| 1. Login | Home Assistant validates PIN format, closes the previous control session and opens a new connection. The serial number must match. |
| 2. Refresh names | The client reads current area names. Login or read failures at this point prevent transmission of the alarm command. |
| 3. Authorisation | The client reads current area permissions and requests a temporary control context for this action and area. |
| 4. Command | The driver sends the action once in that context. For arming, it checks the returned control status or requests it separately. On completion it tries to close the context and keeps the TCP session available for reads. |
| 5. Confirmation | Home Assistant reads areas and zones again. For arming it accepts the requested final state or `arming`. For disarming it expects `disarmed`. |

Home Assistant serialises control and periodic reads per panel. Concurrent Home Assistant requests cannot interleave session messages. Physical controls and other apps can still change panel state.

## Exit delay

When the panel reports an exit delay, Home Assistant displays **Arming** until it reads the final full or partial state. In v1.0.0, disarming during exit delay requires entering the PIN again. Home Assistant sends the arm command immediately without adding its own delay.

## Delayed confirmation

A protocol acknowledgement, a direct area reading and a SIA report are separate observations. The receiver can also report actions initiated outside Home Assistant. Successful programming alone does not establish an alarm state change.

After cancelling an exit delay, the first read may still show `arming` and the next `disarmed`. In v1.0.0, a notification can appear shortly before the panel reaches the requested state. Check the latest area state and timestamp before repeating an action. A subsequent confirmed Home Assistant action for that area clears the notification.

If no reply arrives, the integration never automatically resends the command. After a lost session, the alarm entity remains available for a new attempt with a PIN. The receiver’s online indicator separately tracks incoming online tests.

[coordinator.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/coordinator.py) · [alarm_control_panel.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/alarm_control_panel.py) · [test_session.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_session.py)

---

## Nederlands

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
