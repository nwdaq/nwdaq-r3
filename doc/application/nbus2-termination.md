# nwdaq-nbus2 termination

This section gives the RECOMMENDED circuit and component values for the ``nwdaq-nbus2`` bus end termination (see
[backplane connections](../electrical/backplane-connections.md)). The bus uses ``CAN 2.0b`` signaling according to
ISO 11898-2, therefore the common CAN split termination is used.


## Backplane

Both ends of each ``nwdaq-nbus2`` bus are terminated on the backplane, the main bus on ``JM0`` and the redundant
bus on ``JM1`` independently. Each end uses a split termination: two ``60.4 Ω`` resistors in series between
``NBUS_P`` and ``NBUS_N``, matching the ``120 Ω`` differential impedance of the bus. Their center node is
connected to ``GND`` through a capacitor in parallel with a resistor.

![nwdaq-nbus2 bus end termination on the backplane, fitted on both ends of each bus](../assets/figures/nbus2-backplane-termination.svg)

The capacitor shunts the high frequency common mode noise to ``GND``, forming a low-pass filter with the two
resistors in parallel. Its corner frequency is ``1 / (2π × 30.2 Ω × 4.7 nF) ≈ 1.1 MHz``. The resistor gives the
center node a defined DC potential and discharges it when the bus is not driven.

The two series resistors are matched, as any mismatch converts common mode noise into differential noise. Plug-in
units do not terminate the bus.


## Component values

|Component                      |Value                  |Rating                    |Placement                                  |
|-------------------------------|-----------------------|--------------------------|-------------------------------------------|
|Termination resistors          |``60.4 Ω``             |``1 %``, ``0.1 W``        |Backplane, both ends of each bus, two in series between ``NBUS_P`` and ``NBUS_N`` |
|Split termination capacitor    |``4.7 nF``             |``10 %``, ``50 V``        |Backplane, center node to ``GND``          |
|Split termination resistor     |``100 kΩ``             |``10 %``, ``0.1 W``       |Backplane, center node to ``GND``          |

/// table-caption
``nwdaq-nbus2`` bus end termination components
///

Passive components of ``0603`` size or larger MAY be used. The bus is local to the backplane and the plug-in units
and does not leave the subrack, so it does not pick up surges or disturbances injected into long cables. The
dissipation of each termination resistor is below
``20 mW`` in normal operation, so a ``0.1 W`` rating is sufficient.


## References

- John Griffith, *Why are termination networks in CAN transceivers so important?*, Texas Instruments, SSZTB40,
  July 2016
- John Griffith, *How termination CAN improve EMC performance in a CAN transceiver*, Texas Instruments, SSZTAM0,
  November 2016
- ISO 11898-2, *Road vehicles — Controller area network (CAN) — Part 2: High-speed medium access unit*
