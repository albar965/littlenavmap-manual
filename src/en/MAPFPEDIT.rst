Map Drag and Drop Edit Mode
-------------------------------

This mode enables drag and drop editing of markers, flight plan legs, flight plan waypoints and userpoints.

You can move features, add new waypoints to the flight plan or move flight plan waypoints.

The drag and drop edit mode can be enabled in the main menu ``Map`` -> :ref:`view-map-drag-and-drop` or
in the map context menu item :ref:`map-drag-and-drop`.

Click on the hotspot of a feature and hold the mouse button to move it. Release to place it.
Press ``Esc`` or the right mouse button to cancel.

You can use the keyboard or the mouse wheel to scroll and zoom while moving any feature.
See :ref:`mouse-clicks-legend` and :ref:`key-commands-legend`.

Markers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Note that airport traffic patterns and MSA sector diagrams cannot be moved on the map.

Range Rings
^^^^^^^^^^^^^^^^^

Click on the center of a range ring to move it. Drop it on a navaid or airport to attach the range ring to it.

If the label of the range ring is empty it will take the ident and frequency/channel if available.
Otherwise it will keep the label assigned by the user.

Measurement Lines
^^^^^^^^^^^^^^^^^

Click on one of the line ends move the end. Drop the start of the line on a navaid or airport to attach it.

If the label of the measurement line is empty it will take the ident and frequency/channel if available and also
use the calibrated declination of a VOR, VORDME or VORTAC.

Holdings
^^^^^^^^^^^^^^^^^

Click on the hotspot (triangle) on the map at the holding fix
to move the holding. Drop it with the hotspot on a navaid or airport to attach it.

The holding will use the calibrated declination of a VOR, VORDME or VORTAC if attached to it.

Userpoints
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Click on the center of userpoint icon on the map to move it.
Not that the cursor cross shows the new position and not the icon which is shown on the bottom right of the cursor.

Flight Plan
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Always select departure and destination first if you would like to build
you flight plan manually using drag and drop. This will connect both points with a great
circle line. Based on this line you can start to add navaids to your
flight plan.

Note that selecting airways is not possible.

The cursor will change into a cross |Cursor Cross| if a flight plan line or waypoint is below the mouse cursor.

The following functionality is available:

- **Click and hold on a flight plan leg:** Starts editing and adds a new waypoint depending on where the next click is done:

  - **On a single airport and navaid:** Object is inserted into the flight plan segment.
  - **On multiple airports or navaids:** A menu pops up that allows you to select the object to be inserted.
  - **No airport and no navaid:** A user defined position is inserted into the flight plan.

- **Click and hold on a waypoint:** Starts editing and replaces the selected waypoint with an object depending on where you click next:

  - **On a single airport and navaid:** Object replaces the selected waypoint.
  - **On multiple airports or navaids:** A menu pops up that allows to pick the object that should replace the selected waypoint.
  - **No airport and no navaid:** A user defined position replaces the waypoint.

- **Click and hold on departure or destination:** Replaces the departure or destination with an object depending on where you click next:

  - **On a single airport:** Airport replaces the departure or destination.
  - **On a navaid:** Object replaces departure or destination which results in an invalid flight plan. The flight plan can be saved and
    loaded (a warning will be shown) but is unusable by the flight simulator.
  - **On multiple airports or navaids:** A menu pops up that allows to select the object that replaces departure or destination.
  - **No airport and no navaid:** A user defined position replaces the waypoint resulting in an invalid flight plan.

- **Right-clicking, pressing the** ``Esc`` **or any click outside of the map window:** Cancel current operation.

**Limitations if procedures are used:** You can not add navaids in or
between procedures, nor can you delete procedure legs. The cursor will
not change shape when you hover over a procedure. The following is not
allowed:

- Add a waypoint between departure airport and SID.
- Add a waypoint between STAR or approach and destination airport.
- Add a waypoint between STAR and approach or transition.
- Move or remove the first or last waypoint of a procedure.

All departure or destination procedures are removed if the departure or
destination airport is moved or replaced. The same applies if waypoints
are inserted before or appended after departure or destination.

.. figure:: ../images/fpedit.jpg

  Inserting a navaid into a flight plan leg by
  clicking and moving the leg line. A tool tip for the navaid is shown.

.. figure:: ../images/fpedit2.jpg

  Replacing VOR ``TRA`` in the flight plan with another
  one by simply clicking and moving the waypoint ``TRA`` onto ``KLO``. A selection
  menu pops up for disambiguation.

.. |Cursor Cross| image:: ../images/cursorcross.png
.. |Cursor Move| image:: ../images/cursormove.png

