# Electrical design

This chapter specifies the electrical interface between plug-in units and the backplane. The backplane connections
section describes the power and data buses available on the backplane, followed by the backplane connector pinouts.
The hot-plug requirements define how plug-in units are inserted into and removed from a powered subrack, the card
insertion detection section defines how a plug-in unit detects its insertion and the current limit of its slot,
the grounding concept defines the handling of the signal ground, chassis ground and protective earth, and the ESD
protection section defines the required immunity of all connectors.


## Overall concept

Plug-in units are interconnected with a backplane mounted on the rear horizontal rails within the subrack.
Power to the backplane is provided using bidirectional/source units from their respective front panels.
Data communication and any field connections are only done on plug-in unit front panels.

The backplane distributes power over two kinds of buses. The ``5 V`` ``VBUS_LP`` low power bus is redundant, with
a main and an independent second bus, and supplies the majority of units. The ``28 V`` ``VBUS_HP`` high power bus
serves units with a higher power demand and allows connecting power sources and
batteries to the subrack. Both buses signal the currently available amount of power by their voltage, allowing
the units to adjust their consumption.

Data communication is split into slow and fast interfaces. The ``nwdaq-nbus2`` bus is a slow, very low power bus
used for control, configuration and low rate data. It is redundant, with an independent second bus. Faster
communication is provided by the ``10Base-T1S`` multidrop Ethernet bus and by ``100Base-T1/1000Base-T1``
point-to-point Ethernet links.

The backplane connectors are split by their function. Only the ``JM0`` connector with the basic power and data
buses is needed, therefore a very basic unit uses ``JM0`` and the ``nwdaq-nbus2`` bus only, requiring just a low
power supply and a common CAN transceiver. A complex unit uses additional connectors for redundancy, high power
and fast communication. Units with different complexity share the same subrack and backplane.

Custom interconnects are possible on the ``JM2`` connector, which carries application-specific differential lanes
routed by the backplane design.
