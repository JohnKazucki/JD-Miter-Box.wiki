## Overview
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20overview.gif) <br />
Align Face is quite a complex tool. While some inputs are simple toggles (i.e. the current mode) others use the cursor as input.

For this reason certain parameters have a "modifying" state. This state is entered by pressing the corresponding key for that parameter. <br />
To lock the parameter, either press the same key again, or press the key to edit another parameter (automatically locking the parameter that was being modified) <br />

This allows for previewing and inspecting the result before confirming it.

***
## Mode (V)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20modes.gif) <br />
Align Face comes with 3 modes: <br />
* Slide: move vertices along connected edges/faces with respect to the rotation
* Rotate: purely rotate around highlighted edge
* Project: project vertices along base orientation to match rotation <br />

Depending on the situation, each has its pros and cons. Not every parameter is applicable to every mode. <br />
Only parameters that affect the current mode are shown in the tooltip UI.

## Base Orientation (B)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20base%20orientation.gif) <br />
For non planar selections, the tool needs a reference plane to rotate off of. This is called the Base Orientation. <br />
It is represented by a translucent plane and yellow line, and by default uses the active face in the selection as the reference. <br />
By pressing B, this orientation plane can be changed to any face in the scene. But usually one of the faces in the selection suffices.

## Angle (G)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20angle.gif) <br />
Can be adjusted by pressing G, it is represented by the yellow arc centered at the rotation axis. <br />
The arc is always the smallest angle relative to the Base Orientation. <br />

When not in any mode the following keys can be used to tweak the angle: <br />
* I - reset angle to 0
* O - reduce the angle by 45 degrees
* P - increase the angle by 45 degrees <br />
Especially the latter two can be used to easily offset the selection 90 degrees from another face in combination with Align to Face (F).

## Angle Snapping (Ctrl)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20Angle%20Snapping.gif) <br />
Absolute angle snapping can be toggled by pressing the Ctrl key.

## Rotation Axis (R)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20rotation%20axis.gif) <br />
The axis around which the selection will rotate. It defaults to one of the edges in the selection. But can be changed by pressing R

## Align to Face (F)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20align%20to%20face.gif) <br />
By pressing F the selection can be aligned to another face in the scene. The tool will find the smallest angle between the Base Orientation and the highlighted face. <br /> 
A yellow line will show the normal of the highlighted face at the cursor position. Keep in mind that the tool isn't always able to exactly match the orientation of the highlighted face, depending on which edge is used as the rotation axis.

## Align to Axis (F)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20align%20to%20axis.gif) <br />
While in the Align to Face mode (F), pressing the X, Y and Z keys will align to the object and world axis instead. <br />
It will cycle between Face, Object X/Y/Z, World X/Y/Z and back to Face alignment. (Axis depends on which associated key is pressed)

## Projection Direction (N)
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/Align%20Face%20-%20Projection%20Direction.gif) <br />
**Only available in Slide and Project modes!** <br />
When aligning the selection to another face or axis, it can be beneficial to change the direction in which vertices are slided or projected. <br />
By pressing N, this direction can be toggled between Base (the orientation plane) and Target (the axis or face that is being aligned to)