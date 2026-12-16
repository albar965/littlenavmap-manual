|Add Range Rings| Range Rings
---------------------------------------------

*Little Navmap* can display a set of range rings attached to a navaid or at any place on
the map.

See :doc:`MAPMARKER` for general information about marker editing and :doc:`MAPFPEDIT` for
information on the drag and drop edit mode you can use to move markers.

Attaching range rings to a navaid will show its ident and, if available, its frequency
in the range ring labels.

Right-click in the map, flight plan table, airport, navaid or userpoint
search result table and select :ref:`show-range-rings`.

This will show a dialog where you can customize the range rings.

Range rings can be removed by right click on the hotspot in the center on the map and selecting
:ref:`delete-feature`.

All range rings can be removed by selecting :ref:`remove-all-map-markers` or :ref:`remove-range-rings`
in the menu ``Markers`` or or by using ``File`` -> :ref:`reset-for-new-flight`.

See :ref:`user-features-legend` for details about the displayed numbers in the pattern.

Create Range Rings
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Opens a dialog which allows to set the parameters for one or more range rings.

The dialog window contains the following input fields:

- ``Range ring radii``: Radii for the ranges. A ring and an attached label is drawn for each number.
  A maximum of 10 values from 0.01 to 10,600 NM can be entered.
- ``Aircraft range``: Displays one range ring for the aircraft endurance based on the current aircraft performance profile.
  The endurance is static and does not change with current user aircraft parameters.
  It is calculated from usable fuel, cruise fuel flow, true airspeed at cruise, reserve fuel and contingency fuel as set in the :doc:`AIRCRAFTPERF` file.
  See also :ref:`show-aircraft-endurance-map` for another way to display a dynamic range based on actual user aircraft parameters like fuel on board.
- ``Label``: An additional label which is attached to the rings.
- ``Line Color``: Color for range rings and labels.
- ``Latitude and Longitude``: Prefilled with the coordinates at the click spot but can be changed freely.
  See :doc:`COORDINATES` for supported formats. The label below shows the translated coordinates as selected in the
  options dialog on page :ref:`options-page-units` or an error message.
- ``Help``: Shows this help page in the online user manual.
- ``Reset``: Resets all options like color back to default.
- ``Ok``: Closes dialog and adds the marker. The dialog keeps all settings.
- ``Cancel``: Closes the dialog without adding a marker and discards all settings.
- ``Do not show this dialog when using "Shift+Click" in the map and use settings as above.``:
  Select this checkbox to skip the dialog window in the future. This will use the set label, color and other parameters
  for all range rings. You can disable this again when editing a range ring.

.. figure:: ../images/range_rings.jpg

  Range rings dialog.


.. figure:: ../images/range_rings_map.jpg

  A label indicates the radius of each ring and tooltip shown at center hotspot.


.. |Add Range Rings| image:: ../images/icon_rangerings.png
