# Card insertion detection

The ``CD`` (card detect) pins on the ``JM0`` and ``JM7`` connectors serve two purposes:

- they allow a plug-in unit to detect that it is fully inserted into a backplane slot
- they tell the plug-in unit the maximum current it is allowed to sink from or source into the ``VBUS_LP`` buses
  (``JM0`` and ``JM1``) or the ``VBUS_HP`` bus (``JM7``) in this slot

Both ``CD`` pins work the same way. Each of them is read independently, as ``JM7`` may be used alone, without the
``JM0`` and ``JM1`` connectors.

Both are achieved with a single resistor on the backplane for each ``CD`` pin. The backplane never senses card insertion. It is passive
by design and the resistor is the only component involved. All sensing is done by the plug-in unit.


## Backplane requirements

Each slot has its own ``CD`` pins, they are not bussed between slots. For every slot with a ``JM0`` or ``JM7``
connector, the backplane MUST connect the ``CD`` pin of the connector to ``GND`` through a single resistor. The
resistor MUST always be fitted, even if no plug-in unit in the slot is expected to read it.

The resistor value MUST be one of the values listed in the following table, with a tolerance of ``1 %`` or better.
The value defines the maximum current a plug-in unit in the slot is allowed to sink from or source into each
``VBUS_LP`` bus (resistor on ``JM0``) or into the ``VBUS_HP`` bus (resistor on ``JM7``). It is chosen by the
backplane designer according to the current capability of the backplane wiring and connectors in the slot. The
power values for ``VBUS_HP`` are approximate, calculated at the ``26.4 V`` nominal voltage.

|Resistor      |``JM0``: maximum current per unit, per ``VBUS_LP`` bus |``JM7``: maximum current per unit, ``VBUS_HP`` bus |
|--------------|-------------------------------------------------------|---------------------------------------------------|
|``10 kΩ``     |``4 A``                                                |``8 A`` (``200 W``)                                |
|``22 kΩ``     |``2 A``                                                |``4 A`` (``100 W``)                                |
|``47 kΩ``     |``1 A``                                                |``2 A`` (``50 W``)                                 |
|``100 kΩ``    |``0.5 A``                                              |``1 A`` (``25 W``)                                 |

/// table-caption
Card detect resistor values and slot current limits
///

The backplane MUST NOT connect any other component to the ``CD`` pins and MUST NOT drive them.

The ``JM0`` limit applies equally to the main ``VBUS_LP`` bus on the ``JM0`` connector and to the redundant
``VBUS_LP`` bus on the ``JM1`` connector. The ``JM1`` connector has no ``CD`` pin of its own. As ``JM1`` is
always used together with ``JM0`` (see [backplane connector pinouts](backplane-pinouts.md)), the value read on
``JM0`` applies to both buses. The ``JM7`` limit applies to the ``VBUS_HP`` bus only.

The limit is a static property of the slot. It does not replace the ``power-availability`` levels signaled by the
bus voltage (see [backplane connections](backplane-connections.md)), which describe the currently available
amount of power. A plug-in unit MUST respect both. The total aggregated backplane current limit also still applies.


## Plug-in unit requirements

A plug-in unit reads a ``CD`` pin by connecting it to a pull-up resistor and measuring the resulting voltage.
The pull-up voltage and the pull-up resistor value are defined by the plug-in unit. Together with the backplane
resistor, the pull-up forms a voltage divider. The plug-in unit MUST NOT drive the ``CD`` pin and the pull-up
voltage MUST NOT exceed ``5 V``.

A plug-in unit which needs neither card insertion detection nor the current limit information MAY leave the
``CD`` pin unconnected. In this case, no pull-up is needed. Such a unit MUST assume the lowest current limit
from the table above, ``0.5 A`` per ``VBUS_LP`` bus or ``1 A`` on the ``VBUS_HP`` bus.

When the plug-in unit is not inserted, the ``CD`` pin is pulled up to the pull-up voltage. When it is inserted,
the backplane resistor pulls it down to a voltage given by the divider. The backplane resistor value is calculated
from the measured voltage as:

``R_bp = R_pu * V_cd / (V_pu - V_cd)``

where ``R_pu`` is the pull-up resistor value, ``V_pu`` is the pull-up voltage and ``V_cd`` is the measured voltage
on the ``CD`` pin. Measuring the voltage ratiometrically, with an ADC referenced to the pull-up voltage, removes the
pull-up voltage tolerance from the calculation.

The calculated value is assigned to the nearest table value using the following decision thresholds. The thresholds
are the geometric means of the adjacent table values.

|Calculated value                  |Result                                        |
|----------------------------------|----------------------------------------------|
|below ``6.86 kΩ``                 |Fault (the ``CD`` pin is shorted)             |
|``6.86 kΩ`` to ``14.8 kΩ``        |``10 kΩ``                                     |
|``14.8 kΩ`` to ``32.2 kΩ``        |``22 kΩ``                                     |
|``32.2 kΩ`` to ``68.6 kΩ``        |``47 kΩ``                                     |
|``68.6 kΩ`` to ``148 kΩ``         |``100 kΩ``                                    |
|above ``148 kΩ``                  |Not inserted                                  |

/// table-caption
Card detect resistor value decision thresholds
///

A plug-in unit MUST consider itself inserted only when the calculated value is within the ``6.86 kΩ`` to
``148 kΩ`` range. In the fault case, it MUST NOT sink from or source into the corresponding bus more than the
lowest current limit, ``0.5 A`` per ``VBUS_LP`` bus or ``1 A`` on the ``VBUS_HP`` bus. Debouncing and the delay before applying
power to the backplane are described in the [hot-plug requirements](hotplug.md) section.

> [!tip]
> A ``33 kΩ`` pull-up resistor with a ``1 %`` tolerance is RECOMMENDED. It is the geometric middle of the table
> range and gives the best resolution over all values. With such a pull-up, the ``V_cd / V_pu`` ratio is
> ``0.233``, ``0.400``, ``0.588`` and ``0.752`` for the ``10 kΩ``, ``22 kΩ``, ``47 kΩ`` and ``100 kΩ``
> values, respectively, and ``1.0`` when the unit is not inserted.
