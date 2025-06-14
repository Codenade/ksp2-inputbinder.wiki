Input Processors are functions that take the value of the binding's input (or the output of the previous Input Processor) and with some parameters, output a modified value which is then used by the game.

> [!TIP]
> For instance: You might want to combat stick drift by applying a AxisDeadzone processor to your Joystick or you may want to adjust the sensitivity of an axis using a Scale processor.

The UI of this mod allows you to add or remove processors using the "Processors" button.

## List of processors

* ### Axis deadzone
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#axis-deadzone

* ### Stick deadzone
  https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#stick-deadzone

* ### Clamp
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#clamp

* ### Invert
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#invert

* ### Invert Vector 2
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#invert-vector-2

* ### Normalize
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#normalize

* ### Normalize Vector 2
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#normalize-vector-2

* ### Scale
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#scale

* ### Scale Vector 2
  See https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#scale-vector-2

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