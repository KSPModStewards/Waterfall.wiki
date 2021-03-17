This page describes the Waterfall ingame editor. 

# Activating the Editor

Go to the `GameData/Waterfall/WaterfallSettings.cfg` file and look for `ShowEffectEditor = false`. Change this to `ShowEffectEditor = true`. This will cause the Waterfall Editor button to appear on the toolbar in flight . Click the button to open the toolbar. 

![](https://imgur.com/CNdb5nH.jpg)

The editor is only useable when a part exists on the craft that has the appropriate MODULE added to its config file (see [here](https://github.com/post-kerbin-mining-corporation/Waterfall/wiki/ModuleWaterfallFX#2-add-the-module-to-your-part)).

# Editor Overview

![](https://imgur.com/h3tRq4J.jpg)

There are four main panels to work with, the Modules panel, Export panel, Controllers panel and Effects panel. If you are using Templates, a Templates panel will show up. 

# Modules Panel
The modules panel shows all the ModuleWaterfallFX modules you have on the craft that is loaded. This will show more entries if you have more than one engine part on the craft, or maybe an engine with multiple modes. 

Click on a module to load it up, and start editing it. 

# Export Panel
The Export panel is where you export your generated effect. Export functions copy data to the clipboard. Two export functions are available:

* **Generate Module**: generates a full ModuleWaterfallFX, with all controllers and EFFECTS
* **Generate Template**: generates a Template based on the current set of Effects, with the name specified in the text area. 

# Controller Panel
The Controller panel is where you work with controllers. You can **add** new controllers, **delete** existing ones and **edit** their parameters.

![](https://imgur.com/prN7fqk.jpg)

Each Controller can be overridden from the UI by clicking the toggle beside it. You can then use the sliders to adjust the input sent to the effects to test out different throttles or atmospheric conditions. Click the toggle again to return control to the game.

## Add New/Edit

Adding or editing a controller brings up the Add/Edit window.

![](https://i.imgur.com/RR3z9uN.jpg)

Here, you can choose several things

* Controller Name: the name of the controller, used by Effect Modifiers to refer to it.
* Controller Type: the type of the controller. See [Controllers](https://github.com/post-kerbin-mining-corporation/Waterfall/wiki/Controllers) 

# Effects Panel
The Effects panel is where you create Effects by adding Effect Models, configure them, and set up Effect Modifiers to link the Effects to Controllers

## Effect Widget
### Effect Transform Controls
### Material Editor
### Light Editor
### Effect Modifier Panel