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
Flight.Pitch
Flight.Roll
Flight.Yaw
Flight.CameraPitchGamepad
Flight.CameraYawGamepad
Flight.ShowMap
Global.TimeWarpDecrease
Global.TimeWarpIncrease
Global.TimeWarpStop
Global.TogglePauseMenu
Global.ToggleUIVisibility
```

### Possible entries

* ```Audio.MuteGame```
* ```Audio.MuteMusic```
* ```ConsoleToolbox.Hide```
* ```Cursor.LeftStick```
* ```Cursor.LeftClick```
* ```Cursor.LeftDoubleTap```
* ```Cursor.RightClick```
* ```Cursor.RightDoubleTap```
* ```Cursor.MiddleClick```
* ```Cursor.MiddleDoubleTap```
* ```Cursor.LeftClickGamepad```
* ```Cursor.LeftDoubleTapGamepad```
* ```EVA.MoveLeftRight```
* ```EVA.MoveStrafeLeftRight```
* ```EVA.MoveFrontBack```
* ```EVA.MoveUpDown```
* ```EVA.RotateYaw```
* ```EVA.RotatePitch```
* ```EVA.RotateRoll```
* ```EVA.Run```
* ```EVA.Jump```
* ```Flight.Pitch```
* ```Flight.Yaw```
* ```Flight.Roll```
* ```Flight.TranslateX```
* ```Flight.TranslateY```
* ```Flight.TranslateZ```
* ```Flight.ToggleRotLinControls```
* ```Flight.TogglePrecisionMode```
* ```Flight.TrimModifier```
* ```Flight.ThrottleDelta```
* ```Flight.ThrottleMax```
* ```Flight.ThrottleCutoff```
* ```Flight.Stage```
* ```Flight.ToggleSAS```
* ```Flight.ToggleRCS```
* ```Flight.ToggleLandingGear```
* ```Flight.WheelBrakes```
* ```Flight.ToggleLights```
* ```Flight.TriggerActionGroup1```
* ```Flight.TriggerActionGroup2```
* ```Flight.TriggerActionGroup3```
* ```Flight.TriggerActionGroup4```
* ```Flight.TriggerActionGroup5```
* ```Flight.TriggerActionGroup6```
* ```Flight.TriggerActionGroup7```
* ```Flight.TriggerActionGroup8```
* ```Flight.TriggerActionGroup9```
* ```Flight.TriggerActionGroup10```
* ```Flight.ShowMap```
* ```Flight.FocusNext```
* ```Flight.FocusPrev```
* ```Flight.CycleCameraMode```
* ```Flight.CameraFineMovement```
* ```Flight.changeALT```
* ```Flight.changeVEL```
* ```Flight.modifier```
* ```Flight.hotKeyModifier```
* ```Flight.WheelSteer```
* ```Flight.ActiveFuncitonMenu```
* ```Flight.ActiveSASLastUse```
* ```Flight.activeCameraZoom```
* ```Flight.ToggleAeroGUI```
* ```Flight.mouseSecondaryTap```
* ```Flight.mouseDoubleTap```
* ```Flight.CameraYawGamepad```
* ```Flight.CameraPitchGamepad```
* ```Flight.cameraPan```
* ```Flight.WheelThrottle```
* ```Flight.ToggleMouselook```
* ```Flight.Alt```
* ```Flight.InteractAlt2```
* ```Flight.ToggleVesselLabels```
* ```Global.QuickSave```
* ```Global.Hold```
* ```Global.TimeWarpIncrease```
* ```Global.TimeWarpDecrease```
* ```Global.TimeWarpStop```
* ```Global.TogglePauseMenu```
* ```Global.TogglePartsManager```
* ```Global.ToggleDebugWindow```
* ```Global.ToggleDebugMPWindow```
* ```Global.ToggleInGameMPWindow```
* ```Global.ToggleDebugKeyShowAssetName```
* ```Global.ToggleDebugAudio```
* ```Global.ToggleUIVisibility```
* ```Global.MenuGoBack```
* ```Global.ExpandTooltip```
* ```Global.FreezeTooltip```
* ```Global.OpenContextPanel```
* ```Global.ToggleBiomeDebugView```
* ```Global.ConfirmDialogue```
* ```Global.SkipSplashScreen```
* ```KSC.ShowMap```
* ```MapView.mousePosition```
* ```MapView.mousePrimary```
* ```MapView.mouseSecondary```
* ```MapView.mouseTertiary```
* ```MapView.resetCamera```
* ```MapView.cameraMoveXY```
* ```MapView.altKeyModifier```
* ```MapView.ctrlKeyModifier```
* ```MapView.cameraRotate```
* ```MapView.mouseScroll```
* ```MapView.nextMapItem```
* ```MapView.previousMapItem```
* ```MapView.cameraZoom```
* ```MapView.HideMap```
* ```MapView.changeALT```
* ```MapView.changeVEL```
* ```MapView.Focus```
* ```Navigation_Move_DPad.MoveUp```
* ```Navigation_Move_DPad.MoveDown```
* ```Navigation_Move_DPad.MoveLeft```
* ```Navigation_Move_DPad.MoveRight```
* ```Navigation_Move_LeftStick.MoveUp```
* ```Navigation_Move_LeftStick.MoveDown```
* ```Navigation_Move_LeftStick.MoveLeft```
* ```Navigation_Move_LeftStick.MoveRight```
* ```Navigation_Quit.Quit```
* ```Navigation_Scroll.Scroll```
* ```Navigation_Slider.Value```
* ```Navigation_Slider.Submit```
* ```Navigation_Slider.Cancel```
* ```Navigation_Submit.Submit```
* ```Navigation_Submit.HoldSubmit```
* ```RD.mouseScroll```
* ```RD.mousePosition```
* ```RD.cameraMovement```
* ```RD.cameraDragMouse```
* ```VAB.delete```
* ```VAB.nextSymmetryMode```
* ```VAB.previousSymmetryMode```
* ```VAB.toggleAngleSnap```
* ```VAB.disableStackAttachment```
* ```VAB.resetPartRotation```
* ```VAB.resetCamera```
* ```VAB.hotKeyModifier```
* ```VAB.modifier```
* ```VAB.fastScrollModifier```
* ```VAB.copy```
* ```VAB.search```
* ```VAB.paste```
* ```VAB.undo```
* ```VAB.redo```
* ```VAB.toolMove```
* ```VAB.cameraPan```
* ```VAB.cameraFastModifier```
* ```VAB.cameraLook```
* ```VAB.cameraRotate```
* ```VAB.cameraZoom```
* ```VAB.toolMoveUpDown```
* ```VAB.toolNumbers```
* ```VAB.mousePrimary```
* ```VAB.mouseSecondary```
* ```VAB.mouseTertiary```
* ```VAB.testSave```
* ```VAB.testLoad```
* ```VAB.rotatePitch```
* ```VAB.rotateYaw```
* ```VAB.rotateRoll```
* ```VAB.setSymmetryMirrorMode```
* ```VAB.addFavorite```
* ```VAB.lockTarget```
* ```VAB.quitOrthoView```
* ```VAB.toggleConsoleToolbox```
* ```VAB.blueprintModeGamepad```
* ```VAB.launch```
* ```VAB.modifierGamepad```
* ```VAB.cameraZoomGamepad```
* ```VAB.cameraPanGamepad```
* ```VAB.rotatePartGamepad```
* ```VAB.toggleFilterGamepad```
* ```VAB.toggleCategoriesGamepad```
* ```VAB.toggleFrameOfReference```
* ```VAB.selectAllPrimaryAssembly```
* ```VAB.tooltipPageDown```
* ```VAB.tooltipPageUp```