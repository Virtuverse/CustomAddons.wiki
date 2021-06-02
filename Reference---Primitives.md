# Primitives

Primitives are all the elements you can create and work with as a Virtuverse Addon. Most primitives can have one or more children attached to them.

## List of Elements

Here is an exhaustive list of elements we currently (or will) support. 

- [x] Canvas
- [x] Image
- [x] Overlay
- [x] Text
- [x] Size Box
- [x] Button
- [x] Vertical Box
- [x] Horizontal Box
- [ ] Text Box
- [ ] Checkbox
- [ ] Border
- [x] Progress Bar
- [ ] RichText
- [ ] Dropdown
- [ ] Scale Box
- [ ] Scroll Box
- [ ] Widget Switcher
- [ ] Spacer

More features and methods will be added over time, so check back regularly for more information on each of these!

# Primitive Reference

## Adding Children

Adding a child to another widget, where it's supported, is very simple. Simply calling:

```lua
add_to_panel{child=<required:str:child_id>, parent=<required:str:parent_id>, halign=<str:horizontal_alignment:default=fill>, valign=<str:vertical_alignment:default=fill>}
```

Will add the child widget once it's been created into the parent.

**halign** is one of **left, centre, right, fill**

**valign** is one of **top, centre, bottom, fill**

Both of these determine how the content aligns or fills the available space of their parent. 

## Canvas

- :heavy_check_mark: Supports Multiple Children
- :heavy_check_mark: Supports full repositioning of Children

This is the root container for all UI elements that an Addon can use. A canvas lets you set the absolute positions of their children independently.

### Creation

```lua
main_canvas = draw_canvas()
console_log(main_canvas.id)
```

### Attaching Children

```lua
add_to_canvas{child=<required:str:child_id>, parent=<required:str:parent_id>, anchors=<table:anchors>, offset=<table:offsets>, alignment=<table:alignment>}
```

**anchors:** 

A set of coordinates to determine the anchor point for the child you're attaching to the canvas.

Example: ```{xmin=0.0, ymin=0.0, xmax=0.0, ymax=0.0}```

<img src="https://github.com/Virtuverse/CustomAddons/blob/wiki/anchors.png" width="60%" height="60%"/>

The values of an anchor go from **0.0** to **1.0** And refer to where the widgets anchor point starts and ends. Anchoring a widget to the center of the screen would be: ```{xmin=0.5, ymin=0.5, xmax=0.5, ymax=0.5}``` and anchoring it to the entire right hand side of the screen (the blue bar) would be ```{xmin=1.0, ymin=0.0, xmax=1.0, ymax=1.0}```

**offset:** ```{l=<float:left offset in pixels>, t=<float:top offset in pixels>, r=<float:right offset in pixels>, b=<float:bottom offset in pixels>}```

Offsets let you define the full size of the child you're attaching to the canvas. As an example using a child anchored to the top left of the screen:

<img src="https://github.com/Virtuverse/CustomAddons/blob/wiki/canvas_offset.png" width="60%" height="60%"/>

This offset: ```{l=45.0, t=5.0, r=140.0, b=40.0}``` would start the widget 45 pixels offset to the right and 5 from the bottom of the anchor point. Because of the anchoring, the right and bottom offset now define the total area assigned to the widget, being 140 pixels wide and 40 pixels high.

Offsets can be negative

**alignment:**

Alignment is a translation of where to place the widget in relation to its origin point (usually the top left corner of the widget), the default is ```{x=0.0, y=0.0}```.

<img src="https://github.com/Virtuverse/CustomAddons/blob/wiki/canvas_alignment.png" width="60%" height="60%"/>

As per this image you can move the entire widget around its origin point using the alignment. Setting both to 0.5 would center the widget on its origin.

## Overlay
- :heavy_check_mark: Supports Multiple Children

An overlay lets you draw multiple widgets at the same level in the hierarchy that can overlap each other. 

```lua
overlay = draw_overlay()
```

## Vertical & Horizontal Box
- :heavy_check_mark: Supports Multiple Children

Vertical and Horizontal boxes allow for widget children to align evenly fill the box's dimensions.

```lua
vbox = draw_vbox()
hbox = draw_hbox()
```

```lua
vbox = draw_vbox()

image_1 = draw_image()
image_2 = draw_image()
add_to_panel{child=image_1.id, parent=vbox.id, valign="fill", size={"rule": "fill", 1.0}}
add_to_panel{child=image_2.id, parent=vbox.id, valign="fill", size={"rule": "fill", 0.5}}
```

Will add two images to a vertical box, with the first taking up 2/3rds (1.0 / 1.0 + 0.5) of the total size of the vertical box, and the other taking up the remaining third.

## Size Box
- :heavy_check_mark: Supports One Child

Size boxes can contain one child and you can specify exact dimensions for them.

```lua
size_box = draw_size_box{width=600, height=160}
```

## Scale Box
- :heavy_check_mark: Supports One Child

Scale boxes can scale their inner content to fit the dimensions of their parent.

```lua
scale_box = draw_scale_box()
```

## Text
- :x: Supports No Children

Text lets widgets render text on the screen, cannot have children.

```lua
equipment_text = draw_text{text=<str:text>, font=<str:font:default="regular">, size=<int:font_size:default=12>, colour=<str:colour>}
```

Font is currently static and set to Virtuverse's main game font, it can take the value of either 'regular', 'bold' or 'semibold'
Colour is a string colour struct that looks like ```"(R=0.0,G=1.0,B=0.1,A=1.0)"```

### Methods

**set_text:** will set the text on a particular text widget.

```lua
set_text(<str:text_widget_id>, <str:text>)
```

**text_align:** Aligns the text

```lua
text_align(<str:text_widget_id>, <str:alignment>)
```

Where alignment is one of: 'left', 'centre', 'right'

## Image
- :x: Supports No Children

Images support rendering of any image file (.png) stored within the ```Content``` directory in your addon folder.

```lua
image = draw_image(<str:image_filename>, <str:colour>)
```

Where the image_filename is the filename of the image within the ```<Addon>/Content``` folder.
Colour is a string struct that takes the form: ```"(R=0.0,G=1.0,B=0.1,A=1.0)"```

## Progress Bar
- :x: Supports No Children

Progress bars fill based on a percentage value passed to them (from 0.0 to 1.0).

```lua
reload = draw_progress_bar{bg=<str:background_image>, fill=<str:fill_image>}
```

You can pass both a background and fill image to use as the texture.

### Methods

```lua
set_percent(<str:progress_bar_id>, <float:percent>
```

## Button
- :heavy_check_mark: Supports One Child

Buttons allow players to interact with widgets

```lua
btn = draw_button(<str:button_type>)
```

**button_type:** Can either be unset or X at the moment, where X renders a close button. Leaving it unset gives a transparent button. 

TODO: Custom button images

### Methods

All button methods take an id, action and target_id that gets passed on to the action.

These examples all use built-in helpers that use the driver system for performing actions, such as fading in, or removing UI elements from the widget hierarchy. 

```lua
on_btn_hover(btn.id, "driver::fade_in", box.id)
```

```lua
on_btn_unhover(btn.id, "driver::fade_out", box.id)
```

```lua
on_btn_click(btn.id, "driver::destroy", box.id)
```