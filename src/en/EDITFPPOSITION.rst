Edit Flight Plan Position
-------------------------

This dialog allows to edit a user defined flight plan position that was
added with |Add Position to Flight Plan| :ref:`add-position-to-flight-plan` or |Append Position
to Flight Plan| :ref:`append-position-to-flight-plan`.

The dialog window does not block the main application, saves and updates changes automatically.

Note that all fields are saved only without limitations when using the *Little Navmap* LNMPLN
format (:ref:`flight-plan-formats-lnmpln`).
Other flight plan export formats will only save the truncated ident or a coordinate.

A flight plan position can be edited with :ref:`edit-feature` in the map context menu
or in the flight plan table by pressing ``Ctrl+E`` after selecting the table cell. Double click on
the remarks field to edit the content inline within the table.

.. important::

  Keep in mind that all information entered here is lost if the flight plan position is removed or a
  new flight plan is calculated crossing the edited flight plan position (:doc:`ROUTECALC`).

  Undo the change from the menu ``Flight Plan`` if you accidentally lost changes.

.. note::

  Waypoints using the default format ``WP`` plus number (e.g. ``WP0`` or ``WP99``) are automatically
  renumbered by *Little Navmap* to reflect the flying order in the flight plan.

  Changing the name will disable the renumbering for a waypoint.

Ident
~~~~~

The ident which is shown on the map, in the flight plan table and in exported flight plan formats,
if supported.

I recommend to use a short identifier consisting only of uppercase characters and no spaces or special characters.
Otherwise this is a free text field.

Region
~~~~~~~

I recommend to use the two-letter code for ICAO region, like ``EN`` for Norway or ``LI``
for Italy. Leave this field empty if unknown.
The region is shown in map tooltip and flight plan table tooltip.
Otherwise this is a free text field.

Name
~~~~

Free text field.
Shown in map tooltip and flight plan table tooltip.

Remarks
~~~~~~~

Free multi line text field. Shown in abbreviated form in the :ref:`flight-plan-table` ``Remarks``
column and the column's tooltip as well as in the map tooltip.

See :doc:`REMARKS` for more information.

Latitude and Longitude
~~~~~~~~~~~~~~~~~~~~~~~

You can also edit the coordinates directly in this dialog besides using
the drag and drop method :doc:`MAPFPEDIT`. This can
be useful if you'd like to add waypoints with well known coordinates
like visual reporting points.

The tooltip of the coordinate input field shows the available formats.
Hover the mouse over the input field to see the tooltip.

The country is shown to avoid mistakes like swapped latitude and longitude values.

See :doc:`COORDINATES` for more information.

.. figure:: ../images/edit_flightplan_waypoint.jpg

  Editing a user defined flight plan position. Also showing abbreviated tooltip in flight plan table.

.. |Add Position to Flight Plan| image:: ../images/icon_routeadd.png
.. |Append Position to Flight Plan| image:: ../images/icon_routeadd.png

