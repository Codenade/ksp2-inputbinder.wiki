Input processors are functions that can be applied to the values of inputs. For instance: You might want to combat stick drift by applying a AxisDeadzone processor to your Joystick or you may want to adjust the sensitivity of an axis using a Scale processor.

The UI of this mod allows you to add or remove processors using the "Modifiers" button.

## List of processors

* ### [AxisDeadzone](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#axis-deadzone)
  ##### Description
  Can be used to apply a deadzone to an axis.
  ##### Parameters
  min: If the input is less than min the output is set to 0.  
  max: If the input is greater than max the output is set to 1.

* ### [Clamp](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#clamp)
  ##### Description
  Constrains the output within a specified range.
  ##### Parameters
  min: Lower limit  
  max: Upper limit

* ### [Invert](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#invert)
  ##### Description
  Changes the sign of the output value. (eg. 1 => -1, -2 => 2, ...)

* ### Map
  ___Custom processor___  
  ##### Description
  Re-maps the input from one range to another.
  ##### Parameters
  in_min: The lower end of the input range.  
  in_max: The upper end of the input range.  
  out_min: The lower end of the output range.  
  out_max: The upper end of the output range.

* ### [Normalize](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#normalize)
  ##### Description
  The input is normalized within the range of min ... max. If min >= zero the input is normalized between 0 and 1. If min < zero then the input is normalized between -1 and 1.
  ##### Parameters
  min  
  max  
  zero

* ### [Scale](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Processors.html#scale)
  ##### Description
  Multiplies the input by a factor.
  ##### Parameters
  factor: The input is multiplied by this value.