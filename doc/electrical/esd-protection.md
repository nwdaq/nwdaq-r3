# ESD and transient protection

All connectors of the platform are exposed to electrostatic discharge (ESD). Front panel connectors are touched by
users and connected to field cables during operation. Backplane connectors of plug-in units are exposed whenever a
unit is handled out of the subrack or hot-plugged, often outside an ESD protected area. Every signal and power pin
of every connector MUST therefore be protected against ESD, regardless of the protection built into the connected
components.

ESD immunity is tested at the system level according to IEC 61000-4-2. Component level ratings (e.g. the human body
model, HBM) are not sufficient, they only cover handling during manufacturing.


## Protection levels

The following minimum ESD immunity levels according to IEC 61000-4-2 MUST be met:

|Connector                                                  |Contact discharge |Air discharge |
|-----------------------------------------------------------|------------------|--------------|
|Plug-in unit front panel connectors                        |``±8 kV``         |``±15 kV``    |
|Purpose-specific backplane connectors (debug, USB, etc.)   |``±8 kV``         |``±15 kV``    |
|Plug-in unit backplane connectors (``JM0`` to ``JM7``)     |``±8 kV``         |not applicable |

/// table-caption
Minimum ESD immunity levels according to IEC 61000-4-2
///

The unit MUST continue normal operation after the discharge without any damage or permanent loss of function. A
temporary loss of function which recovers by itself is acceptable (performance criterion B).

A bus transceiver or PHY with built-in ESD protection MAY be used without external protection only if it is rated
for the required level according to IEC 61000-4-2.


## Surge and fast transients

Front panel ports connected to cables longer than ``30 m`` or leaving the building MUST additionally be protected
against electrical fast transients according to IEC 61000-4-4 and surges according to IEC 61000-4-5, at the levels
required by IEC 61000-6-2 for industrial environments.


## Implementation

The protection components MUST be placed as close to the connector as possible, before any other component on the
signal path. The discharge current MUST be returned along a short, low inductance path:

- at front panel connectors, the discharge SHOULD be returned to ``CH``, so that it does not flow through ``GND``
  and the circuits of the plug-in unit (see [grounding concept](grounding.md))
- at backplane connectors, the discharge is returned to ``GND`` of the plug-in unit

Protection components on high speed signals (e.g. USB, ``100Base-T1/1000Base-T1``, ``JM2`` lanes) MUST have a
capacitance low enough not to degrade the signal. Their working voltage MUST NOT be lower than the maximum signal
voltage, so that they do not conduct during normal operation.
