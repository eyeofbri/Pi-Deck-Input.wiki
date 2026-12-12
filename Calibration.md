# Joystick calibration

Use a touchscreen or another mouse: joystick-driven cursor movement pauses during the wizard. Open Calibrate joystick from Pointer or Diagnostics. Release the joystick fully, then Capture resting center. The wizard observes readings for approximately two seconds and rejects unstable or extreme samples. Do not hold the stick away from center during capture.

Move the stick right and up; check that the direction text agrees. Toggle Invert X or Y if necessary. The gold dot shows effective direction; raw X and Y stay unchanged. The cyan circle is a visual guide to the dead zone, not its exact boundary: the driver still filters each axis separately. Some positions outside the circle can still be inside the true dead zone. The direction label reflects the actual threshold.

Use calibration stages the measured center, suggested dead zone and inversion. Apply settings saves them. Cancel or close leaves saved settings unchanged. Pointer movement resumes on closing; if the GUI loses contact, the driver lease expires after about two seconds. Button and scroll actions remain active. If the pointer drifts after calibration, raise dead zone slightly.
