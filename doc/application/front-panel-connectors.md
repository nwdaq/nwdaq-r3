# Front panel connectors

This section defines the connectors used on plug-in unit front panels for common use cases. The aim is to make the
wiring compatible between plug-in units from different vendors, so that cables and field wiring can be reused
without modifications.

The connectors listed in the subsequent sections MUST be used for their described use, unless none of them is able
to meet the specification required by the implementer. If the use case is not among those defined in this section,
the implementer is free to select the connector.


## Power connections

This subsection covers field wireable power inputs and outputs on plug-in unit front panels, such as the input of
a power supply unit or the output of a unit powering external equipment.

The connector type depends on who connects the wiring:

- **Permanent installations by trained personnel.** The wiring is done once, during the installation, by personnel
  aware of the hazards. Connectors optimized for wiring in the field are used.
- **Use by untrained personnel.** The connections are made and broken by the user during normal use. Connectors
  which can be mated safely without any tools or knowledge are used.


### Low voltage DC power

All low voltage DC power inputs and outputs SHOULD use the ``VBUS_HP`` voltage levels, including the
``power-availability`` levels (see [backplane connections](../electrical/backplane-connections.md)), and the
``nwdaq-pbus`` power resource communication bus. This allows connecting power sources and sinks to each other
directly and extending the power bus beyond a single subrack. Such a connection uses 4 pins:

|Pin            |Description                            |
|---------------|---------------------------------------|
|``VBUS_HP``    |Power, ``VBUS_HP`` voltage levels      |
|``GND``        |Power return                           |
|``nwdaq-pbus`` |Power resource communication bus       |
|``PE``         |Protective earth                       |

/// table-caption
Low voltage DC power connection pins
///

The exact pin assignment for each connector type is TBD.

The following connectors are defined:

|Use                                              |Connector                                                                |
|-------------------------------------------------|-------------------------------------------------------------------------|
|Permanent installation by trained personnel      |Pluggable terminal block, keyed, with locking (screw flange)             |
|Use by untrained personnel                       |M12 A-coded 4 pin, M12 T-coded 4 pin or LEMO 1B 4 pin                    |

/// table-caption
Low voltage DC power connectors
///


### Mains AC power

Mains AC power inputs (``230 V AC``) use connectors with a ``PE`` contact. The ``PE`` conductor is handled as
described in the [grounding concept](../electrical/grounding.md) section.

The following connectors are defined:

|Use                                              |Connector                                                                |
|-------------------------------------------------|-------------------------------------------------------------------------|
|Permanent installation by trained personnel      |Pluggable terminal block, keyed, with locking (screw flange)             |
|Use by untrained personnel                       |M12 S-coded                                                              |

/// table-caption
Mains AC power connectors
///


### USB-C

USB-C MAY be used as a power input for lab use and for charging battery packs only. It does not follow the
``VBUS_HP`` voltage levels and it does not carry the ``nwdaq-pbus`` bus, therefore it MUST NOT be used as a power
input or output in field installations.


### Common requirements

- The voltage and current ratings of the connector MUST NOT be lower than the maximum voltage and current of the
  connection.
- Keyed connectors MUST be used, so that a connector cannot be mated in a wrong orientation or with a connector of
  a different connection type.
- A power output MUST use a connector with female contacts on the unit side, so that no live contacts are exposed
  when the connector is unmated.


## Coaxial connections

This subsection covers coaxial RF connections on plug-in unit front panels, such as antenna connections of radio
units and coaxial measurement inputs.


### Radio communication

All coaxial connections of radio communication units MUST use FAKRA SMB connectors (ISO 20860, DIN 72594-1, USCAR-18)
with the coding defined below. This applies, but is not limited to, the following radio services:

- sub-1 GHz radios in the VHF and UHF bands, e.g. license-exempt ISM and SRD bands, telemetry and voice radios
- GNSS receivers and satellite correction service receivers (e.g. L6 band)
- cellular radios (e.g. LTE, LTE-M, NB-IoT, 5G NR)
- 2.4 GHz radios, e.g. wireless LAN, personal area networks and low-power mesh networks
- 5 GHz radios, e.g. wireless LAN and point-to-point links

FAKRA SMB is selected for the following reasons:

- **Keying.** The plastic housing carries a mechanical code. A plug can be mated only with a jack of the same
  code, preventing an antenna from being connected to a wrong radio, e.g. a cellular transmitter to a GNSS
  antenna.
- **Locking.** The housing has a snap-in latch, which holds the connection securely under vibration and gives
  a positive feedback when mated. No tools are needed to connect or disconnect it.
- **Color coding.** Each code has an assigned color of the housing, making the connection easy to identify
  visually, both on the front panel and on the cable.

Moreover, FAKRA SMB connectors and cable assemblies are inexpensive and widely available as they are used in
automotive applications, including right angle PCB jacks, bulkhead variants and antenna cable assemblies.

The following codes MUST be used:

|Use                                                    |Code |Coding |Color         |RAL      |
|-------------------------------------------------------|-----|-------|--------------|---------|
|Sub-1 GHz radio (VHF, UHF)                             |A    |![FAKRA code A](../assets/figures/fakra-a.svg)|black         |9005     |
|Sub-1 GHz radio with a DC supply on the antenna port   |B    |![FAKRA code B](../assets/figures/fakra-b.svg)|white         |9001     |
|GNSS                                                   |C    |![FAKRA code C](../assets/figures/fakra-c.svg)|signal blue   |5005     |
|Alternative GNSS or satellite input (e.g. L6 band)     |H    |![FAKRA code H](../assets/figures/fakra-h.svg)|heather violet|4003     |
|Cellular radio                                         |D    |![FAKRA code D](../assets/figures/fakra-d.svg)|claret violet |4004     |
|Wireless LAN, 2.4 GHz or dual-band 2.4 GHz and 5 GHz   |I    |![FAKRA code I](../assets/figures/fakra-i.svg)|beige         |1001     |
|5 GHz radio                                            |L    |![FAKRA code L](../assets/figures/fakra-l.svg)|carmine red   |3002     |
|Other 2.4 GHz radio (personal area network, mesh)      |G    |![FAKRA code G](../assets/figures/fakra-g.svg)|blue grey     |7031     |
|Coaxial measurement input (see below)                  |M    |![FAKRA code M](../assets/figures/fakra-m.svg)|pastel orange |2003     |
|Unknown use or frequency, video (see below)            |Z    |![FAKRA code Z](../assets/figures/fakra-z.svg)|water blue    |5021     |

/// table-caption
FAKRA SMB code assignment
///

All antenna ports of a single radio (e.g. diversity or MIMO antennas) use the same code. A port shared by several
radios (e.g. a combined wireless LAN and personal area network radio) uses the code of the wireless LAN radio.
A radio for a service not listed in the table MAY use any other code, except code ``Z``.

Code ``Z`` (water blue, neutral) mates with plugs of any code, therefore it defeats the keying. It MUST NOT be
used on the unit side, except for the following cases, where it MAY be used:

- **The port use or frequency is not known beforehand.** E.g. an antenna port of a user changeable radio module
  (mini PCIe or M.2), where the radio service depends on the module fitted. The intended use of the port SHOULD
  be marked on the front panel or on the module.
- **Video applications.** Coaxial video connections (e.g. analog or HD-over-coax cameras) commonly use code
  ``Z`` in practice, therefore it is allowed for compatibility with existing equipment and cable assemblies.

A DC supply for an active antenna (e.g. a GNSS antenna) MAY be provided on the center conductor. It MUST be
current limited and short-circuit protected.


### Measurement inputs

Coaxial measurement inputs (e.g. oscilloscope, counter, spectrum analyzer or analog inputs) SHOULD use FAKRA SMB
connectors, code ``M``.

If a measurement input is connected and disconnected frequently during normal use, e.g. to laboratory equipment,
BNC or TNC connectors MAY be used instead. TNC is preferred where the connection is exposed to vibration, as its
threaded coupling does not loosen.

BNC and TNC connectors are allowed for measurement inputs only. They MUST NOT be used for radio communication
connections, which always use FAKRA SMB as described above.


### Common requirements

- The connector shell MUST follow the [grounding concept](../electrical/grounding.md), i.e. it MUST NOT bridge
  ``GND`` to ``CH``.
- The characteristic impedance of the connector MUST be 50 Ω. 75 Ω variants (e.g. 75 Ω BNC) MUST NOT be used.


## Diagnostic connections

A diagnostic connector gives access to a plug-in unit for development, servicing and diagnostics. It carries:

- a USB connection
- a serial console
- a low power input, allowing the unit to be powered when it is pulled out from the subrack, e.g. in a lab

The following connectors are defined:

|Connector                     |Contacts on the unit side |
|------------------------------|--------------------------|
|Hirose HR30, 6 pin            |male                      |
|LEMO 0B, 7 pin                |female                    |

/// table-caption
Diagnostic connectors
///

The pin assignment, the serial console signal levels and the maximum current of the power input are TBD.

The low power input MUST NOT feed any power into the backplane power buses when the unit is inserted in the
subrack, e.g. by using a diode or an ideal diode between the input and the unit's power rails.

The diagnostic connector is intended for a temporary connection during development and servicing. Its USB
connection and serial console are therefore not required to be galvanically isolated. The connector MUST
follow the [grounding concept](../electrical/grounding.md), i.e. its shell MUST NOT bridge ``GND`` to ``CH``.
