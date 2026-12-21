.. important::

  **Do not start the program after downloading yet.**

  The quarantine flag has to be removed from *Little Navmap* to avoid the Apple AppTranslocation sandbox
  and network connection issues.

  The AppTranslocation sandbox will keep the program from accessing simulator files. It looks like you
  can save flight plans but these are visible only to *Little Navmap* within its sandbox and cannot be
  accessed by the simulator.

  #. Move the downloaded folder or Zip-archive out of ``Downloads``.
  #. Extract the Zip archive if not already done by Safari.
  #. Open the macOS Terminal app and clear any previous input.
  #. Copy the command ``sudo xattr -r -d com.apple.quarantine`` and paste it into the terminal.
  #. Press ``Space`` in the Terminal to add a space at the end of the above command.
  #. Drag and drop the complete folder containing the *Little Navmap* app and the *Little Xpconnect* plugin
     into the terminal.
  #. The result should look like
     ``sudo xattr -r -d com.apple.quarantine /Users/YOURUSERNAME/YOURPATH/Little\ Navmap\ 3.2.5``.
     Note the space after ``quarantine``.
  #. Press ``Enter`` in the terminal.
  #. Enter your password. Note that the password is not echoed in the terminal.
  #. *Little Navmap* should run without any limitations now. You can also install *Little Xpconnect*
     from the ``Tools`` menu without the need to remove the quarantine from the plugin.

  Also see `Safely open apps on your Mac <https://support.apple.com/HT202491>`__ for more information.

  There are several tools available which can help to circumvent the Apple Gatekeeper restrictions:

  - `Mac OS - CleanUp Quarantine Flags <https://forums.x-plane.org/index.php?/files/file/79828-mac-os-cleanup-quarantine-flags/>`__:
    Download this from x-plane.org, place it in the X-Plane base folder and run it to clean up the flags on all plugins at once.
  - `Drop Quarantine for MacOS (Big Sur+) <https://forums.x-plane.org/files/file/77523-drop-quarantine-for-macos-big-sur/>`__:
    An Applescript application which removes quarantine flag from files.
  - `GatePass <https://github.com/DiamondGotCat/GatePass/>`__: macOS App to Remove com.apple.quarantine attribute from file or folder.
