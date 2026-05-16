# General
- Press <kbd>`</kbd> to activate [[Free-Camera|Camera Mode#Free-Camera Mode]] mode.
- Press <kbd>Ctrl</kbd> + <kbd>`</kbd> to activate [[Walk-Through|Camera Mode#Walk-Through Mode]] mode.
> These hotkeys are also functional while in FPS Camera. You can also bind keys for the vanilla free camera and cinematic camera for quick switching.

- Press the hotkey of the **current mode** again to exit (e.g., if in Free-Camera mode, press <kbd>`</kbd> again will disable the camera).
- Alternatively, press <kbd>ESC</kbd> to exit from **any camera mode**.

# Movement
- Press <kbd>W</kbd> [_Forward_] /<kbd>A</kbd> [_Left_] / <kbd>S</kbd> [_Backward_] / <kbd>D</kbd> [_Right_] keys to move horizontally.
- Press <kbd>PgUp</kbd>  [_Up_] / <kbd>PgDn</kbd> [_Down_] to move vertically.
- Hold down <kbd>Left Shift</kbd> to speed up the movement.

> - In [[Free-Camera|Camera Mode#Free-Camera Mode]] mode, these controls change the position of the camera.
> - In [[Follow|Camera Mode#Follow Mode]] and [[Walk-Through|Camera Mode#Walk-Through Mode]] mode, these controls change the offset of the target view.

# Rotation
Move the mouse to rotate camera. (while the **[cursor is hidden](#Cursor-Visibility)**)
You can also use the <kbd>arrow keys</kbd> to adjust rotation precisely.

# Zooming
Use **scroll wheel** to zoom in/out.
> The action actually changes the _FOV(field of view)_ [Options Panel > Camera Options > Camera Controls] of the camera.

# Reset
Press <kbd>-</kbd> or click the <kbd>Mouse Middle</kbd> button to reset the camera to its [default setting](#camera-defaults).

# Info Panel
The Info Panel is a UI element at the top of the screen that persistently displays the current speed and geographic location, along with supplementary details about a target when one is actively followed.

- Press <kbd>Ctrl</kbd> + <kbd>I</kbd> to toggle the panel's visibility.
- The panel's appearance, including its default state, scaling, and speed unit, can be customized in [Options Panel > General Options].

# Camera Defaults
## [[Free-Camera|Camera-Mode#Free-Camera-Mode]] Mode
- Only the _[FOV](#Zooming)_ is reset.

## [[Follow|Camera-Mode#Follow-Mode]] and [[Walk-Through|Camera-Mode#Walk-Through-Mode]] Mode
- Press <kbd>\\</kbd> to save the current camera settings (position offset and rotation) as the type setting.
  > Each type of vehicle/human has its own type setting.
  
**If No Type Setting is set:**
- **Position**: Initial position with no offset.
- **Rotation**: Horizontally to the front.
- **Zooming**: Initial _[FOV](#Zooming)_.

**If a Type Setting is set:**
- **Position**: Initial position with the offset defined in the type setting.
- **Rotation**: Direction specified in the type setting.
- **Zooming**: Initial _[FOV](#Zooming)_.

# Cursor Visibility
Press and hold <kbd>Left Alt</kbd> to toggle cursor visibility (show/hide the cursor).
- **hidden**: rotate camera
- **shown**: interact with UI

> By default, cursor is **hidden**. [Options Panel > Camera Options > Free-Camera Mode Options / Follow Mode Options]

# Mouse Button Controls
- Click <kbd>Mouse Secondary</kbd> button to switch following target.
  > while in [[Walk-Through|Camera Mode#Walk-Through Mode]] mode with the _manual target switch_ option [Main Panel] enabled.
- Click <kbd>Mouse Middle</kbd> button to [reset](#Reset) the camera back to [default setting](#camera-defaults).