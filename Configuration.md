## `input.json`
Inputbinder saves all binding configuration in `Kerbal Space Program 2\BepInEx\plugins\inputbinder\input.json`.  
The configuration file is created upon clicking the "Save" button in the UI.  
Although most configuration can be done using the in-game UI, there are reasons for looking at this file:

### Resetting the configuration to default
In order to return to the game's default configuration, you can delete `input.json` and restart the game.  
After restarting, all bindings will return to their default settings.

### Changing input "profiles"
If you want to change your configuration while playing to, for instance, switch from a rocket to an airplane input configuration, you could save multiple configuration files with different names and replace `input.json`.  
The changed configuration can then be loaded through the UI using the "Load" button in the title bar.

## `game_actions_to_add.txt`
This file can be created inside `BepInEx/plugins/ksp2-inputbinder` in order to add `InputAction`s from the game that are not included by default in this mod.  
_Keep in mind that they have not been tested and may not work correctly._

The layout of this file should be newline-seperated values, meaning each line is its own entry.  
The entries consist of two parts separated by a `.`.  
If you were to add the Throttle Delta control, the entry would be: `Flight.ThrottleDelta`

__Technical details__: Internally, the mod prepends `KSP.Game.GameManager.Instance.Game.Input.` to the entry and tries to find the associated `InputAction`.

### Example
This example shows how this could look. Note that not adding actions to this file that are already included in the mod will not change anything.

```
Flight.toggleCameraZoom
Global.ConfirmDialogue
Global.ExpandTooltip
Global.FreezeTooltip
Global.MenuGoBack
Global.OpenContextPanel
```

### Possible entries

* `Audio.MuteGame`
* `Audio.MuteMusic`
* `ConsoleToolbox.Hide`
* `Cursor.LeftClick`
* `Cursor.LeftClickGamepad`
* `Cursor.LeftDoubleTap`
* `Cursor.LeftDoubleTapGamepad`
* `Cursor.LeftStick`
* `Cursor.MiddleClick`
* `Cursor.MiddleDoubleTap`
* `Cursor.RightClick`
* `Cursor.RightDoubleTap`
* `EVA.Jump`
* `EVA.MoveFrontBack`
* `EVA.MoveLeftRight`
* `EVA.MoveStrafeLeftRight`
* `EVA.MoveUpDown`
* `EVA.RotatePitch`
* `EVA.RotateRoll`
* `EVA.RotateYaw`
* `EVA.Run`
* `Flight.ActiveFuncitonMenu`
* `Flight.ActiveSASLastUse`
* `Flight.CameraFineMovement`
* `Flight.CameraPitchGamepad`
* `Flight.CameraYawGamepad`
* `Flight.CameraZoom`
* `Flight.CycleCameraMode`
* `Flight.FocusNext`
* `Flight.FocusPrev`
* `Flight.Interact`
* `Flight.InteractAlt`
* `Flight.InteractAlt2`
* `Flight.Pitch`
* `Flight.Roll`
* `Flight.ShowMap`
* `Flight.Stage`
* `Flight.ThrottleCutoff`
* `Flight.ThrottleDelta`
* `Flight.ThrottleMax`
* `Flight.ToggleAeroGUI`
* `Flight.ToggleFreeCamera`
* `Flight.ToggleLandingGear`
* `Flight.ToggleLights`
* `Flight.ToggleMouselook`
* `Flight.TogglePrecisionMode`
* `Flight.ToggleRCS`
* `Flight.ToggleRotLinControls`
* `Flight.ToggleSAS`
* `Flight.ToggleVesselLabels`
* `Flight.TranslateX`
* `Flight.TranslateY`
* `Flight.TranslateZ`
* `Flight.TriggerActionGroup1`
* `Flight.TriggerActionGroup10`
* `Flight.TriggerActionGroup2`
* `Flight.TriggerActionGroup3`
* `Flight.TriggerActionGroup4`
* `Flight.TriggerActionGroup5`
* `Flight.TriggerActionGroup6`
* `Flight.TriggerActionGroup7`
* `Flight.TriggerActionGroup8`
* `Flight.TriggerActionGroup9`
* `Flight.TrimModifier`
* `Flight.WheelBrakes`
* `Flight.WheelSteer`
* `Flight.WheelThrottle`
* `Flight.Yaw`
* `Flight.cameraPan`
* `Flight.changeALT`
* `Flight.changeVEL`
* `Flight.hotKeyModifier`
* `Flight.modifier`
* `Flight.mouseDoubleTap`
* `Flight.mouseSecondaryTap`
* `Flight.toggleCameraZoom`
* `Global.ConfirmDialogue`
* `Global.ExpandTooltip`
* `Global.FreezeTooltip`
* `Global.MenuGoBack`
* `Global.OpenContextPanel`
* `Global.QuickLoad`
* `Global.QuickLoadHold`
* `Global.QuickSave`
* `Global.SkipSplashScreen`
* `Global.TimeWarpDecrease`
* `Global.TimeWarpIncrease`
* `Global.TimeWarpStop`
* `Global.ToggleBiomeDebugView`
* `Global.ToggleDebugAudio`
* `Global.ToggleDebugKeyShowAssetName`
* `Global.ToggleDebugMPWindow`
* `Global.ToggleDebugWindow`
* `Global.ToggleInGameMPWindow`
* `Global.TogglePartsManager`
* `Global.TogglePauseMenu`
* `Global.ToggleUIVisibility`
* `KSC.CameraZoom`
* `KSC.ShowMap`
* `MapView.Focus`
* `MapView.HideMap`
* `MapView.altKeyModifier`
* `MapView.cameraMoveXY`
* `MapView.cameraRotate`
* `MapView.cameraZoom`
* `MapView.changeALT`
* `MapView.changeVEL`
* `MapView.ctrlKeyModifier`
* `MapView.mousePosition`
* `MapView.mousePrimary`
* `MapView.mouseSecondary`
* `MapView.mouseTertiary`
* `MapView.nextMapItem`
* `MapView.previousMapItem`
* `MapView.resetCamera`
* `Navigation_Move_DPad.MoveDown`
* `Navigation_Move_DPad.MoveLeft`
* `Navigation_Move_DPad.MoveRight`
* `Navigation_Move_DPad.MoveUp`
* `Navigation_Move_LeftStick.MoveDown`
* `Navigation_Move_LeftStick.MoveLeft`
* `Navigation_Move_LeftStick.MoveRight`
* `Navigation_Move_LeftStick.MoveUp`
* `Navigation_Quit.Quit`
* `Navigation_Scroll.Scroll`
* `Navigation_Slider.Cancel`
* `Navigation_Slider.Submit`
* `Navigation_Slider.Value`
* `Navigation_Submit.HoldSubmit`
* `Navigation_Submit.Submit`
* `RD.cameraDragMouse`
* `RD.cameraMovement`
* `RD.cameraZoom`
* `RD.expandPartInfoTooltip`
* `RD.mousePosition`
* `VAB.addFavorite`
* `VAB.blueprintModeGamepad`
* `VAB.cameraFastModifier`
* `VAB.cameraLook`
* `VAB.cameraPan`
* `VAB.cameraPanGamepad`
* `VAB.cameraRotate`
* `VAB.cameraZoom`
* `VAB.cameraZoomGamepad`
* `VAB.copy`
* `VAB.delete`
* `VAB.disableStackAttachment`
* `VAB.fastScrollModifier`
* `VAB.hotKeyModifier`
* `VAB.launch`
* `VAB.lockTarget`
* `VAB.modifier`
* `VAB.modifierGamepad`
* `VAB.mousePrimary`
* `VAB.mouseSecondary`
* `VAB.mouseTertiary`
* `VAB.nextSymmetryMode`
* `VAB.paste`
* `VAB.previousSymmetryMode`
* `VAB.quitOrthoView`
* `VAB.redo`
* `VAB.resetCamera`
* `VAB.resetPartRotation`
* `VAB.rotatePartGamepad`
* `VAB.rotatePitch`
* `VAB.rotateRoll`
* `VAB.rotateYaw`
* `VAB.search`
* `VAB.selectAllPrimaryAssembly`
* `VAB.setSymmetryMirrorMode`
* `VAB.testLoad`
* `VAB.testSave`
* `VAB.toggleAngleSnap`
* `VAB.toggleCategoriesGamepad`
* `VAB.toggleConsoleToolbox`
* `VAB.toggleFilterGamepad`
* `VAB.toggleFrameOfReference`
* `VAB.toolMove`
* `VAB.toolMoveUpDown`
* `VAB.toolNumbers`
* `VAB.tooltipPageDown`
* `VAB.tooltipPageUp`
* `VAB.undo`