Crash Report
--------------------------------------------------------------

*Little Navmap* creates a crash report file and shows
a notification dialog if it detects an improper shutdown of the last session, i.e. a crash.

You can then choose to start *Little Navmap* in restricted mode which can skip loading last used files such as the
flight plan or window layout that may have caused the crash.

No databases like the logbook or userpoints are affected.

Note that there is no need to collect the log and other files for a bug report since all is packed into one Zip file.

.. figure:: ../images/crashreport.jpg

  Crash detection dialog window with default settings. The default is a conservative selection which does not clear
  the most important user settings. Click on the blue underlined links to open the file and to show the contact page
  in your web browser.

**See** :doc:`ISSUEREPORT` **for more information about the report and contact information.**

Files and file locations are described in chapter :ref:`files-crashreports`.

.. note::

  A crash report will also be triggered if you terminate *Little Navmap* from the Windows Task Manager, you have a power outage
  or if your computer crashes due to a Windows bluescreen, for example.

  Ignore the crash report for these cases.

