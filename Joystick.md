# Function
`Joystick` is a control input component that is designed to replicate the functionality of a joy-stick.

# Completion Status
All proposed interface methods except for `setSubChanVal()` and `configure()` have been implemented and tested. It is currently unplanned whether `subSubChanVal()` will be implemented at all. The `configure()` method will have an implementation. However it is currently unplanned how to implement this. Some uniformity between all PWidgets components is desired.

# Class Files
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/controls/Joystick.java">`com.tronacademy.phantom.controls.Joystick`</a>

# Usage Example
See the <a href="https://github.com/sudo-g/ControlInputTest/blob/master/src/com/tronacademy/test/JoystickTest.java">`JoystickTest`</a> example Activity.

# Notes for Extension
The `Joystick` class was designed for extension in mind. 
+ Overriding `loadGraphics()` allows custom path for sprites.
+ Overriding `configure()` allows a custom interface for configuring this control input.
+ Overriding `indicateTouchable()` allows custom behavior and appearance of sprite when this control input is in its disabled state.
+ Overriding `releaseTracker()` allows custom behavior on the event that the joy-stick tracker is released.
+ Both `getTrkrRad()` and `getBaseRad()` can be accessed from the extended class, giving access to the respective information for implementing custom behaviors.
