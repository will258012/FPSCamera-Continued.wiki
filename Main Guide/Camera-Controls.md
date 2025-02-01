# General
Press `~` to enable [[Free-Camera|Camera Mode#Free-Camera Mode]] mode.
Press `~` or `ESC` to disable camera in any mode.

# Camera Controls
## Movement
- Press `W` [_Forward_] / `A`  [_Left_] / `S`  [_Backward_] / `D` [_Right_] keys to move horizontally.
- Press `PgUp`  [_Up_] / `PgDn`  [_Down_] to move vertically.
- Hold down `CapsLock` to speed up the movement.

> - In [[Free-Camera|Camera Mode#Free-Camera Mode]] mode, these controls change the position of the camera.
> - In [[Follow|Camera Mode#Follow Mode]] and [[Walk-Through|Camera Mode#Walk-Through Mode]] mode, these controls change the offset of the target view.

## Rotation
Move the mouse to rotate camera. (while the **[cursor is hidden](#Cursor-Visibility)**)

## Zooming
Use **scroll wheel** to zoom in/out.
> The action actually changes the _FOV(field of view)_ [Options Panel > Camera Options > Camera Controls] of the camera.

## Reset
Press `-` or click the **middle mouse button** to reset the camera to its [default setting](#camera-defaults).

## Camera Defaults
### [[Free-Camera|Camera-Mode#Free-Camera-Mode]]
- Only the _[FOV](#Zooming)_ is reset.

### [[Free-Camera|Camera-Mode#Follow-Mode]] and [[Walk-Through|Camera-Mode#Walk-Through-Mode]]
- Press `\` to save the current camera settings (position offset and rotation) as the default.
  > Each type of vehicle/human (a.k.a. prefab) has its own default camera settings.
**If No Prefab is Set:**
- **Position**: Initial position with no offset.
- **Rotation**: Direction of `Quaternion.zero` in Unity.
- **Zooming**: Initial _[FOV](#Zooming)_.

**If a Prefab is Set:**
- **Position**: Initial position with the offset defined in the prefab settings.
- **Rotation**: Direction specified in the prefab settings.
- **Zooming**: Initial _[FOV](#Zooming)_.

## Cursor Visibility
Press and hold `Tab` to toggle cursor visibility (show/hide the cursor).
- **hidden**: rotate camera
- **shown**: interact with UI

> By default, cursor is **hidden**. [Options Panel > Camera Options > Free-Camera Mode Options / Follow Mode Options]

## Mouse Button Controls
- Click `Mouse Secondary` button to switch following target.
  > while in [[Walk-Through|Camera Mode#Walk-Through Mode]] mode with the _[[manual target switch|Configurations#Manual Target Switch]]_ option enabled.
- Click `Mouse Middle` button to [reset](#Reset) the camera back to [default setting](#camera-defaults).
