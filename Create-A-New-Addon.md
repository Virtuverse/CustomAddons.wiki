## Project Structure

What follows is the minimum required structure for a custom Addon:

```
/Addons
    /<Your_Custom_Plugin>
        /Content
        config.json
        <Your_Custom_Plugin>.lua
```

## Creating A New Addon:

1. **Create a new directory within the Addons folder within your Virtuverse install directory.**

[[https://github.com/Virtuverse/CustomAddons/blob/wiki/addon_folder.png]]

2. **Add/Create the required files for the new Addon**

[[https://github.com/Virtuverse/CustomAddons/blob/wiki/addon_contents.png]]

3. Continue to modify the ```config.json``` and main ```.lua``` file covered in the sections below.

## config.json
For full configuration reference please see: **TODO**

Using our WeaponHUD UI config as an example: 

```
{
    "name": "WeaponHUD",
    "developer": "Virtuverse AB",
    "addon_url": "https://virtuverse.io",
    "version": "0.0.1",
    "supports_version": "0.8.0",
    "enabled": true,
    "config": {}
}
```

Edit the fields to reflect your Addons name, if you intend to distribute the addon to other Colonists don't put any personal information within the configuration file!

```supports_version``` needs to be in the format '<major>.<minor>.<revision>' which should be set for the version of Virtuverse the addon has been developed for. During Alpha, If the supported version of the game is not the same as the '<major>.<minor>' components of the supported version the Addon will be automatically disabled on startup.  

The ```config``` section is covered in detail on the config page. It allows users to further customise the functionality of an Addon with runtime configuration changes exposed within the Addon management UI.

## Implementing Custom UI

Now for the fun part! We're going to be creating an in-game digital clock, so players don't get too lost playing Virtuverse.

Opening up the .lua file you created above in your IDE or editor of choice (Fin uses Brackets at the moment, but Sublime Text 2 is another great choice!). 

The first thing we need to create is an initialization function, this is the entry point that is called for every plugin as the Addon is instantiated within the game engine. 

**Note:** ```-- ``` before any line is a comment. And is purely instructional and doesn't need to be included.

```lua
-- Storing a local reference to the player configuration options
config = nil
-- We'll also want to store a reference to our clock text at a later point too, so lets store that now
time_text_id = nil

function initialize(driver, config)
    -- These two are general boilerplate which is required 
    store(driver)
    _ENV.config = config
    
    -- We'll define a function later to actually draw the UI for the clock
    draw_ui()
        
    -- This tells the engine we want to register another function called "on_tick" that we'll define later too.
    register_tick("on_tick")
    end
    
    -- Telling the engine we started up successfully
    return "INIT_SUCCESS"
end
```

Now we can move straight on to actually drawing the clock UI. Most commands for creating UI elements are prefixed with ```draw_``` and return an object which has an id field that can be referenced to access the element after the fact. See the full reference for more commands and what arguments they take. We won't be diving too much into the details here, but this ```draw_ui``` function is creating all the necessary components for the clock. 

```lua
function draw_ui()
    main_panel = draw_panel()
        
    box = draw_size_box{width=200, height=60}
    add_to_root_panel{child=box.id, parent=main_panel.id, anchors={xmin=0.0, ymin=0.0, xmax=0.0, ymax=0.0}, offset={l=45.0, t=5.0, r=140.0, b=40.0}, alignment={x=0.0, y=0.0}}

    overlay = draw_overlay()
    add_to_panel{child=overlay.id, parent=box.id}

    bg_image = draw_image()
    add_to_panel{child=bg_image.id, parent=overlay.id}
    set_opacity{id=bg_image.id, opacity=0.6}

    time = draw_text{text="", font="semibold", size=16}
    _ENV.time_text_id = time.id
    add_to_panel{child=time.id, parent=overlay.id}
end
```

And finally, we can set up the ```on_tick``` event that is called every frame of the game and lets us actually update the text.

```lua
function on_tick(dt)
    -- Called on every game tick - Don't make it too expensive!
    current_time = os.date("%H:%M:%S")
    -- Use the global variable we set earlier for the time text field and update the text
    set_text{id=time_text_id, text=current_time}
end
```

And that's it! When you next run the game or type ```/reload``` into chat, it should pull in your local changes and you should now see your newly created clock in the top corner of the screen!

[[https://github.com/Virtuverse/CustomAddons/blob/wiki/addon_clock.PNG]]

Here's what it looks like ingame (With some extra modifications!). As an exercise - try and see if you can add the config options shown here and replicate the same functionality on your clock. Or make it completely differently - the power is now in your hands!

## Debugging

Within the Addon UI (Esc -> Addons) there is a Log tab that will display any errors the configured Addons have raised (Limited to the last 100).

For more advanced debugging: Read <here: todo>

