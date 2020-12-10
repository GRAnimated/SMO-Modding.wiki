### Info
**Prerequisites**

It's highly recommended to export a scale reference for your model. I recommend exporting ObjectData/Mario.szs as a .dae. You can also find a model on [The Models Resource](https://www.models-resource.com/nintendo_switch/supermarioodyssey/), but you may have to fix the scale in your 3D program for it.

<br />

**Blender**

**_Making the scene_**

To setup your scene for creating SMO models in Blender, start by going into your Scene options. Under the `Units` tab, change the `Unit Scale` from 1 to 100.
<p align="left">
  <img src="https://i.imgur.com/1tWGdwT.png">
</p>

Then, at the top right of the 3D workspace open the `Viewport Overlays` menu. In here, change the `Floor Scale` from 1 to 100.

<p align="left">
  <img src="https://i.imgur.com/Zq5DF9N.png">
</p>

<br />

**_Importing Materials_**

You cannot directly import material settings, but you can import all the maps for one in a few clicks.

**Step 1:** First, you will need to change the color channels of all the `_nrm` maps for your material. Change them all to include the `Blue` channel.
<p align="left">
  <img src="https://cdn.discordapp.com/attachments/336144991871303682/786473344047382568/20201210-0407-t.gif">
</p>

Then, export all the textures of your material.

**Step 1.5 (Skip if already done):** After exporting your material's texture, enable the Node Wrangler addon in Blender. 

<p align="left">
  <img src="https://i.imgur.com/kkKpfyb.png">
</p>

Next, you'll want to add `alb` to the texture detection list so it loads the base color of your material.

<p align="left">
  <img src="https://cdn.discordapp.com/attachments/336144991871303682/786469700501897216/20201210-4929-t.gif">
</p>

**Step 2:** Now, go to the Shading workspace. Select the Principled BSDF in your material and do `CTRL + SHIFT + T`. Then, locate and select your textures.

<p align="left">
  <img src="https://i.imgur.com/IMJZnbD.png">
</p>

**Step 3:** Between the roughness texture and Principled BSDF, press `SHIFT + A` and add an `Invert` node. Odyssey's roughness is inverted from Blender's.

<p align="left">
  <img src="https://cdn.discordapp.com/attachments/336144991871303682/786474856577105920/20201210-1007-t.gif">
</p>

You should be done at this point! Adjust the material to your liking, namely the specular and normal map strength.
