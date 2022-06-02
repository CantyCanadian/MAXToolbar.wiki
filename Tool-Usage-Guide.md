# UV Painter

![painting](https://user-images.githubusercontent.com/7960042/171531464-d43b302e-eb79-4902-ab35-aa92da8c14c0.gif)

The UV Painter is a tool that allows you to paint over your mesh directly from the viewport inside 3DS Max 2014+, editing their UV maps in realtime without having to import the model inside another program.

In order to use the tool, all you have to do is open it by running its script, select the object you want to paint over, collapse it to an Editable Poly (if you want to paint by polys) or Editable Mesh (if you want to paint by tris). Finally, add an Unwrap UVW. Doing all this should enable the Start Painting button. If you have an error, please refer to the error list found later on this page.

If you want to fill, just select the options you'd like (options are shared between painting and filling), then click Start Filling and select where to start the fill. _**Please note that filling takes more and more time the more faces your mesh has.**_ For the sake of performance and to prevent crashes, fill painting is locked to 1200 faces and under. You can direct which faces can be filled by selecting them and clicking the "Sel." button. Doing so is also limited to 1200 faces, but can be more controlled.

_Please note that, to allow your tool to update and start working, your modifier panel must be visible on your right toolbar._

## Controls

When Start Painting is clicked, your mesh will collapse into Editable Mesh or Editable Poly, depending on your enabled mode.

_**While you are painting :**_

* Left Click : Takes the initial face and starts painting all the faces under your mouse using that initial face as base.
Control + Left Click : Weld the vertices painted-on as-is without moving the faces. Good to quickly re-attach a face if the vertices are already placed properly.
* Right Click : Leave painting mode, giving your mesh an Unwrap UVW modifier to see your progress.


_**While you are filling :**_

* Left Click : Selects a face and starts filling neighboring faces using the angle limit.
* Right Click : Leave filling mode, giving your mesh an Unwrap UVW modifier to see your progress.

## UI Rundown

![image](https://user-images.githubusercontent.com/7960042/171530922-250a8a96-2252-4506-9726-f17fad00dcef.png)

1. Message label : Where you'll find the status of the tool. Green is good, yellow has a warning, red means the tool won't work. Error message definition found at the bottom of this page.

### Weld Options

This box contains options for the Welding functionality. If Welding is disabled, your painting will simply move and stitch the parts together without deforming the shape. However, that prevents the creation of, for example, a plane with no unattached edges in the center. To fix this, you can enable weld and paint any edges, forcing them to weld together no matter the deformation. By default, it welds "target to origin", but you can enable "weld average" by clicking the Average button.

![image](https://user-images.githubusercontent.com/7960042/171530981-d8c7c3ff-fb03-4e5c-b6ce-cc7818fb11b4.png)

2. Weld : Enables welding.

3. Average : Enables "weld to average" rather than "target to origin".

4. Weld Threshold : The maximum distance between the welded vertices. Anything above this threshold won't be welded.
Propagate Options

This box contains a variety of data that can be ported over from origin to target while painting.

5. Smoothing Group : Enabling copies the Smoothing Group from origin to target while painting.

6. Material ID : Enabling copies the Material ID from origin to target while painting.

### Object Options

This box contains options related directly to the painting feature. Only one option can be selected between By Poly and By Tri.

7. By Poly : Sets the painting to be done in poly mode. This means that your object will be collapsed into Editable Poly and will draw poly by poly.

8. By Tri : Sets the painting to be done in tri mode. This means that your object will be collapsed into Editable Mesh and will draw tri by tri.

9. Edges Only : While in tri mode, you can toggle the Edges Only option quickly by clicking this button.

10. Selection Limit : If enabled, only paint or fill what has been selected rather than the whole mesh.

### Channels

This option box allows you to specify on which UV channel you want to paint onto.

11. Channel : Specific channel to paint on.

### Fill Options

This box contains options for the Fill Painting function. This function allows you to select a face and spread the painting onto neighboring faces recursively, painting all faces with a connecting angle smaller than the angle limit. Perfect for quickly painting parts of a mesh.

12. Angle Limit : Sets the angle limit that stops the auto-painting based on the comparison type.

13. Limit against Origin : During filling, compare the angle of the new face about to be filled with the initial face that was clicked on to test the Angle Limit. Example, if you attempt to fill a sphere with this mode on at 90deg limit, you'd fill half the sphere.

14. Limit against Neighbor : During filling, compare the angle of the new face about to be filled with the last filled neighboring face to test the Angle Limit. Example, if you attempt to fill the borders of a cylinder with this mode on at the right angle, you'd fill the borders without overflowing to the caps.

### Shortcuts

These buttons are there to help with some operations that needs to be done before or while using the painter.

15. Prepare : For the selected faces, apply a 1:1 planar UVW Map englobing the selection and set it to the right pixel ratio. Note : You should use this option only on a single face at a time to reduce errors.

### Starts

16. Start Painting : If enabled, you can now paint by dragging your mouse across your mesh and left-clicking.

17. Start Filling : If enabled, you can now select a face to start the filling process.

## Error Messages

00 Select mesh
- Please select a mesh from your view.

01 Only one mesh
- Only one mesh can be selected at a time to use the tool.

02 Unwrap needed
- Please add an UnwrapUVW modifier onto your object, either using the modifier panel or the handy button on the tool.

03 Unwrap unselected
- To use the tool, UnwrapUVW must be selected in your modifier panel.

04 Channel missing
- Your selected mesh doesn't have the selected UV Channel. You will have to create it first.

05 Unsupported type
- Your selected mesh has a base type that isn't supported. The two supported base types are Editable Mesh (in tri mode) and Editable Poly (in poly mode). To have either type, collapse your model to one or the other.

06 Tool ready, long fill, see docu
- You can use painting and filling as normal. However, filling will take a long time to finish due to the sheer amount of faces to go through here is a quick list of average times it should take. 3DS Max will freeze during that wait, so don't be afraid and be patient.

![image](https://user-images.githubusercontent.com/7960042/171531342-4fc12712-4142-4378-8ded-90218c949405.png)

07 Tool ready, cannot fill
- You can use painting as normal. However, filling is disabled due to the operation taking too long to do, creating a chance for 3DS Max to crash. This warning is caused by having a selected object with over 7350 faces (35x35x35 cube). You can define a filling area using the Selection option, but you'll be faced with the same face count limit.

09 Issues during resize
- Three possibilities. **1**, you're not in polygon selection mode in your Unwrap_UVW. **2**, you've selected an ngon as a resize target. **3**, the safeguards to prevent misuse somehow got bypassed. If it's the latter, please declare it as a bug.

# Checker Texture

![image](https://user-images.githubusercontent.com/7960042/171532888-038c35cf-728a-47f3-bbb4-8f9a9bd87949.png)

Select your mesh and click "Apply Checker". Doing so will apply a temporary material that can be removed by unselecting the option. While the tool is designed to remember your material, please make sure to always backup your original material to prevent unforeseen deletion.

_Note : This only works on an Editable Poly object. You have to convert to one before using this tool._

# Pixel Ratio

While in UV edition mode (with the UV window open), select a cluster of uv polys, then click Resize. This will resize the cluster based on the object's actual physical size in meters, based on the given parameters.

_Note : This only works on an Editable Poly object. You have to convert to one before using this tool._

# Strip Flattener

While in UV edition mode (with the UV window open), select a strip of polys using all of their inner edges. Then, by selecting your Angle type and clicking flatten, it'll flatten out the strip into one long line.