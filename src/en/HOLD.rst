|Holding Icon| Holdings
-----------------------

*Little Navmap* can display a holding pattern attached to a navaid or at any place on
the map.

See :doc:`MAPMARKER` for general information about marker editing and :doc:`MAPFPEDIT` for
information on the drag and drop edit mode you can use to move markers.

Attaching a holding to a navaid will use the magnetic declination of the navaid and show its ident
in the holding label. See also :doc:`MAGVAR` for more information about magnetic declination.

Right-click in the map, flight plan table, airport, navaid or userpoint
search result table and select :ref:`add-holding-map`.

This will show a dialog where you can customize the holding.

Attaching a holding to a navaid will show its ident and, if available, its frequency in the label.

A holdings can be removed by right click on
the hotspot (triangle) at the holding fix on the map and selecting
:ref:`delete-feature`.

All holdings can be removed by selecting :ref:`remove-all-map-markers` or :ref:`remove-holdings`
in the menu ``Markers`` or or by using ``File`` -> :ref:`reset-for-new-flight`.

See :ref:`user-features-legend` for details about the displayed numbers in the pattern.

Create Holding
~~~~~~~~~~~~~~

**Dialog input and selection fields:**

- Dialog header: Shows navaid name and ICAO ident or coordinates if holding is not attached to a navaid.
- ``Turn direction``: Select to choose between left or right turn.
- ``Course``: Course of the inbound (towards fix) leg of holding in magnetic degree.
- ``Speed``: Intended holding speed. Used together with time to calculate holding size.
- ``Time``: Time of the straight legs in the holding. Used together with speed to calculate holding size.
- Label ``Straight section length``: Calculated length of the straight inbound and outbound sections.
- Label ``Total time to complete``: Total time to complete one holding.
- ``Altitude``: Altitude to display at the holding.
- ``Color``: Color of the holding lines and labels. The color selection dialog also allows to
  change the transparency of the holding lines.
- ``Help``: Shows this help page in the online user manual.
- ``Ok``: Closes dialog and adds the marker. The dialog keeps all settings.
- ``Cancel``: Closes the dialog without adding a marker and discards all settings.

.. figure:: ../images/holding_dialog.jpg

  Holding dialog for VORDME ``RID``.

.. figure:: ../images/holding.jpg
  :scale: 50%

  Holding at VORDME ``RID``. Inbound label shows
  inbound magnetic course, holding time and navaid ident. Outbound track
  has outbound magnetic course, speed and altitude as label. While filled
  triangle is the hotspot and holding fix. *Click image to enlarge.*

.. |Holding Icon| image:: ../images/icon_hold.png

