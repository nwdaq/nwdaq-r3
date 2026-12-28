# nwdaq-pbus interface

This section gives the RECOMMENDED circuits for connecting a plug-in unit to the ``nwdaq-pbus`` bus and for
protecting the ``PBUS`` pin. The electrical levels are defined in the [backplane connections](../electrical/backplane-connections.md)
section.


## Backplane pull-up

A ``10 kΩ`` pull-up resistor from ``PBUS`` to ``VBUS_HP`` is RECOMMENDED. It dissipates up to ``90 mW`` while the
line is held dominant at the maximum ``VBUS_HP`` voltage, so a ``0.125 W`` or higher rating MUST be used.

The pull-up resistor and the total bus capacitance determine the rise time of the line, while the falling edge is
driven actively and is fast. The total capacitance of the bus, including all units, protection devices and backplane traces,
SHOULD NOT exceed ``2 nF``. The time constant then stays below ``20 µs`` and the line reaches ``0.8 × VBUS_HP``
within ``32 µs``, well before the middle of the ``104 µs`` bit time where the UART samples it.

The recessive leakage current of all units flows through the pull-up resistor. With ``20 µA`` per unit and a
``10 kΩ`` pull-up, the recessive level stays above ``0.8 × VBUS_HP`` with up to 23 units on the bus, even at the
lowest ``VBUS_HP`` voltage.


## LIN transceiver

A LIN transceiver is the RECOMMENDED interface. Its receiver thresholds, its current limit and its behaviour when
unpowered meet the ``nwdaq-pbus`` requirements.

```
VBUS_HP ────►|──────┬────────── VBAT
                    C            LIN transceiver      TXD ──── UART TX
GND ────────────────┴─────┬───── GND                  RXD ──── UART RX
                          │
PBUS ──┬──────────────────┼───── LIN
      TVS                 │
       │                  │
GND ───┴──────────────────┘
```

- The transceiver MUST be capable of operating with a supply voltage up to the maximum ``VBUS_HP`` voltage of
  ``29.7 V``. Transceivers intended for ``24 V`` systems typically are.
- ``VBAT`` is supplied from ``VBUS_HP`` through a reverse polarity protection diode and decoupled by a capacitor. The
  receiver thresholds are relative to ``VBAT``, so they follow the ``VBUS_HP`` voltage.
- The LIN master termination (a ``1 kΩ`` resistor and a diode) MUST NOT be fitted, as the pull-up is provided by the
  backplane. The internal slave termination of the transceiver MAY stay connected.
- The ``220 pF`` capacitor commonly fitted on the LIN pin of slave nodes MUST NOT be fitted, as it exceeds the
  ``100 pF`` per unit.
- ``TXD`` and ``RXD`` connect directly to the UART of the microcontroller, the logic levels are not inverted.
- The TXD dominant timeout of the transceiver MUST be longer than the longest dominant period of the serial signal,
  9 bit times (about ``0.94 ms``) at ``9600 Bd``.


## Discrete interface

The bus MAY be driven with discrete transistors: an N-channel MOSFET pulls the line low when transmitting and
a P-channel MOSFET level shifter receives it.

Transmitter:

```
PBUS ──┬──────────── D
      TVS             N-MOSFET G ──┬── R5 ──── UART TX (inverted)
       │             S             │
       │             │           R6 100 kΩ
GND ───┴─────────────┴─────────────┴──── GND
```

Receiver:

```
VBUS_HP ──┬───────────────┐
          │               │ S
        R1 12 kΩ    ┌──── G   P-MOSFET
          │         │     │ D
          ├─────────┘     └──── R3 82 kΩ ──┬──── UART RX (inverted)
          │                                │
        R2 91 kΩ                         R4 10 kΩ
          │                                │
PBUS ─────┘                      GND ──────┘
```

**Transmitter.** The N-channel MOSFET MUST have a drain-source voltage rating above the maximum ``VBUS_HP`` voltage,
e.g. ``2N7002`` (``60 V``). It MUST pull the line below ``0.2 × VBUS_HP`` while sinking ``40 mA``. The gate
pull-down resistor ``R6`` keeps the transistor off when the unit is unpowered.

**Receiver.** The resistors ``R1`` and ``R2`` divide the voltage between ``VBUS_HP`` and the line. The P-channel
MOSFET turns on when the line is pulled low, at a line voltage of ``VBUS_HP - V_th × (R1 + R2) / R1``. With the values
shown and a gate threshold voltage ``V_th`` between ``0.8 V`` and ``2.0 V`` (e.g. ``BSS84``), the receiver threshold
stays between ``0.2 × VBUS_HP`` and ``0.8 × VBUS_HP`` over the whole ``VBUS_HP`` range. ``R3`` and ``R4`` divide the
drain voltage to the microcontroller logic level.

Both directions invert the signal. The UART MUST therefore support signal inversion, or inverters MUST be added.


## Protection

The ``PBUS`` pin MUST be ESD protected according to the [ESD and transient protection](../electrical/esd-protection.md)
section. LIN transceivers are commonly rated for ``±6 kV`` contact discharge according to IEC 61000-4-2, which is
below the required level, so an external TVS diode is needed unless the transceiver datasheet states otherwise.

A low capacitance ESD protection diode with a working voltage of at least ``30 V`` (e.g. Nexperia ``PESD33VV1ASF``,
``4.8 pF``) placed as close to the backplane connector as possible is RECOMMENDED. Its capacitance counts into the
``100 pF`` per unit. Power TVS diodes (e.g. the ``SMF`` or ``SMBJ`` series) typically have a much higher capacitance and
SHOULD NOT be used.
