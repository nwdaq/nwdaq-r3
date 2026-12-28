# Debug signal protection

The ``SWDIO``, ``SWCLK``, ``TX_SWO``, ``RX`` and ``NRST`` debug signals on the ``JM0`` connector (see
[backplane connector pinouts](../electrical/backplane-pinouts.md)) are usually connected directly to the pins of the
plug-in unit microcontroller. The ``ID`` signal is usually driven from a microcontroller GPIO through a MOSFET.
All these signals are exposed to ESD during handling of the unit and to transients coupled from the backplane or
from a debug cable attached to it. An unprotected microcontroller pin or MOSFET can be latched up or damaged by such
events, therefore all these signals MUST be ESD protected on the plug-in unit.


## Protection circuit

A TVS diode at the connector, a series resistor and a small capacitor at the microcontroller is RECOMMENDED for each
signal:

```
JM0 pin (backplane) ──┬──── R ────┬──── MCU pin / MOSFET drain
                     TVS          C
                      │           │
GND ──────────────────┴───────────┴──── GND
```

The TVS diode clamps the transient close to the connector, so that it does not propagate into the unit. The series
resistor ``R`` limits the residual current flowing into the microcontroller pin and its internal protection diodes,
or into the MOSFET drain. Together with the capacitor ``C``, it forms a low-pass filter suppressing fast transients
and high frequency noise.
The filter corner frequency has to be well above the signal bandwidth, so that the signal edges are not degraded.

The following dimensioning is RECOMMENDED:

|Signal     |``R``       |``C``       |Comment |
|-----------|------------|------------|--------|
|``SWCLK``  |``33 Ω``    |``22 pF``   |SWD clock up to ``10 MHz`` |
|``SWDIO``  |``33 Ω``    |``22 pF``   |Bidirectional |
|``TX_SWO`` |``33 Ω``    |``22 pF``   |SWO trace output up to several MHz |
|``RX``     |``1 kΩ``    |``100 pF``  |Serial console up to ``1 Mbit/s`` |
|``NRST``   |``100 Ω``   |``100 nF``  |Reset input, ``C`` also filters short glitches |
|``ID``     |``100 Ω``   |none        |Open-drain MOSFET output |

/// table-caption
Recommended debug signal protection dimensioning
///


## Requirements

**TVS diode.** The TVS diode MUST be a low capacitance ESD protection diode or diode array rated for at least
``±8 kV`` contact discharge according to IEC 61000-4-2. Its minimum breakdown voltage MUST be above ``3.6 V`` for the
``3.3 V`` signals and above ``5.625 V`` (the maximum ``VBUS_LP`` voltage) for the ``ID`` signal. The Littelfuse
``SP3400`` meets these requirements. It MUST be placed as close to the backplane connector as
possible, with a short and wide connection to ``GND``.

**Unconnected signals.** The backplane MAY leave the debug signals unconnected. The plug-in unit SHOULD pull ``RX``
up to ``3.3 V`` (e.g. with ``10 kΩ`` on the microcontroller side), so that a floating input does not produce
spurious characters on the serial console. If the microcontroller does not provide internal pull resistors on the
SWD pins, ``SWDIO`` SHOULD be pulled up and ``SWCLK`` SHOULD be pulled down.

**Backplane.** If a purpose-specific backplane routes the debug signals to a debug connector, the signals SHOULD be ESD
protected at that connector as well.
