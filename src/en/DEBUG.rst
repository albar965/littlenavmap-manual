Debug Menu
---------------------

This enables debug functions that allow you, for example, to simulate aircraft movements,
display internal structures in the log, and much more.

Only for testing. Use these functions at your own risk.

Enable
~~~~~~~~~

Close *Little Navmap* and open the file ``little_navmap.ini`` which is stored in the :ref:`settings-directory`.

Look for a section ``[Options]`` and a key ``DebugMenu``. Add the key if it is missing.

Set the key value to ``true``, so that it looks like:

.. code-block:: ini

  [Options]
  ...
  DebugMenu=true
  ...

``...`` denotes other keys.

This will instruct *Little Navmap* to add extra menu items in the help menu.

Debug Menu Items
~~~~~~~~~~~~~~~~~~~~~

Find these in the main menu ``Help``.

DEBUG - Dump Route
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Print the whole internal route structure to the log file (:ref:`files-log`).

DEBUG - Dump flightplan
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Print the internal flight plan structure to the log file (:ref:`files-log`).

DEBUG - Force check updates
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Shows the update notification regardless if an update is available or not.

DEBUG - Reload flight plan
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Load the current plan again.

DEBUG - Open flight plan in editor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Open the current flight plan file in the default text editor.

DEBUG - Open perf in editor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Open the current aircraft performance file in the default text editor.

DEBUG - Dump map layers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Print a copy of the ``maplayers.xml`` configuration into the log (:ref:`customize-formats-level`).

DEBUG - Reset update timestamp to -2 days
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Forces to check for updates again. Tests update handler and display.

DEBUG - Restart application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Restart the program. Same as the restart requests after option changes.

DEBUG - Crash by throwing an exception, DEBUG - Crash with a segment violation and DEBUG - Crash with an assert
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Crashes the program after a question dialog. Used to test the crash handler.

DEBUG - Enable aircraft movement with mouse
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Creates a simulated aircraft while pressing ``Ctrl+Shift`` that can be moved on the map.
Mouse wheel increases and decreases altitude. ``Ctrl+Alt+Shift`` creates a helicopter.

Used to test progress and performance collection without simulator.

DEBUG - Multiexport Drag and Dropped Flight Plans
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Used to test all flight plan export functions.
Exports each LNMPLN flight plan file from a list of multiple files dropped into the main window.

DEBUG - Show paint performance
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Shows a map overlay that displays render time and layer configuration options for various map display features.
