These are the annotations which can be used to set details about the alphabet of the experiment. Below all annotations are showcased together with a small example.

Currently, all primitives and strings are allowed as parameters. Furthermore, we have a specific set of JavaFX parameters.
Examples of parameters are: int:5, string:some_string, char:v and javaFX:mouse_press.

### @FunctionSymbol
The annotation Function Symbol is used to create a new input symbol for this function.

### @FieldMethodSymbol
The annotation type Function Symbol is used to create input symbols for methods which could be executed on this field. For example, if you have got a field 'Button b' in your class, you can annotate it with this annotation and create an input symbol for methods executable on this field such as setVisible(boolean).

### @WidgetSymbol
The annotation type {@code hermielab.annotations.abstraction.WidgetSymbol} is used to create input symbols for events which could be handled by this widget. Currently all supported events are: Currently the supported events are: "mouse_drag_detect", "mouse_click", "mouse_drag", "mouse_enter", "mouse_exit", "mouse_move", "mouse_press" and "mouse_release"
