Input processors are functions that can be applied to the values of inputs. For instance: You might want to combat stick drift by applying a AxisDeadzone processor to your Joystick or you may want to adjust the sensitivity of an axis using a Scale processor.

The UI of this mod allows you to add or remove processors using the "Modifiers" button.

## List of processors

* ### AxisDeadzone
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#axis-deadzone

* ### Clamp
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#clamp

* ### Invert
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#invert

* ### Normalize
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#normalize

* ### Scale
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#scale

* ### Map
  ___Custom processor___  
  Based on https://www.arduino.cc/reference/en/language/functions/math/map/
  ##### Description
  Re-maps the input from one range to another.
  ##### Parameters
  in_min: The lower end of the input range.  
  in_max: The upper end of the input range.  
  out_min: The lower end of the output range.  
  out_max: The upper end of the output range.