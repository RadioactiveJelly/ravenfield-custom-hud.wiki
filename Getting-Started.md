Before you go to the scripts, first let's get started on how to create a basic set up for creating a new HUD. It's important to note that this assumes you're somewhat familiar with setting up mutators and have some familiarity with Unity's UI system. **This wiki is not a tutorial for either of those things.** 

This wiki also isn't a Ravenscript tutorial, and is mainly for helping those who want to use these scripts for HUD creation without ever touching the code side of things.

Helpful Tips
=====
In order to make sure you're dragging the right component into a Scripted Behaviour's targets, I highly suggest you open a second inspector window.

First, click the button encircled in the image below.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/secondWindowStep1.PNG)

Next, click "Add Tab" then "Inspector"

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/secondWindowStep2.png)

Lastly, move both inspectors side by side, then press the little lock icon to lock one of them to the Scripted Behaviour you're putting the components into.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/secondWindowStep3.PNG)

Setting Up A HUD
=====
First things first, let's begin by setting setting up your HUD.

Hierarchy Set Up
-----

You'll want to start by creating an empty GameObject to hold everything. This will be the prefab you'll put into the MutatorContentMod component later on. This will also be where you put the CustomHUD_Main script and its corresponding DataContainer. **I will refer to this as your root.**

Next you should create a Canvas object inside your empty GameObject. **This needs to be set up this way so the script can properly enable and disable the entire HUD as needed.** 

Next you'll want to create two more empty game objects. One for your weapon HUD, and another for health. Your GameObject's set up should now look like this in the hierarchy.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/setup3.PNG)

Canvas Settings
-----

For the canvas, refer to the image below for the settings I use.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/setup2.PNG)

None of these are necessary, but these are the settings I've found to work the best.

CustomHUD_Main
-----

Now let's set up the CustomHUD_Main script. All you have to do here is add a ScriptedBehaviour to your HUD's root. Make sure to also add in a Data Container. Now all you need to do is fill in the targets and entries as specified by the [documentation](https://github.com/RadioactiveJelly/ravenfield-custom-hud/wiki/CustomHUD_Main). 

Your set up should look like this: 

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/setup4.PNG)

Optimizations!
=====

These are just some minor optimizations you can do on your part to help minimize the performance impact of your HUD.

Make sure to **turn off Raycast Target** on all your elements. Since these are non-interactable elements anyways, this is unneeded.

For Text elements other than the weapon name, **turn off Rich Text**! Even if you aren't using rich text, this still has some overhead for performance. You should also turn off Best Fit, as this also has some performance overhead.

