# Backplane connector pinouts

The backplane contains slots for 8 connectors named JM0 to JM7, JM0 being on the bottom. There are
rules regarding the connector usage and future-proofing of the platform:

-	All connector positions are OPTIONAL from the electrical point of view. Absence of any
	single connector MUST NOT cause any malfunction.
-	Some connector combinations are not meaningful. Such combinations SHOULD NOT be used.
	If a slot usage depends on any other slot, it MUST be noted in the specification
	and the reason MUST be properly explained.
-	A compatible version of the specification MAY add connectors to unused slots.
-	Replacing a connector in an existing slot or removing a connector slot from the specification
	means introducing an incompatible specification change.


> [!note]
> Add connector dependencies and connector group usage notes. Probably the best place for this
> information is directly in the following subsections.


## JM0

``JM0`` connector provides power and data for simple and low power units usually in the 1-3 power class.
No power or communication redundancy is available if only JM0 is used. Signal placement on the connector
is optimized to allow using PCBs made with simple processes, 2- or 4-layer.

![Backplane connector pinout and suggested routing - JM0](../assets/figures/jm0.svg)

``JM0`` backplane connector signal description:

|Signal     |Description                                          |
|-----------|-----------------------------------------------------|
|CD         |Card detect. Resistor to GND on the backplane, defines the ``VBUS_LP`` current limit. See [card detection](card-detect.md) section. |
|CH         |Chassis ground. See [grounding concept](grounding.md). |
|GND        |Plug-in unit main ground connection. |
|VBUS_LP    |Low-power bus connection |
|T1S_P      |10Base-T1S bus, positive |
|T1S_N      |10Base-T1S bus, negative |
|NBUS_P     |First ``nwdaq-nbus2`` bus, positive |
|NBUS_N     |First ``nwdaq-nbus2`` bus, negative |
|Reserved   |Reserved pins for debug, ID LED, etc. |

/// table-caption
``JM0`` backplane connector signals
///


## JM1

``JM1`` connector provides a redundant ``VBUS_LP`` power and a redundant ``nwdaq-nbus2`` data communication.
For units with higher data transfer requirements, ``100Base-T1/1000Base-T1`` interface is available, and a USB 2.0
connection supporting low speed, full speed and high speed is provided as well.

> [!warning]
> When speaking of redundancy, there is no point in including the ``JM1`` connector without also including
> the ``JM0`` connector. While it may be reasonable to use ``JM1`` alone e.g. for a high-speed plug-in
> unit utilizing only the ``100Base-T1`` bus and the second ``VBUS_LP`` bus, it does not work in practice.
> A power sourcing unit may only supply the first ``VBUS_LP`` power bus, leaving such a unit unpowered.
> Hence, when ``JM1`` connector is used, ``JM0`` MUST also be used.

![Backplane connector pinout and suggested routing - JM1](../assets/figures/jm1.svg)


``JM1`` backplane connector signal description:

|Signal     |Description                                          |
|-----------|-----------------------------------------------------|
|GND        |Plug-in unit main ground connection. |
|VBUS_LP    |Redundant low-power bus connection |
|SPE_P      |Single-pair Ethernet 100Base-T1/1000Base-T1 bus, positive |
|SPE_N      |Single-pair Ethernet 100Base-T1/1000Base-T1 bus, negative |
|NBUS_P     |Redundant ``nwdaq-nbus2`` bus, positive |
|NBUS_N     |Redundant ``nwdaq-nbus2`` bus, negative |
|USB_P      |USB 2.0 data, positive |
|USB_N      |USB 2.0 data, negative |
|Reserved   |Reserved pins |

/// table-caption
``JM1`` backplane connector signals
///

The ``SPE_P``/``SPE_N`` and ``USB_P``/``USB_N`` pairs MUST be routed as differential pairs with ``100 Ω``
differential impedance on both the backplane and the plug-in units. This impedance natively matches ``100Base-T1``
and ``1000Base-T1``. USB 2.0 (nominal ``90 Ω``) tolerates it within its ``±15 %`` impedance tolerance.

> [!note]
> If the interface supports ``1000Base-T1``, it MUST also support speed auto-negotiation or a fallback to
> ``100Base-T1``, so it can link with a ``100Base-T1`` only counterpart.


## JM2

``JM2`` connector carries any application specific differential signals in a star topology. The exact fan-out
is backplane and bus/protocol specific. A few examples of plug-in units with ``JM2`` used for custom
signaling are:

* a main unit or a USB hub unit using the connector to fan-out its USB downstream ports
* an Ethernet switch unit connecting individual switch ports to ``JM2`` differential lanes
* a clock distribution unit using ``JM2`` lanes to distribute differential clock to neighboring units

All ``JM2`` lanes MUST be routed as differential pairs with ``100 Ω`` differential impedance on both the backplane
and the plug-in units. This impedance natively matches ``100Base-T1``, ``1000Base-T1`` and LVDS. USB 2.0 (nominal
``90 Ω``) tolerates it within its ``±15 %`` impedance tolerance.


![Backplane connector pinout and suggested routing - JM2](../assets/figures/jm2.svg)

``JM2`` backplane connector signal description:

|Signal     |Description                                          |
|-----------|-----------------------------------------------------|
|GND        |Ground connection. |
|Lx_P       |Lane x, positive   |
|Lx_N       |Lane x, negative   |

/// table-caption
``JM2`` backplane connector signals
///


## JM7

``JM7`` connector provides a high power ``VBUS_HP`` bus capable of delivering a maximum of ``8 A`` at a ``28 V``
nominal voltage (``26.4 V`` centered when the power sources/sinks are in regulation).

Additionally, it provides a separate chassis ground connection, a separate card detect input/output
and a ``nwdaq-pbus`` single-wire bus to communicate all power sources/sinks on the backplane.

> [!tip]
> A plug-in unit MAY use ``JM7`` connector alone without any other connectors if the sole purpose of the
> unit is sinking or sourcing power. Hot-plug is handled with the dedicated ``CD`` pin and the communication goes
> only through the ``nwdaq-pbus`` bus.

> [!tip]
> If a power sinking plug-in unit is capable of operating with various power levels, it MAY contain both ``JM0/JM1``
> and ``JM7`` connectors and use whatever is available, or, use ``JM7`` when available to sink higher power levels
> while falling back to ``JM0/JM1`` when only ``VBUS_LP`` is available.

![Backplane connector pinout and suggested routing - JM7](../assets/figures/jm7.svg)


``JM7`` backplane connector signal description:

|Signal     |Description                                          |
|-----------|-----------------------------------------------------|
|CD         |Card detect. Resistor to GND on the backplane, defines the ``VBUS_HP`` current limit. See [card detection](card-detect.md) section. |
|CH         |Chassis ground. See [grounding concept](grounding.md). |
|GND        |Plug-in unit main ground connection. |
|VBUS_HP    |High-power bus connection |

/// table-caption
``JM7`` backplane connector signals
///
