Edit Flight Plan Remarks
-------------------------

This dialog allows to add a remark to any flight plan waypoint which is not an alternate and not a
part of a procedure.

The dialog window does not block the main application, saves and updates changes automatically.

The information entered here is saved with the flight plan in the *Little Navmap* LNMPLN
format (:ref:`flight-plan-formats-lnmpln`).

A flight plan position can be edited with :ref:`edit-feature` in the map context menu
or in the flight plan table by pressing ``Ctrl+E`` after selecting the table cell. Double click on
the remarks field to edit the content inline within the table.

.. important::

  Keep in mind that all information entered here is lost if the flight plan position is removed or a
  new flight plan is calculated crossing the edited flight plan position (:doc:`ROUTECALC`).

  Undo the change from the menu ``Flight Plan`` if you accidentally lost changes.

Header
~~~~~~~

The dialog header shows the navaid type, name and region.

Remarks
~~~~~~~

Free multi line text field. Shown in abbreviated form in the :ref:`flight-plan-table` ``Remarks``
column and the column's tooltip as well as in the map tooltip.

See :doc:`REMARKS` for more information.

.. figure:: ../images/edit_flightplan_remarks.jpg

  Editing remarks for a flight plan waypoint. Also showing abbreviated tooltip in flight plan table.

.. |Add Position to Flight Plan| image:: ../images/icon_routeadd.png
.. |Append Position to Flight Plan| image:: ../images/icon_routeadd.png

