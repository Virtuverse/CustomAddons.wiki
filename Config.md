## Configuration of Addons

Addons, by their nature, are highly customizable. However, what do you do if you want to put further control into the user's hands? It's pretty simple! Using the ```config.json``` file you can expose variables that users can set themselves to customize how your Addons behave.

### config.json

The ```config.json``` file lives at the root directory of your Addon. By default it will have the following fields:

```
{
    "name": "WeaponHUD",
    "developer": "Virtuverse AB",
    "website": "https://virtuverse.io",
    "version": "0.0.1",
    "supports_version": "0.8.0",
    "description": "",
    "replaces": [],
    "config": {
        ...
    }
}
```

The fields are as follows:

* **REQUIRED: name:** The name of the addon, is what will be shown to players in-game via the Addon UI
* **developer:** For use if you want to put your, or your groups, name against the addon. 
* **website:** Again for use in showing a website URL, these will be clickable in-game to take a user directly to your website.
* **REQUIRED: version:** The version for this build of the addon.
* **REQUIRED: supports_version:** The version of the game this addon supports. Note: If an addon gets too far out of date, the game will automatically disable it.
* **description:** A description for the addon, and what it does.
* **replaces:** A list of internal system UI's this addon replaces, these will no longer be loaded if this addon is enabled.
* **config:** A nested structure of configurable options that are presented to the user of the Addon.