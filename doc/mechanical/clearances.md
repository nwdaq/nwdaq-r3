# Backplane connector clearances

A plug-in unit MAY populate only some of the backplane connectors, while the backplane MAY populate any connector
slot, including slots added by a future compatible version of the specification. A plug-in unit therefore has to
accommodate an unmated backplane connector in every slot it does not populate, and the backplane has to leave
enough room for the plug-in unit PCB and for an unmated plug-in unit connector in every slot it does not populate.

The clearances below are derived from the nominal ``9.96 mm`` distance between the plug-in unit PCB rear edge and
the backplane front side (see [plug-in unit PCB dimensions](plug-in-units.md)), from the ``17.00 mm`` height of
the backplane vertical header and from the ``6.50 mm`` overhang of the plug-in unit right angle receptacle beyond
the PCB rear edge (see [parts cross reference](../parts.md)).


## Connector slot positions

There are 8 connector slots ``JM0`` to ``JM7`` with a pitch of ``12.00 mm``. Slot ``JMn`` is centered
``(8.00 + n * 12.00) mm`` from the bottom edge of the plug-in unit PCB, which places ``JM0`` ``8.00 mm`` from the
bottom edge and ``JM7`` ``8.00 mm`` from the top edge. Each slot occupies a ``12.00 mm`` wide band along the rear edge,
from ``(2.00 + n * 12.00) mm`` to ``(14.00 + n * 12.00) mm`` from the bottom edge.


## Plug-in unit keepout area

An unmated backplane vertical header protrudes ``17.00 - 9.96 = 7.04 mm`` over the plug-in unit PCB. For every
connector slot not populated on the plug-in unit, the area of the slot band extending ``8.00 mm`` from the PCB rear
edge MUST NOT contain any components on both the front and the back side of the PCB. Exposed copper SHOULD NOT
be placed in this area.

Components other than backplane connectors MUST NOT protrude beyond the PCB rear edge.

> [!note]
> The keepout area applies to slots which are currently unused by the specification too, as a compatible version of
> the specification MAY add connectors to them.


## Backplane component maximum height

The plug-in unit PCB rear edge is ``9.96 mm`` from the backplane front side. A plug-in unit right angle receptacle
overhangs the PCB rear edge by ``6.50 mm``, so in a slot not populated on the backplane, an unmated receptacle
reaches ``9.96 - 6.50 = 3.46 mm`` from the backplane front side.

The maximum allowable height of components on the backplane front side is:

* ``2.00 mm`` in the band of every connector slot not populated on the backplane
* ``8.00 mm`` elsewhere

This leaves a clearance of ``1.46 mm`` to an unmated plug-in unit receptacle and ``1.96 mm`` to the plug-in unit PCB.

This does not apply to the backplane connectors.

> [!note]
> The slot bands span the whole width of the subrack, as any plug-in unit MAY populate any connector slot.
