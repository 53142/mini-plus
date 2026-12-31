# MINI+ Motion

Public, static site for the original MINI+ bench firmware. The angle explorer runs in the browser. It models ideal routes from the last signed position and does not connect to hardware.

GitHub Pages publishes the root of main. Keep firmware, settings, logs and SDK bundles in the private repository. Download links require access to that repository.

Drag the dial or change the angle to make a new move. Switching modes
repeats the command from the same initial shaft position. The linear gauge
keeps whole turns visible. Swerve uses the nearest legal equivalent, with
a positive tie break and exclusive upper bound. Turret uses both endpoints.
The animation uses illustrative timing. No telemetry or device I/O is used.

Archivo is hosted locally under the [SIL Open Font License](archivo-license.txt).
