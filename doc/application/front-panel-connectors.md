# Recommended front panel connectors

> [!note]
> This section is WIP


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

The exact pin assignment for each connector type is TBD.

The following connectors are RECOMMENDED:

|Use                                              |Connector                                                                |
|-------------------------------------------------|-------------------------------------------------------------------------|
|Permanent installation by trained personnel      |Pluggable terminal block, keyed, with locking (screw flange)             |
|Use by untrained personnel                       |M12 A-coded 4 pin, M12 T-coded 4 pin or LEMO 1B 4 pin                    |


### Mains AC power

Mains AC power inputs (``230 V AC``) use connectors with a ``PE`` contact. The ``PE`` conductor is handled as
described in the [grounding concept](../electrical/grounding.md) section.

The following connectors are RECOMMENDED:

|Use                                              |Connector                                                                |
|-------------------------------------------------|-------------------------------------------------------------------------|
|Permanent installation by trained personnel      |Pluggable terminal block, keyed, with locking (screw flange)             |
|Use by untrained personnel                       |M12 S-coded                                                              |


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


## Diagnostic connections

A diagnostic connector gives access to a plug-in unit for development, servicing and diagnostics. It carries:

- a USB connection
- a serial console
- a low power input, allowing the unit to be powered when it is pulled out from the subrack, e.g. in a lab

The following connectors are RECOMMENDED:

|Connector                     |Contacts on the unit side |
|------------------------------|--------------------------|
|Hirose HR30, 6 pin            |male                      |
|LEMO 0B, 7 pin                |female                    |

The pin assignment, the serial console signal levels and the maximum current of the power input are TBD.

The low power input MUST NOT feed any power into the backplane power buses when the unit is inserted in the
subrack, e.g. by using a diode or an ideal diode between the input and the unit's power rails.

The diagnostic connector is intended for a temporary connection during development and servicing. Its USB
connection and serial console are therefore not required to be galvanically isolated. The connector MUST
follow the [grounding concept](../electrical/grounding.md), i.e. its shell MUST NOT bridge ``GND`` to ``CH``.
