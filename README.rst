======================================
nwDaq-R3 subrack platform
======================================

The nwDaq-R3 is the third revision of a modular subrack platform, designed to accommodate remote data
acquisition and logging devices in the form of plug-in units. Compliant with the IEC 60297-3 standard,
it leverages widely available components from multiple manufacturers and distributors.

This open specification is released under a permissive license, encouraging the development of compatible
devices that can help us better understand and protect our environment. By making it easy to measure and
gather data, we aim to promote a safer and more sustainable world for everyone.

Building
==================

The specification is authored in Markdown in ``doc/`` and built with `Zensical <https://zensical.org/>`_
into a browsable HTML site, and with pandoc + WeasyPrint (driven by the ``SConstruct``) into a single PDF.
Required: ``pandoc``, ``qrencode`` and the Python packages listed in ``requirements.txt``.

.. code-block:: sh

   python3 -m venv venv && . venv/bin/activate
   pip install -r requirements.txt

   zensical build   # HTML site in build/
   zensical serve   # ... or a live preview
   scons pdf        # single PDF in out/<version>/nwdaq-r3-<version>-doc.pdf
   scons doc        # both the HTML site and the PDF

The published HTML version is available at https://doc.nwdaq.com/r3/.



Copying
====================

© 2024 Marek Koža <qyx@krtko.org>

This work is licensed under Creative Commons Attribution-ShareAlike 4.0 International.
To view a copy of this license, visit https://creativecommons.org/licenses/by-sa/4.0/


