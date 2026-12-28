# Backplane connections

The backplane provides redundant low power rails, a high power rail, redundant ``nwdaq-nbus2`` communication
buses, ``nwdaq-pbus`` power resource communication bus, ``10Base-T1S`` multidrop Ethernet bus and
``100Base-T1/1000Base-T1`` point-to-point links. With the exception of the last one, all interconnections are using
the bus topology. Point-to-point Ethernet links use the star topology, more on that in the corresponding section.
No backplane signal ever leaves the subrack. Connections to other backplanes or to external cabling are only made
through stacking plug-in units (see [hot-plug requirements](hotplug.md)).

The only exception are purpose-specific backplanes, e.g. single slot backplanes used to debug plug-in units or to
upload their firmware in the lab. Such backplanes MAY expose backplane signals on their own connectors (e.g. a debug
or USB connector). Purpose-specific backplanes MUST NOT be used in field installations.

As a result, ``nwdaq-r3`` platform backplane can be fully passive for its essential purpose.
There are no mandatory components on the backplane except:

- ``nwdaq-nbus2`` bus termination (both ends)
- ``10Base-T1S`` bus termination (both ends)
- ``nwdaq-pbus`` pull-up resistor

All connections are organized into 8 backplane connectors placed in slots with designations JM0 to JM7. The following
table lists all connections within the particular backplane connector.


|Connector  |Name                       |Description |
|-----------|---------------------------|---------------------------|
|JM0        |Basic power and data       |Contains the required minimum for a unit. It carries ``VBUS_LP`` low power bus, ``nwdaq-nbus2`` communication bus, ``10Base-T1S`` Ethernet bus, card detect input/output, chassis ground connection. |
|JM1        |Redundant power and data   |This is a redundancy and data speed extension. It carries an independent ``VBUS_LP2`` low power bus, an independent redundant ``nwdaq-nbus2`` communication bus, a 100Base-T1/1000Base-T1 point-to-point Ethernet link and a USB 2.0 connection (the actual connected target depends on the backplane design). |
|JM2        |App specific, star         |Application-specific fanout of 10 differential lanes, connections to other units are dictated by the backplane design. See JM2 addendums for commonly used connections. |
|JM3        |Reserved | |
|JM4        |Reserved | |
|JM5        |Reserved | |
|JM6        |Reserved | |
|JM7        |High power bus             |Carries signals and buses for high power units. ``28 V`` ``VBUS_HP`` high power bus capable of delivering ``8 A``, ``nwdaq-pbus`` power resource bus, card detect input/output and a chassis ground connection. |

/// table-caption
Backplane connectors and their contents
///


The following subsections briefly describe all available power and data buses.



## ``nwdaq-nbus2`` data bus


``nwdaq-nbus2`` is designed with the following constraints and requirements in mind:

- very low power during the idle state with commonly available CAN bus transceivers
- moderate speeds achievable (1-4 Mbit/s on the backplane, 250 kbit/s nominally over long runs)
- request/response (unicast) or multicast
- wired-OR operation to avoid power peaks during collisions
- packet-switched
- native encryption using pre-shared keys providing basic security on the data link layer
- packet size up to 1024 B (this limit is TBD)

On the **physical layer** (L1) level, the bus uses ``CAN 2.0b`` signaling as specified in ISO 11898-2.
Common CAN transceivers can be used to access the ``nwdaq-nbus2`` bus. CAN MAC is not used.

The bus MUST be terminated on both ends of the backplane. The redundant bus on ``JM1`` is terminated
independently of the main bus. Plug-in units MUST NOT terminate the bus, so that the termination does not depend
on the slots being populated. The termination MUST be compatible with ISO 11898-2. The RECOMMENDED circuit and
component values are given in the [nwdaq-nbus2 termination](../application/nbus2-termination.md) section.

Detailed description of the ``nwdaq-nbus2`` protocol on the MAC and higher levels can be found in the
corresponding section [nbus2 data link layer](../protocols/nbus2-dll.md).

> [!note]
> There is also a legacy possibility of tunneling ``nwdaq-nbus2`` over a real ``CAN 2.0b`` bus.
> This concept is not part of this specification as it is no longer recommended or used.
> ``CAN 2.0b`` has a maximum bus length limit for the specified bitrate (ACK bit) and also a
> bitrate limit. Newer CAN bus versions have in-force patents as of 2025.


## ``VBUS_LP`` low power bus (main and redundant)

``VBUS_LP`` buses carry ``5 V`` power to plug-in units, ``4 A`` maximum per unit. The total aggregated backplane
current is limited to ``8 A``. The bus uses its voltage to communicate the currently available amount of power
in total. It is called ``power-availability``, where ``pa--`` state means the shortage is
long lasting, all backup resources are depleted and power failure is imminent, ``pa-`` is the common state when e.g.
running on batteries, ``pa0`` means the energy sinking/sourcing is in balance, ``pa+`` means there is a surplus of
energy available (e.g. to charge backup batteries) but the amount of energy is limited, ``pa++`` means there is a
power source with virtually infinite capacity (an AC connection for example).

``pa0`` is always at the nominal bus voltage level, ``5 V`` for ``VBUS_LP``. ``pa-`` and ``pa--`` are 5% and 10% less
than nominal, respectively. ``pa+`` and ``pa++`` are 5% and 10% more than nominal. There is a +-2.5% tolerance on the
voltage levels, that is, ``pa-`` being -7.5% to -2.5% lower than the nominal voltage, for example.

Voltage levels lower than 12.5% less than the nominal voltage are considered bus undervoltage and MUST trigger
plug-in units' ``UVLO`` protection disconnecting the units from the bus.

Voltage levels higher than nominal + 12.5% are considered overvoltage and all units MUST deal with it individually by
cutting the bus off (an ``OVP`` protection).

Additionally, all sinking units MUST limit their current sink to the value specified in the corresponding unit
datasheet, no more than ``4 A``, which is the maximum current possible for the ``VBUS_LP`` bus. This limit protects
the backplane connector and wiring and maintains availability of the bus power in case of a misbehaving unit. The
same applies to sourcing units which are REQUIRED to source power in a CC/CV manner, limiting the current to ``4 A``
per ``VBUS_LP``. This protects the unit itself from possible bus shorts.

All units, sinking or sourcing, MUST filter each ``VBUS_LP`` bus they use, to limit the noise of their switching
regulators conducted onto the bus and the noise entering the unit from the bus. The required attenuation and
the maximum permissible noise level on the bus are TBD. A recommended filter design is described in the
[power bus filtering](../application/power-bus-filtering.md) section.

![Graphical representation of power availability levels for ``VBUS_LP`` and ``VBUS_HP``](../assets/figures/power-availability.svg)

> [!note]
> For practical reasons, ``VBUS_LP`` voltage levels are compatible with USB 2.0 and USB 3.0 voltages and it can
> be interfaced with them using a minimum amount of components. The power availability feature together
> with the sinking/sourcing regulation on individual units helps sink the power without overloading the USB port.


## High power bus ``VBUS_HP``

``VBUS_HP`` bus provides the same functionality as ``VBUS_LP``, with higher voltage levels. For convenience, it is
referred to as a ``28 V`` bus, the same way ``VBUS_LP`` is referred to as a ``5 V`` bus. Its nominal voltage, the
``pa0`` level, is ``26.4 V`` and the power availability levels and limits are derived from it the same way as for
``VBUS_LP``. Maximum current per unit is ``4 A`` for standard units, yielding ``105 W`` of
available power. When appropriate measures are taken on the unit, the maximum current per unit can be ``8 A``
(``211 W`` of power), if the backplane allows that.

The total current permissible to be carried over the backplane is ``40 A`` and is limited by the
backplane design and thermal management. Refer to the backplane datasheet for the exact figure.

A plug-in unit MUST limit its ``VBUS_HP`` current inherently, by a fuse or a non-adjustable, non-self-resetting
electromechanical device, or by a regulating network which keeps the limit also in a single fault condition.
Equipment using the ``VBUS_HP`` bus MUST reduce the risk of fire by means other than limiting the energy, e.g. by
a fire enclosure as specified in IEC 61010-1.

> [!note]
> IEC 61010-1 (clause 9.4) defines a limited-energy circuit. For a DC voltage between ``20 V`` and ``30 V``, the
> maximum available current is limited to ``8 A``, or an overcurrent protection device breaks the current of
> ``200/U`` A (``6.7 A`` at the ``29.7 V`` overvoltage threshold) within ``120 s``.
>
> The ``8 A`` maximum current per unit keeps the ``VBUS_HP`` connection of a single unit within these limits,
> if the current is limited by one of the means above. The ``VBUS_HP`` bus on the backplane is not
> a limited-energy circuit, as the available current is the sum of the currents of all power sourcing units, up
> to the ``40 A`` total. This is why other fire protection means are required.

> [!note]
> Again, for practical reasons, voltage levels on ``VBUS_HP`` are compatible with 12-cell lead-acid batteries
> and with 8-cell LiFePO4 battery packs. Under specific circumstances and using appropriate protections,
> such battery packs can be connected to the ``VBUS_HP`` bus directly without any further regulation.

> [!caution]
> ``VBUS_HP`` carries high currents and current limiting and inrush current limiting are REQUIRED.
> See the corresponding section on handling hot-plug events.


## Power resource bus ``nwdaq-pbus``

``nwdaq-pbus`` is a single-wire bus used by the power sourcing and sinking units to communicate power resource
information. It is available on the ``PBUS`` pin of the ``JM7`` connector. Like all backplane signals, it does not leave the
subrack. Power resource information is exchanged with external equipment by plug-in units through their front panel
connectors (see [front panel connectors](../application/front-panel-connectors.md)).

The bus is an open-drain line pulled up to ``VBUS_HP`` by the pull-up resistor on the backplane. A unit transmits a
dominant (low) level by pulling the line to ``GND`` and releases it for a recessive (high) level. The bus carries
a ``9600 Bd`` serial signal, idling in the recessive state. The line voltage ranges from ``0 V`` to ``VBUS_HP``, all
units MUST withstand any voltage within this range up to the maximum ``VBUS_HP`` voltage. The bus is operational only
when ``VBUS_HP`` is present.

The levels are defined relative to the ``VBUS_HP`` voltage, so that a common LIN transceiver capable of operating
with ``24 V`` systems can be used:

|Parameter                                   |Requirement                                                 |
|--------------------------------------------|------------------------------------------------------------|
|Dominant level, transmitter                 |at most ``0.2 × VBUS_HP``, while sinking ``40 mA``           |
|Recessive leakage current, per unit         |at most ``20 µA`` sunk from the line                         |
|Capacitance, per unit                       |at most ``100 pF``                                           |
|Receiver threshold                          |between ``0.2 × VBUS_HP`` and ``0.8 × VBUS_HP``, hysteresis RECOMMENDED |
|Pull-up current, total                      |at most ``30 mA`` at the maximum ``VBUS_HP`` voltage          |

/// table-caption
``nwdaq-pbus`` electrical levels
///

The LIN receiver thresholds of ``0.4 × VBUS_HP`` and ``0.6 × VBUS_HP`` and the LIN transmitter current limit of at
least ``40 mA`` are within these requirements. An unpowered unit MUST NOT pull the line low. Recommended interface
circuits are described in the [nwdaq-pbus interface](../application/pbus-interface.md) section.

## Ethernet data connection over 10Base-T1S

``T1S`` is a ``10Base-T1S`` multidrop Ethernet bus according to IEEE 802.3cg, running at ``10 Mbit/s`` over
a single differential pair. All plug-in units in the subrack are connected to the same bus segment (a mixing
segment) as drop nodes. The backplane MUST support at least 8 plug-in units connected to the bus.

Higher level protocols carried over the ``T1S`` bus are described in a dedicated section of the
[communication protocols](../protocols/index.md) chapter.


### Coupling and common mode noise

The bus is AC coupled, isolating transformers are not used. Each plug-in unit connects its PHY to the bus through
AC coupling capacitors, so that no DC voltage is present on the bus and a unit cannot load it at DC.

As all plug-in units share the common ``GND`` of the backplane (see [grounding concept](grounding.md)), there is
no significant common mode voltage between the PHYs of different units and galvanic isolation of the bus is not
needed. Common mode noise on the bus is therefore expected to be low.


### Routing and termination

The bus pair MUST be routed as a differential pair with ``100 Ω`` differential impedance on both the backplane
and the plug-in units. On the backplane, the pair runs through all slots as a single bus without branches. Stubs
from the bus to the PHY (the connector pins and the plug-in unit traces) MUST be kept as short as possible, the
stub length on a plug-in unit SHOULD NOT exceed ``10 cm``.

The bus MUST be terminated on both ends of the backplane. Plug-in units are drop nodes and MUST NOT terminate the
bus, so that the termination does not depend on the slots being populated. The bus end termination on the
backplane and the bus interface network of the plug-in units MUST be compatible with IEEE 802.3cg. Recommended
circuits and component values are given in the [10Base-T1S termination](../application/t1s-termination.md)
section.


## Ethernet data connection over 100Base-T1/1000Base-T1


## Application specific differential lanes
