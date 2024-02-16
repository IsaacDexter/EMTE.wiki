# Instruction Sheet for Participants

> Project Reference Number:
> 21015349
> Title of Study:
> Exploring the Usability of Non-Euclidean Authoring Tools
> Researcher:
> Isaac Dexter

You will have the chance to use a prototype toolset for creating non-Euclidean spaces. This toolset has some similarities to contemporary engines. If you are familiar with game engine controls, using this software should come very naturally to you.

## Using the Toolset

![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/c247b6f5-737b-4237-8bdf-8745af6695c9)
 

### Viewport
The main portion the screen is the viewport. It represents the view of a first-person debug camera in the scene. It can be controlled by the developer using the following controls:

#### Keyboard Controls
> W:	Move camera forward

> S:	Move camera backward

> A:	Move camera left

> D:	Move camera right

> Z:	Move camera up

> X:	Move camera down

#### Mouse Controls
> Left Click + Mouse Movement:	Turn camera

> Right Click:	Select object

_Note that selecting objects with right click is inconsistent. It is advised to rely on the scene graph for selecting objects._

### Scene Graph

The scene graph lists all of the objects in the current level, or scene. Objects are listed by name, and the currently selected object is listed in a lighter colour. Left clicking on an object’s entry in the scene graph will select it. 

Additionally, the New Scene Object and New Portal buttons allow for the creation of new objects. 

_Be aware, these new objects may have to be selected before they can be modified._

### Properties Editor
The properties editor lists the properties of the currently selected object. If no object is selected, this window will be blank. Certain properties are only available for certain types of object, such as portals. Most properties can be modified.

#### Name
The name of the object as it appears in the scene graph. An objects name cannot be blank. 

_Objects sharing the same name can be confusing or display anomalous behaviour, so it is advised to give objects unique names._

#### Position, Rotation, Scale, Forward
The selected object’s transform is given as sets of 3 values, representing the (x, y, z) value for that property. Each property can be clicked and dragged or typed into. Forward is a read-only value, representing the orientation.

_If a portal appears incorrectly, try rotating it. It is likely oriented incorrectly._

#### Model, Texture

![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/c5b879e5-101c-4839-bc0e-0aa348a30c83)
 

An object’s model and texture can be set by selecting from a dropdown. A variety of preloaded options are available by default, or additional options can be loaded using the Load button. 

##### Load
 
![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/3a5383f5-959c-448d-b749-d4c20be2e36a)

Clicking the load button opens a small popup with two fields: 

* Path, for entering a local path to the texture to be loaded.
* Name, for entering a name as the texture appears in the dropdown.

_Currently, additional models cannot be loaded. Textures can only be loaded if they use the .dds format._

#### Other Portal
 
![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/126bdd67-aed4-40fc-8265-540205cff06b)

This property appears in place of texture when a portal is selected. It is a dropdown listing all of the portals in the scene. One of these can be selected as this portal’s other portal, or the portal to connect to. 

_This will not set the other portal’s other portal to be this portal. To connect two portals, each portal’s other portal must be set manually._
_Setting a portal’s other portal to be itself will disable the portal._

## Additional Controls
> Numpad 1-3:	Load Scene 1-3

> F11/Alt + Enter:	Enable Fullscreen

> Escape:	Quit


_Note that full screen can cause some visual artefacts with the portals. If these persist, try switching back from full screen._

### Scenes
1. Multicoloured Room
1. Disconnected Rooms
1. Long and Short Tunnels
 
***

## Instructions
### Multicoloured Room
This is the starting scene you’ll be loaded into. There is no objective here, simply experiment with the various controls. When you’re ready to move onto the next scene, hit Numpad 2.

### Disconnected Rooms
 
![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/9903ad36-a657-4cdc-b1ef-c2931cb96791)

Figure 1 An example of how the scene could look, with the two rooms connected.
This is the second level. Unlike the first scene, there is an objective here: Try to connect the two otherwise disconnected rooms using a pair of portals (See Figure 1). When you’re done, hit Numpad 2 to move onto the final scene.

### Long and Short Tunnel
 
![image](https://github.com/IsaacDexter/DirectX-12-Framework/assets/90466022/9c8c8f59-aed4-464f-928f-a73c473c7723)

Figure 2 The desired effect, with the short tunnel appearing long on the inside and vice-versa.
This is the final scene. The goal is to make the short tunnel appear long on the inside, and the long tunnel short on the inside (see Figure 2). When you are ready to finish the demonstration, hit Escape.
