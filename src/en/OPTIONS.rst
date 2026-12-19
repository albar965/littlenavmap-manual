|Options| Options
------------------------

.. "startupandupdates" "Startup and Updates" ":/littlenavmap/resources/icons/littlenavmap.svg"
.. "userinterface" "User Interface" ":/littlenavmap/resources/icons/statusbar.svg"
.. "displayandtext" "Display and Text" ":/littlenavmap/resources/icons/copy.svg"
.. "units" "Units" ":/littlenavmap/resources/icons/units.svg"
.. "files" "Files" ":/littlenavmap/resources/icons/fileopen.svg"
.. "mapnavigation" "Map Navigation" ":/littlenavmap/resources/icons/mapnavigation.svg"
.. "maptooltipsandclicks" "Map Tooltips and Clicks" ":/littlenavmap/resources/icons/mapclick.svg"
.. "mapdisplay" "Map Display" ":/littlenavmap/resources/icons/mapfont.svg"
.. "mapdisplayairports" "Map Display Airports" ":/littlenavmap/resources/icons/mapdisplay.svg"
.. "mapdisplayfeatures" "Map Display Features" ":/littlenavmap/resources/icons/mapdisplaynavaid.svg"
.. "mapflightplan" "Map Flight Plan" ":/littlenavmap/resources/icons/mapdisplayflightplan.svg"
.. "mapaircrafttrail" "Map Aircraft Trail" ":/littlenavmap/resources/icons/aircrafttrail.svg"
.. "mapuser" "Map User" ":/littlenavmap/resources/icons/mapdisplay2.svg"
.. "mapoptions" "Map Options and Labels" ":/littlenavmap/resources/icons/mapdisplaylabels.svg"
.. "mapthemes" "Map Themes" ":/littlenavmap/resources/icons/map.svg"
.. "mapkeys" "Map Theme Keys" ":/littlenavmap/resources/icons/mapdisplaykeys.svg"
.. "maponline" "Map Online" ":/littlenavmap/resources/icons/airspaceonline.svg"
.. "elevationprofile" "Elevation Profile" ":/littlenavmap/resources/icons/profiledock.svg"
.. "elevationdata" "Elevation Data" ":/littlenavmap/resources/icons/profiledata.svg"
.. "simulatoraircraft" "Simulator Aircraft" ":/littlenavmap/resources/icons/aircraft.svg"
.. "flightplan" "Flight Plan" ":/littlenavmap/resources/icons/route.svg"
.. "weather" "Weather" ":/littlenavmap/resources/icons/weather.svg"
.. "weatherfiles" "Weather Files" ":/littlenavmap/resources/icons/weatherurl.svg"
.. "onlineflying" "Online Flying" ":/littlenavmap/resources/icons/aircraft_online.svg"
.. "webserver" "Web Server" ":/littlenavmap/resources/icons/web.svg"
.. "scenerylibrarydatabase" "Scenery Library Database" ":/littlenavmap/resources/icons/database.svg"
.. "advanced" "Advanced" ":/littlenavmap/resources/icons/settings.svg"

This options dialog contains the most important settings to change program behavior, map display and more.

Further customization for tables and information displays can be done in menu ``Tools`` using the items below:

- :ref:`aircraft-progress-display-mapgrid`
- :ref:`aircraft-progress-display-help`
- :ref:`aircraft-progress-display-overview`
- :ref:`elevation-profile-display-options`
- :ref:`aircraft-progress-display-options`
- :ref:`flight-plan-table-display-options`.

The button ``Restore Defaults`` restores only the options of this dialog
back to default. Other settings like map display, table views or dock
window positions are not affected. You can press ``Cancel`` to close the
dialog and undo this action.

To reset all saved settings completely see :ref:`reset-and-restart`.

The following chapters give a brief description of each page.

Using the help button in the options dialog window jumps directly to the related chapter for a page.

.. tip::

  Most options are self-explaining and tooltips contain more information often.
  Hover the mouse over a button or input field for a more detailed description.

  You can immediately check the effect of your changes on the map display
  by moving the options dialog to the side and pressing ``Apply``.

.. note::

  If you use Apple **macOS**: The menu entry which is referenced as ``Tools`` -> :doc:`OPTIONS`
  in this manual for Windows and Linux can be found in the application menu at ``Little Navmap`` ->
  ``Preferences`` on macOS.

.. _options-pages:

Pages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This dialog consists of several pages with configuration options that
can be selected in the list on the left side. Each entry in the page
list has a tooltip for easier navigation.

.. note::

  Note that scroll bars can show up at the right or the bottom of an options page.
  Scroll down or resize the dialog window to see hidden options.
  See :ref:`ui-scrollarea`.

.. _options-search:

Search
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can search through all options pages using the input field on the top left.
Searching reduces the visible pages to the
ones containing the search text. Matching labels and buttons are highlighted on each page.

Up to three words can be searched for. Partial matches are highlighted.

You can also directly change settings in this view mode without cancelling the search.

.. figure:: ../images/optionssearch.jpg
  :scale: 70%

  Searching for term ``user aircr`` finding all fields containing ``user aircraft``. *Click image to enlarge.*

.. _options-hints:

Hints
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hints prefixed with a light bulb in the options dialog give more important information.

Some hints contain blue underlined links which directly open the related page. Bold text is still an important
note like **Restart required**.

.. figure:: ../images/optionshint.jpg

  An important message in **bold text** plus a hint.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-startupandupdates:

|Startup and Updates Icon| Startup and Updates
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Allows to customize what should be loaded and shown on startup of *Little Navmap*.

Disable options to have a clean user interface after startup or leave options checked to
be able to continue where you left the program.

.. _load-last-flight-plan:

Load last used flight plan
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This function allows to restore the last saved or edited flight plan on startup.

Selected
  The last saved flight plan file or the last edited flight plan will be reloaded on startup.

  You can exit *Little Navmap* without saving a new plan. All changes will be saved to a
  temporary file in the settings directory and are restored on next startup.

  *Little Navmap* will not ask to save an already saved but changed plan on exit.
  The changes and the last saved file will be restored on next startup.

Not selected
  The last saved flight plan will not be reloaded on startup.

  *Little Navmap* will ask to save a plan on exit if it has been changed.

.. _update-check:

Update Check
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You can also configure the frequency of the automatic update check and
channels. See chapter :doc:`UPDATE` for more information.

.. important::

  Always update *Little Navmap* to the latest version which usually contains many improvements and bug fixes.
  Older versions are not supported.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-userinterface:

|User Interface Icon| User Interface
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page contains options to force the program language and locale
settings (number, date and time formats) to English if you do not want
to use a translated user interface.

Language
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Allows to choose the language freely among the supported translations. Note that some translations
are incomplete which might result in a mix of English and translated phrases in the user interface.

*Little Navmap* will ask for a restart.

Use English number and date formats
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Force English number (``.`` as decimal separator and ``,`` as thousands separator) and date formats
independent of the language setting.

*Little Navmap* will ask for a restart.

.. _raise-on-related:

Open and raise related windows on actions. Show flight plan after opening file, for example
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This will open related windows and raise tabs on actions like
opening files, modifying the flight plan and other operations.

This can he helpful for new users.

Raise and activate docking windows when moving the mouse over it
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Raises dock windows when hovering the mouse over it. This can be helpful if you have multiple floating
dock windows opened. See also :doc:`DOCKWINDOWS`.

Raise and activate the main program window when moving the mouse over it
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Raises the main window of *Little Navmap* when hovering the mouse over it.
This will steal the focus of other programs and activate *Little Navmap* which might cause unwanted effects.
Try this out before using it.

See also :doc:`DOCKWINDOWS`.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-displayandtext:

|Display and Text Icon| Display and Text
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Various user interface related settings.

User Interface Font
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You can change the font for the whole user interface of *Little Navmap*.

The font for map display can be set separately on page :ref:`options-page-mapdisplay` and for
the elevation profile on page :ref:`options-page-elevationprofile`.

.. note::

  *Little Navmap* remembers the size of dialog windows. In some cases you have to resize dialog windows
  after changing to a larger font to see all content.

  See :ref:`ui-scrollarea`.

.. warning::

  Keep in mind that using a wrong or too large font can result in display issues or
  performance degradation.

.. _options-freetype:

Use FreeType font engine on Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This option is only available on Windows.

Disable this if you think the overall appearance of text in *Little Navmap* on Windows is blurry.
Enabling this option results in better and faster text display on the map, especially for rotated labels.

But as a result, the text will appear slightly blurred throughout the whole application.
Deselect this to avoid the slightly blurred text in menus and application windows.

*Little Navmap* will ask for a restart.

.. _options-tooltips:

Show tooltips in whole application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Enables tooltips for the whole application except for the map window which
has separate settings on page :ref:`options-page-maptooltipsandclicks`.

.. _options-tooltips-hints:

Add hints to tooltips and show tooltips for links
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Adds small extra messages to the top of tooltips for new users. Also enables or disable tooltips for
blue underlined links in the program showing the related action like ``Show airport on the map``.

Text Size
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Change default text size scale in percent for various information displays and tables.

.. tip::

  You can temporarily resize the text in information windows by using ``Ctrl+Wheel``.
  This change is not saved.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-units:

|Units Icon| Units
~~~~~~~~~~~~~~~~~~

You can change all units that are used by *Little Navmap* on this page
between nautical, imperial and metric. Mixed settings like Meter for
altitude and Nautical Miles for distance are possible.

- ``Show other fuel units too``: Shows kilogram and liter as small text
  besides main units if lbs and gallon are selected and vice versa.
  This is applied only to the most important fuel values like block and
  trip fuel, for example.
- ``Show true course and heading besides magnetic course in information displays``:
  Add true heading as small text besides magnetic heading displays.
  This applies to information, progress as well as map display (traffic
  patterns and holds).

.. note::

  See :ref:`signed-decimal-coordinates` for more information when using ``Latitude and Longitude with sign``
  or ``Longitude and Latitude with sign`` since these modes also affect coordinate input.

  The format ``Degree, Decimal Minutes for Google`` is useful for input into Google Maps or Google Earth.

.. warning::

  Note that any numbers used in the program are not converted when
  changing units.

  That means that you will get a minimum altitude buffer
  of 1,000 meter after changing the setting ``Altitude and Elevation`` from
  feet to meter. This also applies to flight plan altitude. Therefore, do
  not forget to adapt these numbers after changing units.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-files:

|Files Icon| Files
~~~~~~~~~~~~~~~~~~~~~~~~

Various settings for loading and saving files.

Center flight plan or aircraft trail on the map after loading
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Zooms to the loaded plans or trails after loading from the menu ``File`` or after using
drag and drop from a file manager like Windows Explorer.

.. _flight-plan-avoid-overwrite:

Avoid overwriting Flight Plan with not matching departure and destination
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Check this option to avoid overwriting LNMPLN files with wrong flight plans after changing,
departure, destination or any other parameter used in the flight plan file.

The dialog :ref:`save-flight-plan-as` will show up instead of overwriting
the current flight plan when you reverse the route, for example.

This will trigger ``Save as`` on every change that might affect the filename. ``Save as``
will pop up if you change the cruise altitude and it is a part of the filename, for example.
A change in the airport name (switching simulators) might also trigger it.

.. _flight-plan-pattern:

Pattern for default LNMPLN flight plan names
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Allows to customize the default file name which is proposed on first save
of LNMPLN files (:ref:`save-flight-plan` and :ref:`save-flight-plan-as`).

See :doc:`ROUTEEXPORTALL` for more information about how to customize the default
file names for other flight plan formats which can be exported.

Error messages and an example is shown below the input field.

This pattern applies to new filenames when saving LNMPLN flight plans.
The file suffix ``.lnmpln`` is added automatically.

The default value is ``PLANTYPE DEPARTNAME (DEPARTIDENT) to DESTNAME (DESTIDENT)``.

The input field falls back to the default if it is left empty or has errors.

The following variables are recognized:

-  ``PLANTYPE``: Text ``IFR`` or ``VFR`` depending on :ref:`flight-plan-type`.
-  ``DEPARTIDENT``: Departure airport ident
-  ``DEPARTNAME``: Departure airport name
-  ``DESTIDENT``: Destination airport ident
-  ``DESTNAME``: Destination airport name
-  ``AIRCRAFTTYPE``: ICAO aircraft designator like ``BE9L`` for a Beechcraft King Air C90.
-  ``CRUISEALT``: Cruise altitude in selected unit (meter or feet).

All variables have to be entered in upper case letters. Other characters are used as entered.

Short
'''''''''''''''

This button sets the flight plan file pattern to the short name ``DEPARTIDENT DESTIDENT``.

Example: ``EDDF LIRF.lnmpln``.

Long
'''''''''''''''''''

This button sets the flight plan file pattern to the long name ``PLANTYPE DEPARTNAME (DEPARTIDENT) to DESTNAME (DESTIDENT)``.

Example: ``IFR Frankfurt am Main (EDDF) to Fiumicino (LIRF).lnmpln``.

Full
'''''''''''''''''''

This button sets the flight plan file pattern to the long name
``PLANTYPE DEPARTNAME (DEPARTIDENT) to DESTNAME (DESTIDENT) AIRCRAFTTYPE CRUISEALT``.

Example: ``IFR Frankfurt am Main (EDDF) to Fiumicino (LIRF) BE58 30000.lnmpln``


.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapnavigation:

|Map Navigation Icon| Map Navigation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Contains all options for moving and zooming around in the map as well as zoom distances.

Three navigation modes are available:

- Click and drag map to move. The mouse wheel zooms to cursor position.
- Click map to center position. The mouse wheel zooms to the map center position.
- Use map areas for navigation. Click into the map to move or zoom. Useful when using touchscreens.

You can adjust performance opmizations while moving the map:

- ``High``: Full details and reload of all data while scrolling or zooming. Map movement can stutter when using this mode.
- ``Normal``: Full details while scrolling or zooming. Loading of map objects is delayed. Anti-aliasing,
  text rotation and other features are disabled while moving.
- ``Low``: Low details while scrolling or zooming. Loading of map objects is delayed and labels are omitted while moving.

Tooltips give more information about these.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-maptooltipsandclicks:

|Map Tooltips and Clicks Icon| Map Tooltips and Clicks
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Allows to set the clicks/tooltips for various map features as well as the click/tooltip sensitivity.
Hove the mouse over the buttons for more information.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapdisplay:

|Map Display Icon| Map Display
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can change the font for the map display separately from the whole application
(page :ref:`options-page-mapdisplay`). This applies to all map features.

The font for the elevation profile can be changed on page :ref:`options-page-elevationprofile`.

The map display scale factor allows to change the size of all symbols, line widths and more.
The scale factor for the web server can be set separately on page :ref:`options-page-webserver`.

Map shading options can be used to dim the map when using a dark user interface style from menu ``Window`` -> :ref:`window-styles`.
The darkness of the Earth shadow for the option ``View`` -> :ref:`show-sun-shading` can be set too.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapdisplayairports:

|Map Display Airports Icon| Map Display Airports
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page contains options for symbol sizes, text sizes and more for airports.

Shown labels and airport diagram features can be changed in the tree element at the bottom.
See :ref:`ui-tree` for more information about this type of input element.

Use the scroll bar on the right to see more hidden options at the bottom of the window.

``Symbol`` allows to adjust icon size of a feature type, ``Text`` can be used to adjust label size
independent of the symbol, ``Text Background`` places the labels in a white rectangle if
selected.

Change colors by clicking on the colored buttons.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapdisplayfeatures:

|Map Display Features Icon| Map Display Features
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page contains options for symbol sizes, text sizes and more for navaids,
airways, airspaces and aircraft.

Shown labels can be changed on page :ref:`options-page-mapoptions`.

Use the scroll bar on the right to see more hidden options at the bottom of the window.

``Symbol`` allows to adjust icon size of a feature type, ``Text`` can be used to adjust label size
independent of the symbol, ``Text Background`` places the labels in a white rectangle if
selected and ``Line Width`` adjusts flight plan and other line thickness.

Change colors by clicking on the colored buttons.

The option ``Hide multiple code "Z" airspaces and FBZ areas`` allows to hide redundant airspaces and
flight buffer zones which are usually not used in flight planning. These are hidden by default

The option ``Hide aircraft on ground`` can be used to avoid hiding aircraft on ground at higher zoom levels. Disabling this can help
to avoid hidden AI if traffic tools do not update the on-ground status of aircraft properly.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapflightplan:

|Map Display Flight Plan Icon| Map Display Flight Plan
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Change display options affecting flight plan display on the map and in the elevation profile.

Input fields are the same types as on page :ref:`options-page-mapdisplayfeatures` above.

Shown labels can be changed on page :ref:`options-page-mapoptions`.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapaircrafttrail:

|Map Aircraft Trail Icon| Map Aircraft Trail
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page contains an option to use colored or black and white gradients for aircraft trail indicating flown altitude.
The gradient is also used in the elevation profile.

You can also enable a tooltip for the aircraft trail on page :ref:`options-page-maptooltipsandclicks`.

Maximum number of aircraft trail points
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Limits the number or shown aircraft trail points to avoid performance issues when using a too large number of
trail points.

The number of stored trail points is not affected by this setting.
This means the stored trail points are not deleted when reducing the number of visible trail points.
The internal limit for saved points is 5,000,000. Everything above is silently truncated.

See :doc:`AIRCRAFTTRAIL` for more information.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapuser:

|Map User Icon| Map User
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

More display options for map markers like range rings, measurement lines, highlights, userpoints, compass rose, selection highlights and more.

Input fields are the same types as on page :ref:`options-page-mapdisplayfeatures` above.

Shown labels can be changed on page :ref:`options-page-mapoptions`.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapoptions:

|Map Options and Labels Icon| Map Options and Labels
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page contains a tree view that allows to select
the text labels that should be shown at navaids, airspaces, airways, user aircraft,
AI/multiplayer aircraft and other map features.

The dialog uses a tree. See :ref:`ui-tree` for more information about this type of input element.

See page :ref:`options-page-mapdisplayairports` if you like to change airport features or labels.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapthemes:

|Map Themes Icon| Map Themes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can select a directory to lookup additional map themes for the background map layer.
Each map theme has to consist of a directory containing the related ``.dgml`` and other files.
See :doc:`MAPTHEMES` for installation instructions.

External map themes are ignored if this field is empty.

.. warning::

  Do not use the path ``.../data/maps/earth`` in the installation directory to install maps.
  This location is only for default map themes.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-mapkeys:

|Map Theme Keys Icon| Map Theme Keys
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On this page you can enter login information, tokens or API keys for map services which need a user account.

The required keys shown are extracted from the installed map themes. See :doc:`MAPTHEMES` for more information about map themes.

The following map themes requiring an account come with *Little Navmap*:

- `CARTO API Key Request <https://carto.com/basemaps/apikey/>`__
- `Mapbox Account page <https://account.mapbox.com/>`__ also allows user customized maps in Mapbox Studio. See the Mapbox page for help.
  Click ``Add Mapbox User Map`` to add a user styled map to *Little Navmap*.
- `Maptiler Cloud Account API key page <https://cloud.maptiler.com/account/keys/>`__
- `Stadia Maps / StamenTerrain <https://stadiamaps.com/stamen/onboarding/create-account/>`__
- `Thunderforest Console <https://manage.thunderforest.com/dashboard>`__
- `Top-O-Map <https://top-o-map.com/>`__

*Little Navmap* will ask for a restart after changing or adding a key.

Click one of the following links to go directly to the account pages of the respective map services. You need to sign in.

.. note::

  Clear the map cache when changing configurable maps like ``MapBox User`` to see the changes. Map tiles are
  images which are stored in the local disk cache and are kept for two weeks for online maps.

  You can open the cache using the menu item ``Tools`` -> ``Files and Directories`` -> :ref:`files-and-directories-cache`.
  See also :ref:`disk-cache` for details.

.. warning::

  **Do not show these keys publicly in forums on screenshots.**

Map Web Service Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*Click the images to enlarge.*

Mapbox
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

.. figure:: ../images/mapbox_token.jpg
  :scale: 50%

  Location of the Mapbox access token on the `Mapbox Account page <https://account.mapbox.com/>`__.
  Use this as ``Value`` for ``Mapbox Token``. *Click image to enlarge.*

.. figure:: ../images/mapbox_studio.jpg
  :scale: 50%

  Location of the Mapbox Studio URL on the `Mapbox Studio page <https://studio.mapbox.com/>`__
  Insert this URL into the ``Add Mapbox User Map`` dialog window to add a user styled map to *Little Navmap*. *Click image to enlarge.*

Thunderforest
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

.. figure:: ../images/thunderforest_key.jpg
  :scale: 50%

  `Thunderforest Console <https://manage.thunderforest.com/dashboard>`__ with API key.
  Use this as ``Value`` for ``Thunderforest API Key``. *Click image to enlarge.*

Maptiler
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

.. figure:: ../images/maptiler_key.jpg
  :scale: 50%

  `Maptiler Cloud Account API key page <https://cloud.maptiler.com/account/keys/>`__.
  Use this as ``Value`` for ``MapTiler API Key``. *Click image to enlarge.*

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-maponline:

|Map Online Icon| Map Online
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page allows to change the default center circle sizes for online
centers.

Two options below ``Online Center Boundary Lookup in User Airspaces``
can be used to assign OpenAir airspaces from the user airspace database
to centers by matching filename or airspace name with the callsign of
the center.

- ``By airspace name vs. callsign``: Use the airspace name within a file to assign the geometry to a center by callsign.
- ``By airspace file name vs. callsign``: Use the airspace filename minus the ``.txt`` extension to assign the geometry to a center by
  callsign.

See chapter :doc:`AIRSPACELOAD` for more information.

The table below ``Display Size for Online Airspaces / Centers`` allows to override the circle sizes
for the respective center types. Circles are used if geometry is not available in the user airspace
database.

*Little Navmap* tries to use the visual range given by the online network if ``Use Size`` is
checked for the center type. If the visual range is not given the user entered size is used.

The user entered size is always used if ``Use Size`` is not checked.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-elevationprofile:

|Elevation Profile Icon| Elevation Profile
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Select the font for the elevation profile here.

You can also set the buffer radius which is used to calculate the light green background in the elevation profile. This buffer defines the radius which is used to calculate the maximum elevation in the vicinity of the flight plan.
See :doc:`PROFILE`.

Note that this display is only available when using the :doc:`GLOBE`.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-elevationdata:

|Elevation Data Icon| Elevation Data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

See :doc:`GLOBE` for more information about the offline elevation data and how to download and install it.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-simulatoraircraft:

|Simulator Aircraft Icon| Simulator Aircraft
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Allows to change various aspects around the display of the user aircraft

Simulator Aircraft Updates
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Settings resulting in a more fluid aircraft display
will use more CPU and can potentially induce stutters in the simulator.

.. _aircraft-center-options:

Map Movement
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This chapter explains the various options to modify the map updates while flying.
The idea is to reduce manual scrolling or zooming as much as possible while piloting the aircraft.

Read the chapters below if you find the behavior confusing (i.e. map jumping
unexpectedly). Otherwise leave the default values.

See :doc:`AIRCRAFTCENTER` for general information about aircraft centering while flying.

.. _simulator-aircraft-center-wp:

Center map on aircraft and next flight plan waypoint
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

The map is zoomed to show both the aircraft and the next active waypoint
on the flight plan if this is enabled while flying. *Little Navmap* uses
several criteria to minimize map updates in this mode.

The map will fall back to the default mode of simply centering the
aircraft if one of the conditions below is true:

-  No flight plan loaded.
-  Aircraft is on ground (no active magenta leg).
-  Aircraft distance to flight plan is more than 40 NM (active magenta leg disappears).

You can change the zoom freely if the fall back is active.

.. _simulator-aircraft-move-constantly:

Do not use box mode for following the aircraft. Move the map constantly.
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Map will follow the aircraft constantly when checked. This is also used
for ``Center map on aircraft and next flight plan waypoint``.

This option will cause *Little Navmap* to consume more CPU resources
while flying.

.. _simulator-aircraft-scroll-box:

Simulator aircraft scroll box size (percent of map window size)
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Smaller values keep the aircraft centered and will move the map more
often. Larger values will update the map only when aircraft reaches map
boundary.

This setting is only applicable if :ref:`simulator-aircraft-center-wp` above is disabled.


While flying - map
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Allow scrolling and zooming in the map and jump back to aircraft after
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

This setting allows a user to move around in the map without the need to manually disable the
aircraft centering.

Time until aircraft following is activated again after any manual map
interaction like scrolling or zooming.

You cannot move the user aircraft out of view if this option is disabled. The map will jump back immediately.

This option is also used in the :doc:`PROFILE`.

Allow scrolling enabled:
  The map will stop following the aircraft for the given time if the user
  does any interaction with the map like scrolling or zooming. You can
  quickly check out the destination or your overall progress, and after
  you stop moving around, *Little Navmap* will return to following your
  aircraft.

  This option is also used in :doc:`PROFILE`.

  Toggle |Center Aircraft| ``Center Aircraft`` on and off if you find that
  the map jumps back to the wrong position.

Allow scrolling disabled:
  Map will constantly follow the aircraft and will not allow moving away from it.

  The aircraft centering will be switched off only when using one of the
  following functions:

  - Double-click into a table view or map display to zoom to an airport or a navaid.
  - Context menu item ``Show on map``.
  - ``Go to Home`` or ``Go to Center for Distance Search``.
  - ``Map`` link in ``Information`` dock window.
  - ``Show Flight Plan``, when selected manually, or automatically after loading a flight plan.
  - Centering a Google Earth KML/KMZ file after loading

  This allows a quick inspection of an airport or navaid during flight. To
  display the aircraft again use ``Map Position Back`` (:ref:`map-position-back-forward`) or enable
  :ref:`center-aircraft` again.

Zoom out on takeoff
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Zooms out to a fixed zoom distance when a takeoff is detected.

This setting is only applicable if :ref:`simulator-aircraft-center-wp` above is disabled.

Zoom in on touchdown
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Zooms in to a fixed zoom distance to show airport details when a takeoff is detected.

While flying - Flight Plan Table
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add departure and start position to flight plan after connecting to simulator
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

*Little Navmap* automatically adds your current position to the flight plan if your plan is empty
after connecting to the simulator. The flight plan is initialized with the nearest airport,
a parking position or a runway close to your aircraft position.

This is the same as selecting a departure airport and then using the function
:ref:`select-a-start-position-for-departure` in menu ``Flight Plan``.

Highlight active flight plan legs
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Shows active flight plan legs in magenta color (default) on the map and in the flight plan table.

Clear selection in flight plan table after
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

The selection in the flight plan table and highlights on the map will be cleared
after there is no interaction with the table for the given time period.

Scroll flight plan table back to active leg after
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

The active (magenta) leg will be moved to the top of the flight plan table
when a new leg is activated or there is no interaction with the table for the given time period.


.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-flightplan:

|Flight Plan Icon| Flight Plan
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here you can set preferences for flight plan cruise altitude assignment.
This is used when calculating a flight plan (:doc:`ROUTECALC`) or when adapting the cruise altitude automatically
using :ref:`adjust-flight-plan-alt` in menu ``Flight Plan``.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-weather:

|Weather Icon| Weather
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Choose which weather services should be used to fetch and show METAR for airports in information
window and map tooltips.

The weather type ``Flight Simulator`` will either display weather from
the FSX or P3D connection or from X-Plane's weather files.

The weather for a service is downloaded or read on demand when you enable the corresponding service
for tooltips or information panels.

Online weather is downloaded and updated every ten minutes.

Weather symbols at airports can be enabled independently in menu ``Weather`` -> :ref:`show-airport-weather`.

.. important::

  Simulator weather is not supported for Microsoft Flight Simulator 2020 or 2024 since these simulators
  lack the needed programming interfaces.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-weatherfiles:

|Weather Files Icon| Weather Files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*Active Sky* can only be selected if either *Active Sky Next*, *AS16*,
*Active Sky for Prepar3D v4* or *Active Sky XP* are installed or the
weather file is selected directly. Selecting the *Active Sky* weather
file directly can be useful if you run a networked setup. Use Windows
shares or a cloud service to get access to the file on the remote
computer.

The URLs of various weather services can be modified if you like to use
another source. Usually there is no need to change these values.

Note that leading and trailing spaces are removed from the web addresses.

You can change the path to the X-Plane weather files if you'd like to
load it on a remote computer using a network share.

The buttons ``Test`` for the online weather services can also be used to
find out if *Little Navmap* can connect to Internet. Check your firewall
settings if these fail.

Use ``Reset`` to set a value back to default if you change something accidentally.

.. note::

  While this happens rarely, some public services like NOAA might be interrupted for hours.
  *Little Navmap* will show error messages if this is the case.

  You might want to check you internet access but otherwise ignore these if
  it does not happen for a longer time.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-onlineflying:

|Online Flying Icon| Online Flying
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This page allows to change settings for online networks.

VATSIM, IVAO and PilotEdge provide preconfigured options to connect to the services.

Use ``Custom with status file`` if you have a status file pointing to ``whazzup.txt`` files.
Use ``Custom`` if you'd like to load a ``whazzup.txt`` file directly.

See :doc:`ONLINENETWORKS` for an overview.

Online Service
^^^^^^^^^^^^^^

.. _online-service-none:

None
''''

Disables all online services and hides all related window tabs, menu
items and toolbar buttons. No downloads will be done.

.. _online-service-vatsim:

VATSIM
''''''

Uses the predefined configuration for the
`VATSIM <https://www.vatsim.net>`__ network. No other settings are
needed.

The update rate depends on configuration and is typically three minutes.

.. _online-service-ivao:

IVAO
''''

Uses the predefined configuration for the `IVAO <https://ivao.aero>`__
network. No other settings are needed.

The update rate depends on configuration and is typically three minutes.

.. _online-service-pilotedge:

PilotEdge
'''''''''

Configuration for the `PilotEdge <https://www.pilotedge.net/>`__
network.

.. _online-service-custom-status:

Custom with Status File
'''''''''''''''''''''''

This option allows to connect to a private network and will download a
``status.txt`` file on startup which contains further links to e.g. the
``whazzup.txt`` file.

.. _online-service-custom-whazzup:

Custom
''''''

This option allows to connect to a private network and will periodically
download a ``whazzup.txt`` file which contains information about online
clients/aircraft and online centers/ATC.

.. _online-service-settings:

Web Addresses
^^^^^^^^^^^^^^

.. _online-service-settings-status-url:

Status File URL
'''''''''''''''

Web address of the ``status.txt`` file. You can also use a local path like
``C:\Users\YOURUSERNAME\Documents\status.txt``.

This file is downloaded only on startup of the *Little Navmap*.

A button ``Test`` allows to check if the URL is valid and shows the
first few lines from the downloaded text file. This does not work with
local paths.

The status file format is explained in the IVAO documentation library:
`Status File
Format <https://doc.ivao.aero/apidocumentation:whazzup:statusfileformat>`__.

Note that leading and trailing spaces are removed from the web address.

.. _online-service-settings-whazzup-url:

Whazzup File URL
''''''''''''''''

Web address of the ``whazzup.txt`` file. You can also use a local path like
``C:\Users\YOURUSERNAME\Documents\whazzup.txt``.

This file is downloaded according to the set update rate.

A button ``Test`` allows to check if the URL is valid. The test
does not work with local paths.

The whazzup file format is explained in the IVAO documentation library:
`Whazzup File
Format <https://doc.ivao.aero/apidocumentation:whazzup:fileformat>`__.

Note that leading and trailing spaces are removed from the web address.


.. code-block:: none
  :caption: ``whazzup.txt`` example:
  :name: whazzup-example

  !GENERAL
  VERSION = 1
  RELOAD = 1
  UPDATE = 20181126131051
  CONNECTED CLIENTS = 1
  CONNECTED SERVERS = 41

  !CLIENTS
  :N51968:N51968:PILOT::48.2324:-123.1231:119:0:Aircraft::::::::1200::::VFR:::::::::::::::JoinFS:::::::177:::

  !SERVERS
  ...

.. _online-service-settings-update:

Update Every
''''''''''''

Sets the update rate that defines how often the ``whazzup.txt`` file is
downloaded.

Allowed values are 1 to 1,800 seconds.

You can use smaller update rates for private online networks to improve
map display updates.

.. warning::

  Do not use update rates smaller than two minutes for official online
  networks. They might decide to block the application or block you based
  on your internet address if downloads are excessive.

.. _online-service-settings-format:

Format
''''''

``IVAO`` or ``VATSIM``. Depends on the format used by your private
network. Try both options if unsure or you see strange effects like all aircraft pointing to the north.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-webserver:

|Web Server Icon| Web Server
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Web Server
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Configuration options for the internal web server of *Little Navmap*.

- ``Document root directory``: The root directory of the web server
  pages. Change this only if you would like to run a customized web
  server using your own style sheets and you own HTML templates.
- ``Select Directory ...``: Select root directory. *Little Navmap* will
  show a warning if no ``index.html`` file is found in the root
  directory.
- ``Port number``: Default 8965. That means you have to use the address
  ``http://localhost:8965/`` or similar in your browser to access the web page of
  *Little Navmap*, for example. Change this value if you get errors
  like ``Unable to start the server. Error: The bound address is already in use.``.
- ``Use encrypted connection (HTTPS / SSL)``: Encrypted connections use
  a precomputed self-signed certificate which comes with *Little
  Navmap*. A browser will show an error message if using this
  certificate and requires to add a security exception. The encrypted
  address is ``https://localhost:8965/``, for example. Creating a self
  signed certificate is quite complex. Look at the various web articles
  by searching for ``How to create a self signed certificate``.
- ``Start Server``: Start or stop the server immediately to test the changes above.
- Label ``Web Server is running at http://my-computer:8965 (IP address http://192.168.1.1:8965)``:
  Shows a list of valid links using the IP address and the host name (your computer name) of the web server.
  Clicking on either one opens the page in your default browser. You can always try the IP addresses if the
  computer names does not work. Some addresses might not work depending on network configuration.
  The list contains all computer addresses for `IPv4 <https://en.wikipedia.org/wiki/Internet_Protocol_version_4>`__
  (like ``my-computer:8965 (192.168.1.1:8965)``) and `IPv6 <https://en.wikipedia.org/wiki/IPv6>`__ (like ``my-computer:8965 (fe80::c0b9:1832:abc5:d5a1:8965)``).
- Button ``Show QR Code``: Opens a dialog window showing the web server address as a QR code.
  You can chose between computer name or IP address. Take a photo of the QR code with your smartphone or
  tablet to open the address.

Note that the IP address of a computer can change for every reboot depending on network or router configuration.
Try to use the host name which is stable.

You might see more than one IPv4 address (e.g. one for WIFI and one for Ethernet) and several addresses for IPv6 if enabled.

See :doc:`WEBSERVER` for detailed information.

Map Display
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Scaling options for the web server map display. Use this if *Little Navmap* is running on a computer
having a low resolution display serving the map for a high resolution device.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-scenerylibrarydatabase:

|Scenery Library Database Icon| Scenery Library Database
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Allows to configure the loading of the scenery library database.

Note that these paths apply to all Flight Simulators, FSX, P3D, MSFS 2020 and X-Plane.
MSFS 2024 does not provide path information for airports and navaids.

You have to reload the scenery database in order for the changes to take effect.

*Little Navmap* supports linked scenery which is linked by symbolic links (all operating systems),
Windows shortcuts, Windows junctions and  macOS aliases. Note that this functionality is limited to
the MSFS ``Community`` and X-Plane ``Custom Scenery`` directories. Other combinations are not tested.

.. note::

  These settings do not apply to MSFS 2024 since all airports and navaids are read through the
  SimConnect interface instead of files.


.. _scenery-library-database-include:

Scenery library directories to include when loading
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This list shows extra directories which are loaded additionally when reading the simulator scenery library.
Add-on airports in the extra directories extending MSFS 2020 ``Community``, X-Plane ``Custom Scenery`` or FSX/P3D ``Addon Scenery`` are
read when loading the simulator scenery library database.

Note that airport files in this list are always read last which can affect the display in MSFS 2020, FSX or P3D.

.. tip::

  The add-ons in the selected directory and will be read recursively which means you can use sub-directories to organize your add-ons.

.. _scenery-library-database-exclude:

Scenery library directories or files to exclude from loading
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

All directories including sub-directories as well as files in this list will be omitted
when loading the scenery library into the *Little Navmap* database. You
can also use this list to speed up database loading if you exclude
directories that do not contain airports or navaids (landclass,
elevation data and others).

You can also exclude FSX, P3D, MSFS 2020 BGL files or X-Plane apt.dat files if needed.

Select one or more entries in the list and click on ``Remove`` to delete
then from the list.

.. tip::

  Note that you can select more than one entry in the file
  dialog to add several entries at once.

.. _scenery-library-database-exclude-add-on:

Scenery library directories to exclude from add-on recognition
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**FSX/P3D:** All scenery data that is found outside of the base flight
simulator ``Scenery`` directory is considered an add-on and will be
highlighted on the map as well as considered during search for add-ons.

**X-Plane:** All airports in the ``Custom Scenery`` directory are
considered add-on airports and will be highlighted accordingly.

**Microsoft Flight Simulator 2020**: All airports located in the ``Community``
directory and the ``Official\OneStore`` or ``Official\Steam`` are considered to be add-on airports.
Exceptions are ``fs-base``, ``fs-base-genericairports`` and ``fs-base-nav``.

You can use this list to modify this behavior.

.. =======================================================================================================================
.. =======================================================================================================================
.. =======================================================================================================================

.. _options-page-advanced:

|Advanced Icon| Advanced
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Note that this options page contains internal settings that you normally do not have to change.

.. _cache-map-display:

Map Display Cache for background map tiles
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Here you can change the cache size in RAM and on disk. These caches are
used to store the downloaded images tiles from the online maps like the
*OpenStreetMap* or *OpenTopoMap*.

All image tiles expire after two weeks by default and will be reloaded from the
online services then.

You can delete the files manually using your file manager.
You can also open the cache directory from menu ``Tools`` -> ``Files and Directories`` -> :ref:`files-and-directories-cache` or by
clicking on the button ``Show Disk Cache in File Manager``.

The RAM cache has a minimum size of 100 MB and a maximum size of 2 GB.

The disk cache has a minimum size of 500 MB and a maximum size of 8 GB.

See chapter :ref:`disk-cache` for information on cache locations.

.. figure:: ../images/mapcache.jpg
  :scale: 60%

  The map cache directory on Windows showing caches for four map themes. Delete all or any of these to save space.
  *Click image to enlarge.*

  .. _cache-elevation:

Cache for offline GLOBE elevation data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Memory cache for GLOBE tiles. See :doc:`GLOBE`.

Online Weather and wind forecast addresses
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Weather service addresses.


.. |Startup and Updates Icon| image:: ../images/icon_littlenavmap.png
.. |User Interface Icon| image:: ../images/icon_statusbar.png
.. |Display and Text Icon| image:: ../images/icon_copy.png
.. |Units Icon| image:: ../images/icon_units.png
.. |Files Icon| image:: ../images/icon_fileopen.png
.. |Map Navigation Icon| image:: ../images/icon_mapnavigation.png
.. |Map Tooltips and Clicks Icon| image:: ../images/icon_mapclick.png
.. |Map Display Icon| image:: ../images/icon_mapfont.png
.. |Map Display Airports Icon| image:: ../images/icon_mapdisplay.png
.. |Map Display Features Icon| image:: ../images/icon_mapdisplaynavaid.png
.. |Map Flight Plan Icon| image:: ../images/icon_mapdisplayflightplan.png
.. |Map Aircraft Trail Icon| image:: ../images/icon_aircrafttrail.png
.. |Map User Icon| image:: ../images/icon_mapdisplay2.png
.. |Map Options and Labels Icon| image:: ../images/icon_mapdisplaylabels.png
.. |Map Themes Icon| image:: ../images/icon_map.png
.. |Map Theme Keys Icon| image:: ../images/icon_mapdisplaykeys.png
.. |Map Online Icon| image:: ../images/icon_airspaceonline.png
.. |Elevation Profile Icon| image:: ../images/icon_profiledock.png
.. |Elevation Data Icon| image:: ../images/icon_profiledata.png
.. |Simulator Aircraft Icon| image:: ../images/icon_aircraft.png
.. |Flight Plan Icon| image:: ../images/icon_route.png
.. |Weather Icon| image:: ../images/icon_weather.png
.. |Weather Files Icon| image:: ../images/icon_weatherurl.png
.. |Online Flying Icon| image:: ../images/icon_aircraft_online.png
.. |Web Server Icon| image:: ../images/icon_web.png
.. |Scenery Library Database Icon| image:: ../images/icon_database.png
.. |Advanced Icon| image:: ../images/icon_settings.png


.. |Startup Icon| image:: ../images/icon_littlenavmap.png
.. |Map Icon| image:: ../images/icon_mapsettings.png
.. |Map Display Airports| image:: ../images/icon_mapdisplay.png
.. |Map Display Flight Plan Icon| image:: ../images/icon_mapdisplayflightplan.png
.. |Map Display User Icon| image:: ../images/icon_mapdisplay2.png
.. |Map Display Labels Icon| image:: ../images/icon_mapdisplaylabels.png
.. |Map Display Keys Icon| image:: ../images/icon_mapdisplaykeys.png
.. |Map Display Online Icon| image:: ../images/icon_airspaceonline.png
.. |Flight Plan| image:: ../images/icon_route.png
.. |Weather| image:: ../images/icon_weather.png
.. |Weather Files| image:: ../images/icon_weatherurl.png
.. |Online Flying| image:: ../images/icon_aircraft_online.png
.. |Web Server| image:: ../images/icon_web.png
.. |Cache and Files| image:: ../images/icon_filesave.png
.. |Map Display Features| image:: ../images/icon_mapdisplaynavaid.png
.. |Map Themes| image:: ../images/icon_map.png
.. |Elevation Profile| image:: ../images/icon_profiledock.png
.. |Elevation Data| image:: ../images/icon_profiledata.png

.. |Center Aircraft| image:: ../images/icon_centeraircraft.png
.. |Options| image:: ../images/icon_settings.png

