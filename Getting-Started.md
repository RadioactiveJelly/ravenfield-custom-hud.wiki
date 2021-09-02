Before you go to the scripts, first let's get started on how to create a basic set up for creating a new HUD. It's important to note that this assumes you're somewhat familiar with modding in Ravenfield already, and are also somewhat familiar with how setting up Scripted Behaviours work. I'm also assuming you're somewhat familiar with Unity's UI system. **This is not a tutorial for either of those.**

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

You'll want to start by creating an empty GameObject to hold everything. This will be the prefab you'll put into the MutatorContentMod component later on. This will also be where you put the CustomHUD_Main script and its corresponding DataContainer.

Next you should create a Canvas object inside your empty GameObject. **This needs to be set up this way so the script can properly enable and disable the entire HUD as needed.** 

Next you'll want to create two more empty game objects. One for your weapon HUD, and another for health. Your GameObject's set up should now look like this in the hierarchy.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/setup3.PNG)

Canvas Settings
-----

For the canvas, refer to the image below for the settings I use.

![](https://github.com/RadioactiveJelly/ravenfield-custom-hud/blob/master/CustomHUD_Documentation/images/setup2.PNG)

