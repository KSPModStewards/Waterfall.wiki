This page describes the Waterfall ingame editor. 

# Activating the Editor

Go to the `GameData/Waterfall/WaterfallSettings.cfg` file and look for `ShowEffectEditor = false`. Change this to `ShowEffectEditor = true`. This will cause the Waterfall Editor button to appear on the toolbar in flight . Click the button to open the toolbar. 

<toolbar image>

The editor is only useable when a part exists on the craft that has the appropriate MODULE added to its config file (see [here](https://github.com/post-kerbin-mining-corporation/Waterfall/wiki/ModuleWaterfallFX#2-add-the-module-to-your-part)).

# Editor Overview

<editor image> 

There are four main panels to work with, the Modules panel, Export panel, Controllers panel and Effects panel. If you are using Templates, a Templates panel will show up. 

# Modules Panel
The modules panel shows all the ModuleWaterfallFX modules you have on the craft that is loaded. This will show more entries if you have more than one engine part on the craft, or maybe an engine with multiple modes. 

# Export Panel
The Export panel is where you export your generated effect. Export functions copy data to the clipboard. 

# Controller Panel
The Controller panel is where you work with controllers. You can add new controllers, delete existing ones and edit their parameters.

# Effects Panel
The Effects panel is where you create Effects by adding Effect Models, configure them, and set up Effect Modifiers to link the Effects to Controllers

## Effect Widget
### Effect Transform Controls
### Material Editor
### Light Editor
### Effect Modifier Panel