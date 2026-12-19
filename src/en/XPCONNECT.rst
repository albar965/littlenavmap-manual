Little Xpconnect
------------------------

*Little Navmap* connects to X-Plane using the *Little Xpconnect*
X-Plane plugin which has to be installed in X-Plane.

The *Little Xpconnect* plugin is included in the *Little Navmap* installation folder and the Zip archive.
You can always find the latest, correct and matching version in the *Little Navmap* installation directory.

The plugin is 64-bit only and is available for Windows, macOS (ARM and Intel) and Linux and can
be used in both X-Plane 11 and X-Plane 12.

**See** :ref:`xpconnect-installation` **below for installation instructions.**

Local connection scenario
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

+------------------------------------------------+
| Windows, Linux or macOS Machine                |
+------------------------------------------------+
| X-Plane ► Little Xpconnect ► Little Navmap     |
+------------------------------------------------+

Network scenario for X-Plane using the Little Xpconnect plugin and the Little Navconnect agent
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

+------------------------------+-------------------+-------------------+
| Windows, Linux or            |                   | Windows, Linux or |
| macOS Machine                |                   | macOS Machine     |
+------------------------------+-------------------+-------------------+
| X-Plane ► Little Xpconnect ► | ► Local Network ► | ► Little Navmap   |
+------------------------------+-------------------+-------------------+

Menu
~~~~~~~~~~~~~~~~~~~~

The plugin adds a sub-menu ``Little Xpconnect`` to the X-Plane menu ``Plugins`` which
contains the following menu items:

- ``Fetch AI``: Enable or disable the fetching of AI aircraft and
  ships (carrier and frigate). Disable AI fetching if you see
  stutters or performance degradation within X-Plane when using the plugin.
- ``Load AI Aircraft Information``: Xpconnect tries to load additional information
  from related ``.acf`` files. This is done in background and does not cause stutters
  or hesitations. You can disable this function if you see problems. Only limited
  information is available for AI and multiplayer if disabled.
- ``Fetch Rate 50 ms`` to ``Fetch Rate 500 ms``: Xpconnect will get all aircraft
  parameters at this rate. Lower values result in smoother aircraft movement (see more below) but
  may induce stutters or decrease performance in X-Plane.

The changes are applied immediately and are saved on exit.

Note that the settings are shared between all plugin installations on the same computer.

Note that the fetch rate affects only the rate of which *Little Xpconnect* gets the data from X-Plane.
This can affect X-Plane performance, especially when using large amounts of AI aircraft.

The option ``Update Time Interval`` in :ref:`connect-options` in the *Little Navmap* connect dialog
window defines the rate *Little Navmap* fetches the data from the plugin.
This affects *Little Navmap* performance and fluidity of the aircraft updates together with the
setting ``Simulator aircraft updates`` in the options dialog on page :ref:`options-page-simulatoraircraft`.

It is recommended to keep both update rates equal and not lower than 100 ms.

Compatibility Error
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If a pop up window says that versions are not compatible and and upgrade of *Little Xpconnect* is needed:
  Quit X-Plane and reinstall the new plugin from *Little Navmap* menu ``Tools``.

If the latest *Little Xpconnect* plugin is installed:
  There is probably an old version of Little Xpconnect installed wrongly somewhere in your X-Plane
  plugins path. Quit X-Plane and reinstall the new plugin from *Little Navmap* menu ``Tools``. The installation
  will be checked by *Little Navmap*.

.. _xpconnect-installation:
.. _xpconnect-auto-installation:

Installation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Install the plugin from the *Little Navmap* menu ``Tools``
using the menu item :ref:`install-xpconnect` or
manually by copying it from the *Little Navmap* installation directory. The installation from ``Tools``
is highly recommended since it also checks for previous broken installations.

Note that the plugin will be installed in the currently selected X-Plane instance as selected in
:ref:`scenery-library-menu`.

**macOS users:** Read below for :ref:`clear-macos-quarantine`.

.. important::

  You can choose to let *Little Navmap* delete these directories or files, but in any case, check if
  these are really installations of *Little Xpconnect* to avoid data loss.

  Also do not download the plugin manually. The latest version is included in the download archive of *Little Navmap*.

.. _macos:

.. _clear-macos-quarantine:

Clearing the Quarantine Flag on macOS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You have to remove the quarantine flag from the plugin before installing it.
Otherwise X-Plane will silently not load the plugin. The best way is to remove quarantine from the
whole downloaded *Little Navmap* folder before installing *Little Xpconnect*. Using the procedure
below ensures that the plugin is also cleared before installation.

.. include:: include/MACOSQUARANTINE.rst

The installation was successful if you can see the menu ``Little Xpconnect`` in the X-Plane plugins menu.

You have to repeat this procedure each time you update *Little Xpconnect*.


Files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Plugin creates a log file which can be found in

-  ``C:\Users\YOURUSERNAME\AppData\Local\Temp\abarthel-little_xpconnect.log`` for Windows,
-  ``/tmp/abarthel-little_xpconnect.log`` for Linux and
-  ``/var/folders/RANDOMIZED_DIRECTORY_NAME/abarthel-little_xpconnect.log`` for macOS.

Additionally a settings file is created which can be found in

-  ``C:\Users\YOURUSERNAME\AppData\Roaming\ABarthel\little_xpconnect.ini`` for Windows,
-  ``$HOME/.config/ABarthel/little_xpconnect.ini`` for Linux and macOS.

The settings can also be changed using the configuration file ``little_xpconnect.ini``.

.. code-block:: ini
  :caption: Little Xpconnect configuration file

  [Options]
  FetchAiAircraft=true     # Same as "Fetch AI" in plugin menu.
  FetchAiAircraftInfo=true # Same as "Load AI Aircraft Information" in plugin menu.
  FetchRateMs=200          # Data will be fetched from X-Plane every 200 milliseconds. Same as "Fetch Rate" in plugin menu.
  FetchRate=200            # Old obsolete value. Will be deleted on start.


