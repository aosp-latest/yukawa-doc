Documentation sources
=====================

This host the documentation sources for Khadas Android SDK maintained by BayLibre.
The generated HTML pages can be viewed `here <https://baylibre.pages.baylibre.com/amlogic/atv/doc/>`_

Build instructions
------------------

Using python3, do:

.. code-block:: console

   $ pip3 install -U sphinx sphinx-rtd-theme sphinx-prompt sphinx-multiversion

Then rebuild the current version with:

.. code-block:: console

   $ make html

To build the documentation for all available Android versions use:

.. code-block:: console

   $ make multiversion

This will use [sphinx-multiversion](https://holzhaus.github.io/sphinx-multiversion/master/index.html),
which tracks the branch matching ``yukawa-android-XX``. If you want to see your local
changes, make sure to commit them and have a ``yukawa-android-XX`` branch pointing
to it.

The build output is located in ``build/``. Open it with:

.. code-block:: console

   $ xdg-open build/index.html


Tips and tricks
---------------

To find a reference to another section, use:

.. code-block:: console

   $ python -m sphinx.ext.intersphinx build/yukawa-android-XX/objects.inv
