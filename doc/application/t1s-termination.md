# 10Base-T1S termination

This section gives the RECOMMENDED circuits and component values for the ``T1S`` bus (see
[backplane connections](../electrical/backplane-connections.md)). The bus end termination follows the Microchip
AN1718 application note. The common mode termination capacitor and resistor values of the plug-in units are within
the ranges given by the OPEN Alliance 10BASE-T1S implementation specification.


## Backplane

The bus is terminated on both of its ends on the backplane. At each end, each conductor is terminated to ``GND``
with a ``49.9 Ω`` resistor in series with a ``220 nF`` capacitor. This yields a ``100 Ω`` differential termination
and terminates the common mode at the same time. The capacitors block DC, so the termination does not load the bus
at DC.

![10Base-T1S bus end termination on the backplane, fitted on both ends of the bus](../assets/figures/t1s-backplane-termination.svg)


## Plug-in units

A plug-in unit connects its PHY to the bus through a bus interface network (BIN). From the backplane connector
towards the PHY, it consists of:

- a common mode termination: a ``10 kΩ`` resistor from each conductor to a center node, connected to ``GND``
  through a capacitor in parallel with a resistor. It dampens the common mode resonances of the bus and keeps
  the bus at ``GND`` potential. The ``10 kΩ`` resistors are high enough not to load the bus differentially.
- AC coupling capacitors in both conductors, blocking any DC voltage between the bus and the PHY
- a common mode choke, improving the EMC performance

![10Base-T1S bus interface network of a plug-in unit](../assets/figures/t1s-plug-in-unit-bin.svg)

The components are placed as close to the backplane connector as possible, in the order shown, without stubs.


## Component values

|Component                      |Value                  |Rating                    |Placement                                  |
|-------------------------------|-----------------------|--------------------------|-------------------------------------------|
|End termination resistors      |``49.9 Ω``             |``1 %``, ``0.1 W``        |Backplane, both bus ends, one per conductor|
|End termination capacitors     |``220 nF``             |``10 %``, ``50 V``        |Backplane, in series with each ``49.9 Ω`` resistor to ``GND`` |
|Common mode termination resistors |``10 kΩ``           |``1 %``, ``0.1 W``        |Plug-in unit, one per conductor            |
|Common mode termination capacitor |``4.7 nF``          |``10 %``, ``50 V``        |Plug-in unit, center node to ``GND``       |
|Common mode termination resistor  |``100 kΩ``          |``10 %``, ``0.1 W``       |Plug-in unit, center node to ``GND``       |
|AC coupling capacitors         |``100 nF``             |``10 %``, ``100 V``       |Plug-in unit, one per conductor            |
|Common mode choke              |``240 µH``             |e.g. Murata DLW32MH241MX2 |Plug-in unit, between the AC coupling capacitors and the PHY |
|Common mode choke, alternative |``260 Ω`` at ``100 MHz`` |Bourns SRF3216-261Y     |Plug-in unit, between the AC coupling capacitors and the PHY |

/// table-caption
``T1S`` bus termination and bus interface network components
///

Passive components of ``0603`` size or larger MAY be used. The bus is local to the backplane and the plug-in units
and does not leave the subrack, so it does not pick up surges or disturbances injected into long cables, which the
larger sizes and power ratings of automotive designs are chosen for. The dissipation of the termination resistors is a few ``mW`` in normal
operation and the capacitors in series with them block DC, so a ``0.1 W`` rating is sufficient.

The Bourns SRF3216-261Y is a lower cost alternative to the ``240 µH`` common mode choke. It is specified by its
impedance at ``100 MHz`` only, its low frequency common mode inductance is not specified and it is not qualified
according to the OPEN Alliance requirements for 10BASE-T1S common mode chokes. It MAY be used if the system
including the plug-in unit still passes the EMC tests.
