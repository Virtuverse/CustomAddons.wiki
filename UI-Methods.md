


## Methods

### set_padding

Adds padding to an element in relation to its parent.

```lua
set_padding{id=<str:element_id>, padding={l=<float:left padding>, t=<float:top padding>, r=<float:right padding>, b=<float:bottom padding>}}
```

### set_opacity

Sets the opacity of a widget (and all its' children), values can be in the range 0.0 -> 1.0

```lua
set_opacity(<str:element_id>, <float:opacity>)
```

### Set Position

Sets the position of any widget that's a direct child of a canvas widget. Important! This can only be used for widgets that were added to the screen via the ```add_to_canvas``` method.

```lua
set_position{id=<str:element_id>, position={x=<float:x_position>, y=<float:y_position>}
```
