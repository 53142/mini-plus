# MINI+ Motion

Public, static site for the original MINI+ bench firmware. The angle explorer runs in the browser. It models ideal routes from the last signed position and does not connect to hardware.

GitHub Pages publishes the root of main. Keep firmware, settings, logs and SDK bundles in the private repository. Download links require access to that repository.

Type in Target angle, use the minus and plus buttons, drag the ring, select a preset or drag the slider. The range is −270° to +270° in one-degree increments.
The hollow marker previews the destination. Editing or switching modes
while moving stops the current animation. Press Move or Enter to apply
the preview. Return to zero resets the simulated shaft and keeps the
requested angle for a comparison from home. The linear gauge
keeps whole turns visible. Swerve uses the nearest legal equivalent, with
a positive tie break and exclusive upper bound. Turret uses both endpoints.
The animation uses illustrative timing. No telemetry or device I/O is used.

Archivo is hosted locally under the [SIL Open Font License](archivo-license.txt).

The opening servo is an original conceptual SVG. Its exploded layers show
the relationship between output, gears and housing schematically. The
gear geometry, motor and relative speeds are illustrative. The page
honors reduced motion at startup. The header button overrides that
preference for the current page. The simulator tabs are the only mode
selectors. No motion starts on scroll or input blur.

Drag the loose parts in the header to move them, or select the center
assembly to separate its layers. The shaft history graph shows recent
simulated position samples. Its horizontal axis is sample order, so it
cannot measure real time, speed or servo latency.
