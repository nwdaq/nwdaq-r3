# Grounding concept

The platform distinguishes two grounds:

- ``GND`` is the signal and power ground. It is the reference for all signals and the return path for the
  ``VBUS_LP`` and ``VBUS_HP`` power buses.
- ``CH`` is the chassis ground. It comprises the subrack metalwork (side panels, horizontal rails), plug-in unit
  front panels, the exposed copper along the card guide grooves (see [plug-in unit PCB dimensions](../mechanical/plug-in-units.md))
  and the ``CH`` pins of the ``JM0`` and ``JM7`` backplane connectors.

``GND`` and ``CH`` are connected at a single point on the backplane only. This gives a single, well-defined DC
path between them: return currents of the power buses flow in ``GND`` only and never through the chassis, while
ESD and other disturbances coupled into the chassis are carried away by ``CH`` without flowing through the
circuits of the plug-in units.


## Backplane requirements

The backplane MUST connect ``GND`` to ``CH`` at exactly one point. The connection is a direct one and the backplane
remains passive. The backplane ``CH`` net MUST be connected to the subrack metalwork.


## Plug-in unit requirements

A plug-in unit MUST NOT connect ``GND`` to ``CH`` at DC, neither directly nor through any component, connector
or mechanical part. The DC connection is reserved for the backplane. Any additional DC connection on a plug-in unit
would create a ground loop through the chassis, causing a part of the power bus return currents to flow through
the subrack metalwork and the loop to pick up disturbances.

A plug-in unit MAY couple ``GND`` to ``CH`` capacitively, for example to provide a low impedance path for RF
currents and ESD. The coupling MUST NOT conduct DC.

Front panel connectors require special attention, as a connector with a conductive shell connected to ``GND``
(e.g. an RF connector, a shielded USB or Ethernet connector or a metal circular connector) bridges ``GND`` to
``CH`` when mounted to the conductive front panel. Such connectors MUST NOT bridge ``GND`` to ``CH``. One of the
following MUST be used instead:

- the connector is mounted isolated from the front panel (e.g. an isolated bulkhead variant of the connector or
  isolating washers and bushings) and its shell is coupled to ``CH`` capacitively, if needed
- the connector shell is connected to ``CH`` (the front panel) and isolated from ``GND``, which is coupled to the
  shell capacitively, if needed

> [!note]
> Bridging ``GND`` to ``CH`` on a plug-in unit is not allowed under any circumstances, including RF designs. RF
> connectors rely on the capacitive coupling for their RF ground.

Interfaces leaving the subrack which may be connected to protective earth or to another ground at their far end
(e.g. USB to a computer, Ethernet to a switch, an antenna mast) SHOULD be galvanically isolated, as such
a connection forms a ground loop through the external equipment otherwise.


## Protective earth on power supply units

A power supply plug-in unit connected to the mains as a class I equipment brings the protective earth conductor
(``PE``) into the subrack. ``PE`` is handled by the following rules:

- ``PE`` MUST be connected to ``CH`` on the plug-in unit, by a protective bonding connection to the front panel or
  directly to the subrack metalwork. The protective bonding MUST comply with IEC 61010-1.
- ``PE`` MUST NOT be connected to ``GND`` on the plug-in unit. ``GND`` is connected to ``CH``, and hence to ``PE``,
  only through the single connection on the backplane.
- The ``CH`` pins of the backplane connectors are not a protective bonding connection and MUST NOT be relied upon
  to carry the protective earth.
- The power buses supplied by the unit MUST be separated from the mains by at least reinforced or double
  insulation, as required by IEC 61010-1 for circuits accessible to the user.
- A power converter (e.g. an AC/DC module) whose output is internally connected to ``PE`` MUST NOT be used, as
  it would bridge ``GND`` to ``CH``. Capacitive coupling of the output to ``PE`` (e.g. Y capacitors) is allowed,
  as it does not conduct DC.
- All conductive front panels and subrack parts MUST be reliably connected together, so that the protective
  bonding reaches every accessible conductive part.

> [!note]
> When a class I power supply unit is installed, the subrack metalwork becomes protectively earthed through the
> unit, and ``GND`` becomes earthed through the single connection on the backplane.
