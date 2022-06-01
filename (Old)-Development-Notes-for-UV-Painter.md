_Extremely short summary for the busy body : MaxScript, while still being updated, suffers from dependencies to older modifiers, from unstable code that can be hit by the same bugs that regular users find in the software and more. Version 2.0 might look weird to use, but it is the most stable way I found to make it work from within the limits of MaxScript._

Bold sentences are the important parts that shouldn’t be glossed over in case of a quick reading.

Here are some notes about the development of the UVPainter tool, explaining the choices that lead to how the tool works, while also going over everything that didn’t work and the inherent shortcomings of MaxScript. I’ll try to divide the notes in section based on the problem that had to be solved and per solutions attempted.

### Issue : Mouse Tracking and Editable Mesh Dependency
One of the mandates that acts as the foundation of version 2.0 was to remove the dependency the tool had to Editable Mesh. Since the modern user uses Editable Poly more and more, having to convert back and forth between the two Editables would often cause issues or simply cause annoyance. The challenge, however, was finding what caused the dependency to happen.

First cause for concern was the amount of meshop function calls (functions that requires an Editable Mesh to work) found all throughout the code. _**Luckily, meshop and polyop (same but Editable Poly) calls can be switched 1 to 1 without much concern, minus a few mismatch in return types (mostly returning as array vs returning as vector). So, they shouldn’t be what caused the issue.**_

After managing to replace all the meshop calls, I stopped receiving tris from the mousetrack function. Mousetrack is the built-in mouse tracking API given by Autodesk. In summary, it sends an event to our UVPaint function which includes what the mouse did, the state of a few keys (control, alt, shift) and the exact tri that can be found under the mouse. The latter of which now always returned “undefined” ever since my changes.

Unfortunately, _**mousetrack, despite being the recommended solution for tracking objects, hasn’t been updated in years and is dependant on an old version of the API’s raycasting solution which can only detect tris on Editable Meshes.**_ So, if I wanted to break the dependency, I would need to somehow fix or change this function call in a way that could work with Editable Poly.

Here’s what is required from the solution. Since mousetrack still outputs the right events for mouse movement and key states, I didn’t need to redo that part. All I needed was a way to detect the poly under the mouse at runtime with performance that remained reasonable on a model of up to 60 000 polys (as per an average AAA high-poly model).

_**My solution was as follows. A new raycasting solution was introduced a few Max versions ago called [RayMeshGridIntersect](https://help.autodesk.com/view/3DSMAX/2016/ENU/?guid=__files_GUID_3CF6FA6C_4CEA_4CC4_BACF_B2E40EF28C53_htm), where the software would generate a voxel grid of the given object which acts as a receiver for a raycast. Best part is that it supports raycasting onto Editable Poly.**_

Only issue is the precision. The RayMeshGridIntersect generation function requires that you give a size to the voxel grid, defaulting to 1 voxel width x height x depth. While being the most performant, it leads to a lot of precision issues. The worst being that the raycast stops detecting the object the moment it reaches a certain distance from its absolute top, as the picture shows.

![image](https://user-images.githubusercontent.com/7960042/171485082-5909a214-468d-4cca-85ce-7ccebd0fbf4e.png)

Increasing the size of the voxel grid seemed to reduce this lack of accuracy, but never get rid of it. However, at 100x100x100, I reached a level where issues aren’t really seen unless you search for them while keeping the performance steady. Best part is that the voxel grid takes as much performance on a larger mesh than a smaller one, more or less poly, since its size remains the same. I don’t have numbers but even on a 1 million poly mesh, it seemed to not impact the fps much.

With this new addition, in tandem with mousetrack, I was able to restore the original functionality with, from what I could see, minimal impact.

### Solution : Object State Verifier
One of the major issue that stemmed a lot of bugs in the original version of the tool is the inability for the tool to keep track of the state of the selected object as the user works with it. By that, I mean keeping track of whether or not an object is selected, if more than one object is selected, if the object has the proper modifier, if the object has the modifier but said modifier isn't selected and if all those restrictions are followed.

While there are no solutions made to do that from inside MaxScript, there was a way to hack a solution using pre-existing features. There are two types of callback inside 3DS Max : Change Handlers and Event Callbacks. Change Handlers are manually-made callbacks where the user can specify a specific situation where, if the state of the situation changes, it will trigger the callback ([more examples and better description](https://help.autodesk.com/view/3DSMAX/2017/ENU/?guid=__files_GUID_513285B3_DBF6_471E_B587_B5BE14D4D875_htm)). Event Callbacks are actual event handlers built in the code of Max where the user can link a callback to occur during specific stages of the software pipeline ([more examples and better description](https://help.autodesk.com/view/3DSMAX/2016/ENU/?guid=__files_GUID_C1F6495F_5831_4FC8_A00C_667C5F2EAE36_htm)).

After a lot of testing, the best result came from linking a callback to #modPanelObjPostChange, which is an event that triggers whenever the modifier panel refreshes for any reason. Stuff that create a refresh include selecting or deselecting an object, adding or removing a modifier and collapsing an object to a base type, which is all I need to keep track of the object's state.

Using that callback, I was able to create a very rudimentary state machine where the tool would keep track of the world state and give messages whenever the state would prevent the user to use the tool. Plus, I was now able to disable or re-enable buttons depending on the state, giving me more ways to prevent issues where the user could find a way to bypass checks.

### Issue : MaxScript’s Modifier-Dependant API
Now that I no longer had a need to keep using any meshop functions with the introduction of my modified mousetrack, I was able to go through the main pipeline of the tool to replace any meshop to their polyop variant. After a good while, I was able to convert the math used to properly calculate tris back in the original tool to calculate polys, giving me a rough, but functional prototype.

In order to properly keep track of this version in this text, I’ll call it **P1**.

That’s where I discovered the reason why, in addition to being dependant to Editable Mesh, the older version wouldn’t work if another modifier was added. Besides preventing edge cases from interactions between the tool and untested modifiers,_** all modification you do to the geometry or the mapping through code must be done via calling functions found directly onto the modifiers. This means that, at its core, you must choose a modifier and become dependant to it.**_ It just happened that, because of mousetrack, the older version chose Editable Mesh as its dependency.

P1, as it is a 1:1 conversion of the original tool, uses Editable Poly as its dependency. While functional, it comes with a big downside. Unwrap UVW, the modifier the artists need to be able to see maps painted in real time, doesn’t update itself if any modification is done after it has been added to the object. Thus, _**painting with P1 while an Unwrap UVW is on the object won’t show any of the painting results until you delete and re-add Unwrap UVW.**_

Because of that, I placed P1 on the ice and decided to try and move the dependency from Editable Poly to Unwrap UVW.

### Issue : Lack of Support for Geometry + Mapping Editing (plus bugs)
Here’s a summary of how the data is set-up for the next step. I have access to 3 sources of data to work with :

 * _**Poly Space : World space faces, edges and vertices queried from polyop. This is the regular data you use with edit poly or equivalents.**_
 * _**Geom Space : World space faces, edges and vertices queried from unwrapUVW. This is data similar to Poly Space, but with a twist. All the data is the same, but the order in which it is given follows the data order of Map Space.**_
_**Example : Face 6 on a cube has four vertices. When asked to polyop, they are given in the following order [7, 5, 3, 1]. However, Map Space sees them in the order [3, 1, 5, 7]. So, asking unwrapUVW for the same data in Geom Space will return [3, 1, 5, 7] rather than [7, 5, 3, 1].**_
 * _**Map Space : UVW space faces, edges and vertices queried from unwrapUVW. This data differs from the other two as they are located on the UV map, not in the world. There are no way to convert either Poly Space or Geom Space to Map Space.**_
_** I’m giving them names and descriptions so that you can follow the next part easier.**_

_**I must now take the data given by the math in P1 and apply it through Unwrap UVW rather than Editable Poly.**_ The API for it is much simpler for every function inside Unwrap is an equivalent of an action or a button found on the modifier itself. All I got to ask myself is “what is the proper order of operations I’d need to do in the modifier to reach the wanted result?”.

From inside Unwrap UVW, there are two approaches I could take to do the painting. _**First, the weld options allow me to take two vertices and glue them together. Second, the stitch option allows me to select vertices or an edge and glue it to its World Space relative.**_ I tried the first example using the data in P1 since I already had the ability to move the vertices where I wanted them to be. When that didn’t work as planned, I moved to the stitching solution as it wouldn’t deform the faces I tried to move if an accident would occur.

Unfortunately, I discovered quickly that it wouldn’t be as easy for one reason : _**Data has no built-in way to be converted between the three spaces found above.**_ While not as important between Poly and Geom Space since their data is the same, just in a different order, being unable to convert world vertex data to map vertex data makes everything more difficult, if not impossible.

I spent most of my time trying to find a way to bypass this limitation. However, I ended up with three key issues that are core to Unwrap UVW in a way where I cannot bypass them :

* If I do my math fully in Map Space, I have no way of knowing which vertex needs to be welded since that info is in World Space. As my days of searching showed me, there are no ways to know a Map Space vertex ID from a World Space vertex ID and vice versa. That’s because one WS vertex can equal to multiple MS vertex and vice versa. As many people state online, trying to do so would be more work than necessary. A few solutions were found, but I would often hit a wall where I needed data that wasn’t available, I received the wrong data or the method wouldn’t work for my purpose.
* As of Max 2008, it is possible to access Geom Space from Unwrap UVW using dedicated functions. However, stitching and welding, the two possible ways to make the painter work, both need Map Space vertices to work. So I cannot just input the data on the modifier in Geom Space and expect it to work.
* Final issue is bugs found in the API itself. Many times, where I believed I found a solution, the program wouldn’t do what it was supposed to do and made the solution impossible. Here are a few examples :
  * Stitching four polys together work, but stitching will stop working if I want the fourth internal edge stitched. That’s an issue that can happen in 3DS Max itself in certain cases, but it happens every time in code. The picture is the exact scenario, the bottom edge in the square that remains green can’t be stitched in code.
![image](https://user-images.githubusercontent.com/7960042/171485695-fb32027e-7aa7-4342-81bc-c1268f0c4da1.png)

  * In some cases where the data was verified as exact (as in, the edge’s ID is the right one and it is properly selected right before stitching), using the stitch command on the green arrow edge will stitch the red arrow edge instead. Trying again after that will cause the orange arrow edge to stitch. Third time finally stitches the green arrow one as intended.
![image](https://user-images.githubusercontent.com/7960042/171485721-6039580c-a877-4481-b225-b2498a5383c1.png)

  * Selecting two faces and clicking the stitch button results in one face stitching to the other at the edge where the two are neighboring. However, for no reason, sometimes, the face will stitch onto a face that wasn’t selected. I still don’t understand why for that one.
Seeing how I was unable to get the tool to do what I wanted using Unwrap UVW, **_I’ve decided to wipe the whiteboard clean and try to rework my plan so that I could deliver an upgraded version of the tool nonetheless._**

### Solution : Automation and Prevention
For this new version, _**I’ve decided to take P1 as the base since it was a fully functional, poly-based version of the tool.**_ The issue I had originally with it was the inability to view the modifications with an Unwrap UVW modifier as said modifier would need to be re-added for the modifications to appear.

In the original version of the tool, there were buttons for quick access to Collapse To > Editable Mesh and Collapse To > Editable Poly. Using this code, _**I was able to make it so, upon starting the painting process, it would collapse your mesh to Editable Poly and, once the painting is cancelled, it would re-add the Unwrap UVW automatically.**_ This would give a result that is like editing the mesh directly with UnwrapUVW on, but you lose the welded edges while painting for a moment. A bit disappointing, but fully functional and better than before.

The one important part in this case would be to railroad the artist into properly disable the tool after painting to revert to the Unwrap, in addition to preventing unstable side-effects from unplanned interactions. To do so, I’ve thoroughly tested every possible action that are available to the user while painting that isn’t painting, such as adding another modifier, deselecting the object or collapsing to another type of object, among many other. This was important as unstable behaviour and bypassing checks was easy to do in the older tool.

### Solution : Keep what Works
Since I was keeping the same math framework that was already existing in the original tool, I had the possibility of quickly porting the extra features, like Welding and Average Welding, from mesh to poly very quickly. This gave me extra time to work on an extra feature that, while not originally planned, was now easy due to this different take.

One of the big benefits from keeping the same pipeline as the older version of the tool was, for no better term, backward compatibility. Since I now knew the dependencies and quirks of the Editable Mesh version, I was able to add support for it in the tool. Just like the poly version, it would collapse the mesh to an Editable Mesh before re-adding an Unwrap modifier post-painting. Only difference is, like stated, it would use Mesh rather than Poly.