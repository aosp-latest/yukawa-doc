Documentation sources
=====================

This host the documentation sources for Khadas Android SDK maintained by BayLibre.
The generated HTML pages can be viewed `here <https://baylibre.pages.baylibre.com/amlogic/atv/doc/>`_

Build instructions
------------------

Using python3, do:

.. code-block:: console

   $ pip3 install -U sphinx sphinx-rtd-theme sphinx-prompt


Then rebuild with:

.. code-block:: console

   $ make html

The build output is located in ``build/html/``. Open it with:

.. code-block:: console

   $ xdg-open build/html/index.html


Tips and tricks
---------------

To find a reference to another section, use:

.. code-block:: console

   $ python -m sphinx.ext.intersphinx build/html/objects.inv
