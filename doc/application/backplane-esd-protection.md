# Backplane connector ESD protection

This section gives the RECOMMENDED ESD protection devices for all signals and power buses of the backplane
connectors on plug-in units, meeting the levels required in the [ESD and transient protection](../electrical/esd-protection.md)
section. The listed devices are examples, equivalent devices MAY be used if they meet the same ratings.


## Device selection

The protection device MUST NOT conduct during normal operation. Its minimum breakdown voltage MUST be above the
maximum voltage of the protected signal and its leakage current at that voltage MUST be negligible for the signal.
Its capacitance loads the signal. On the bused signals, the capacitance of all plug-in units adds up, so it has to be
kept low even for slow signals.

The Littelfuse ``SP3400`` (``SP3400-02UTG``) is RECOMMENDED for all low voltage signals. It is a two channel device with
a capacitance of ``1 pF`` per line, a ``5.0 V`` working voltage, a ``6.5 V`` minimum breakdown voltage and an
IEC 61000-4-2 rating of ``±30 kV`` contact discharge. As it clamps negative voltages with a steering diode at about
``-0.7 V``, it is only suitable for signals which stay positive with respect to ``GND``.

|Signals                                            |Connector       |Maximum voltage      |Recommended device |
|---------------------------------------------------|----------------|---------------------|-------------------|
|``SWDIO``, ``SWCLK``, ``TX_SWO``, ``RX``, ``NRST`` |``JM0``         |``3.6 V``            |``SP3400``         |
|``ID``                                             |``JM0``         |``5.625 V``          |``SP3400``         |
|``CD``                                             |``JM0``, ``JM7``|``CD`` pull-up voltage |``SP3400``       |
|``NBUS_P``, ``NBUS_N``                             |``JM0``, ``JM1``|``5 V``              |``SP3400``         |
|``USB_P``, ``USB_N``                               |``JM1``         |``3.6 V``            |``SP3400``         |
|``JM2`` lanes                                      |``JM2``         |up to ``5 V``        |``SP3400``         |
|``T1S_P``, ``T1S_N``                               |``JM0``         |AC coupled           |OPEN Alliance 10BASE-T1S compliant, e.g. Nexperia ``PESD1ETH10L-Q`` |
|``SPE_P``, ``SPE_N``                               |``JM1``         |AC coupled           |OPEN Alliance 100/1000BASE-T1 compliant, e.g. Nexperia ``PESD2ETH1G-T`` |
|``VBUS_LP``                                        |``JM0``, ``JM1``|``5.625 V``          |Unidirectional TVS, e.g. ``SMAJ6.0A`` |
|``VBUS_HP``                                        |``JM7``         |``29.7 V``           |Unidirectional TVS, e.g. ``SMBJ30A`` |
|``PBUS``                                           |``JM7``         |``29.7 V``           |Low capacitance ESD diode, e.g. Nexperia ``PESD33VV1ASF``, see [nwdaq-pbus interface](pbus-interface.md) |

/// table-caption
Recommended ESD protection devices for backplane connector signals
///


## Notes

**Power buses.** The TVS diodes of the power buses are part of the input filter, see
[power bus filtering](power-bus-filtering.md). The clamping voltage of ``SMBJ30A`` is about ``48 V``, the components
behind it MUST be rated accordingly.

**ID.** The ``5.0 V`` working voltage of the ``SP3400`` is below the maximum ``ID`` voltage, but its minimum
breakdown voltage of ``6.5 V`` is above it, so it does not conduct and its leakage is negligible compared to the
``ID`` pull-up current.

**nwdaq-nbus2.** The bus signals stay within ``0 V`` to ``5 V`` on the backplane, as all plug-in units share
``GND``. A CAN transceiver rated for ``±8 kV`` contact discharge according to IEC 61000-4-2 on its bus pins MAY be
used without an external protection device.

**Single-pair Ethernet.** The ``T1S`` and ``SPE`` signals swing around ``GND`` at the backplane connector, as the
pairs are AC coupled, so the ``SP3400`` is not suitable. Their protection devices MUST be bidirectional and qualified
according to the OPEN Alliance requirements for the respective PHY type. They are placed between the backplane
connector and the bus interface network, one per conductor.

**JM2 lanes.** The ``SP3400`` is suitable for USB 2.0, LVDS and other DC coupled signals up to ``5 V``. AC coupled
signals swinging below ``GND`` (e.g. single-pair Ethernet) need bidirectional protection devices as described above.

**Debug signals.** The series resistors and capacitors described in [debug signal protection](debug-signals.md) are
used in addition to the protection device.
