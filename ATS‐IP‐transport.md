**English** · [Nederlands](#nederlands)

# ATS-IP transport and sessions

Home Assistant connects as a TCP client to the configured panel address. During setup, the driver requests identification and shows the model and firmware before asking for the 24-digit panel key and four-digit PIN.

## Framing

TCP delivers a byte stream. One read may contain part of a frame or span several frames. The driver buffers incomplete frames between reads and queues complete frames in order.

| Element | ATS-IP representation |
| --- | --- |
| Boundary | A `C0` byte opens or closes a frame. Consecutive boundaries produce no empty messages. |
| Payload byte `C0` | Encoded as `DB DC` on the wire. |
| Payload byte `DB` | Encoded as `DB DD` on the wire. |
| Integrity | CRC-16/MODBUS over plaintext, initial value `FFFF`, reflected polynomial `A001`. The high byte precedes the low byte. |
| Maximum content | 65,536 bytes after unescaping, excluding frame boundaries. |

The sender appends the CRC, encrypts when required by the session phase and then frames the result. The receiver reverses these steps. For the ASCII test string `123456789`, the CRC is `4B37`, so a Modbus CRC implementation should produce wire-order bytes `4B 37` before encryption.

Missing opening boundaries, invalid escapes, oversized frames and CRC mismatches are protocol errors. An empty TCP read indicates peer closure. Each protocol exchange times out after six seconds.

## Identification and login

| Phase | Driver behaviour |
| --- | --- |
| Identity | Read panel name, model, firmware and serial number. Expect ATS1000A-IP. The twelve hexadecimal serial digits identify the same panel at later logins. |
| Key negotiation | Request the description twice during login. Convert the 24 digits to the panel’s key format. Both endpoints contribute to the temporary session key. |
| Encrypted frames | AES-CTR uses an eight-byte nonce from the frame, the six-byte serial number and two zero bytes as the initial counter. Encryption covers the CRC. |
| Panel user | The panel processes the PIN in the session. In v1.0.0, Home Assistant stores the panel key and uses the PIN only for login. |
| Replies | Match the response type to the request. Panel errors include a numeric ATS code. The client can answer an intermediate panel request while waiting for the original reply. |

## Session lifetime in v1.0.0

After successful setup or control, Home Assistant keeps the TCP session available for status reads. Each new alarm action opens a fresh session with the supplied PIN and checks the panel serial number. After Home Assistant restarts, the session resumes only when a user logs in again. The independent receiver can still accept events.

[framing.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/framing.py) · [protocol.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/protocol.py) · [test_driver.py](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_driver.py)

---

## Nederlands

# ATS-IP-transport en sessies

Home Assistant verbindt als TCP-client met het expliciet ingestelde paneeladres. Bij het configureren vraagt de driver eerst de identiteit op. De gebruiker ziet model en firmware voordat hij de 24-cijferige paneelsleutel en de viercijferige pincode opgeeft.

## Eén bericht op de lijn

TCP levert een stroom bytes. Eén leesoperatie kan een gedeelte van een frame bevatten of het einde van het ene frame en het begin van het volgende. De driver bewaart onvolledige frames tussen leesoperaties en zet complete frames op volgorde klaar.

| Onderdeel | Weergave in ATS-IP |
| --- | --- |
| Framegrens | Een byte `C0` opent of sluit een frame. Opeenvolgende grenzen leveren geen leeg bericht op. |
| Byte `C0` in de inhoud | Op de lijn als `DB DC`. |
| Byte `DB` in de inhoud | Op de lijn als `DB DD`. |
| Integriteit | CRC-16/MODBUS over de onversleutelde payload, beginwaarde `FFFF`, gereflecteerd polynoom `A001`. De twee checksumbytes staan in de volgorde hoog, laag. |
| Maximale frame-inhoud | 65.536 bytes na het terugvertalen van escapes, exclusief framegrenzen. |

Bij verzenden voegt de driver eerst de CRC toe, versleutelt het bericht zodra de sessiefase dat vereist en past daarna de framing toe. Bij ontvangst is de volgorde omgekeerd. Voor de ASCII-testreeks `123456789` is de CRC `4B37` en volgen dus de bytes `4B 37`. Dat is een bruikbare controle bij een implementatie met een bestaande Modbus-CRC-bibliotheek.

Een ontbrekende openingsgrens, ongeldige escape, te groot frame of afwijkende CRC is een protocolfout. Een lege TCP-read betekent dat de peer de verbinding heeft gesloten. De time-out voor één protocoluitwisseling is zes seconden.

## Identificatie en aanmelden

| Fase | Wat de driver controleert of doet |
| --- | --- |
| Identiteit | Leest paneelnaam, model, firmware en serienummer. Het verwachte model is ATS1000A-IP. Het serienummer bestaat uit twaalf hextekens en identificeert de centrale ook bij een latere aanmelding. |
| Sleutelonderhandeling | Tijdens het aanmelden vraagt de driver de beschrijving tweemaal op. Hij zet de 24 cijfers om naar het sleutelmateriaal dat het paneel verwacht. Beide uiteinden leveren vervolgens materiaal voor de tijdelijke sessiesleutel. |
| Versleutelde frames | De driver gebruikt AES in CTR-modus. De teller begint met een nonce van acht bytes uit het frame, gevolgd door het serienummer van zes bytes en twee nulbytes. De CRC zit binnen het versleutelde deel. |
| Paneelgebruiker | De centrale verwerkt de pincode in de aangemelde sessie. De integratie bewaart de paneelsleutel in de HA-configuratie. De pincode wordt uitsluitend voor de aanmelding gebruikt. |
| Antwoorden | De client vergelijkt het antwoordtype met het type dat bij het verzoek hoort. Een paneelfout bevat een numerieke ATS-foutcode. De driver kan een tussentijds paneelverzoek beantwoorden terwijl hij op het oorspronkelijke antwoord wacht. |

## Welke verbinding blijft open?

Na een succesvolle configuratie of bediening houdt HA de TCP-sessie beschikbaar voor statusuitlezing. Een nieuwe alarmactie opent een nieuwe sessie met de dan ingevoerde pincode en vergelijkt het serienummer met de geconfigureerde centrale. Een HA-herstart herstelt de aangemelde sessie pas wanneer een gebruiker zich opnieuw aanmeldt. De afzonderlijke PAC kan in die tijd wel meldingen aannemen.

[Framing en CRC](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/framing.py) · [Protocolclient](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/custom_components/aritech_ats1000aip/protocol.py) · [Framingtests](https://github.com/RPJacobs/ha-aritech-ats1000aip/blob/v1.0.0/tests/test_driver.py)
