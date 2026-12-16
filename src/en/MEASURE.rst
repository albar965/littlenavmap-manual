|Measure Distance from here| Measure Distance
---------------------------------------------

See :doc:`MAPMARKER` for general information about marker editing and :doc:`MAPFPEDIT` for
information on the drag and drop edit mode you can use to move markers.

Draw a measurement line after selecting :ref:`measure-gc-distance-from-here` in the map context menu
or doing a ``Ctrl+Click`` in the map. Release the mouse button to fix the line. This will show a dialog
where you can customize the measurement line.

You can use the keyboard, mouse wheel or the map overlays to scroll and
zoom while dragging a line.

Right-click, press the ``Esc`` or click outside of the map window to
cancel the measurement line editing.

Click and drag on any end of the line to move it with the drag and drop edit mode enabled.

Measurement lines use nautical miles, kilometers or statue miles as
unit depending on settings in option page :ref:`options-page-units`.
Feet or meter will be added as unit if the lines are short enough.

A great circle gives the shortest distance from point to point on earth
but does not use a constant course. For that reason the measurement line
will show two course values and look like a bow on the map projection Mercator (:ref:`map-projection`).
One label for the start course and one label for the end course
if they are different. Short lines have mostly equal start and end course.

A measurement line starting at a VOR, VORDME, VORTAC or TACAN takes the calibrated declination of
the navaid to calculate the magnetic course. See also :doc:`MAGVAR` for more information about magnetic declination.

Attaching a measurement line to a navaid will show its ident and, if available, its frequency
in the label.

All measurement lines can be removed by selecting :ref:`remove-all-map-markers` or :ref:`remove-measurement-lines`
in the menu ``Markers`` or or by using ``File`` -> :ref:`reset-for-new-flight`.

See :ref:`user-features-legend` for details about the displayed numbers in the pattern.

Create Measurement Line
~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Dialog input and selection fields:**

- Dialog header: Shows navaid name and ICAO ident or coordinates if line is not attached to a navaid.
- ``Label``: Use a fixed custom label or leave this field empty to use the navaid or airport name at the source.
- ``Color``: Color of the measurement lines and label. The color selection dialog also allows to
  change the transparency of the holding lines.
- ``Help``: Shows this help page in the online user manual.
- ``Reset``: Resets all options like color back to default.
- ``Ok``: Closes dialog and adds the marker. The dialog keeps all settings.
- ``Cancel``: Closes the dialog without adding a marker and discards all settings.
- ``Do not show this dialog when using "Ctrl+Click" in the map and use color and label as above.``:
  Select this checkbox to skip the dialog window in the future. This will use the set label and color
  for all lines. You can disable this again when editing a measurement line.

.. figure:: ../images/measurement.jpg

  A measurement line with all labels enabled starting at VOR ``HMM`` (not shown on the right).
  Labels shown are navaid ident and frequency, magnetic start and end course, true start and end course, distance and VOR radial.
  Tooltip with cross mouse cursor at the hotspot.

.. |Measure Distance from here| image:: ../images/icon_distancemeasure.png
