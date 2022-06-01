# struct UVPainter_Main - private

`private fn _VectorToArray vect`

Transforms a point3 vector into an array.

Note : Only needed in the tri pipeline since polyop already uses arrays rather than vectors.

* Argument
  * <point3> vect : A vector.
* Return
  * <Array> Array containing point 3 components. Will always be size 3.

***

`private fn _GetNearbyTVert vert obj currentChannel`

Get all nearby texture vertices. Since one regular vertex doesn't always equal one map vertex, the array will contain every possible related vertices, which can include unwanted vertices. Use the data at your own risk.

* Arguments
  * <int> vert : Target world-space vertex.
  * <Node> obj : Object that contains the vertex (either Editable Mesh or Editable Poly).
  * <int> currentChannel : The map channel where data is queried from.
* Return
  * <Array> Array containing all related map vertices. Quantity is not certain.

***

`private fn _WeldTVerts tv1 tv2 currentChannel`

Weld two vertices together without moving the attached face. Can cause deformations.

* Arguments
  * <int> tv1 : Map vertex 1.
  * <int> tv2 : Map vertex 2.
  * <int> currentChannel : The map channel where data is written to.

***

`private fn _ComputePointUsingBarycentricCoord A B C u v`

Opposite of _ComputeBarycentricCoordUsingPoint. Computes a point using barycentric coordinates.

* Arguments
  * <Point3> A B C : Triangle points.
  * <Point3> u v : Weights to determine point.
* Return
  * <Point3> Return point with barycentric coordinates.

***

`private fn _ComputeBarycentricCoordUsingPoint A B C P`

Opposite of _ComputePointUsingBarycentricCoord. Uses a point to find the barycentric coordinates.

* Arguments
  * <point3> A B C : Triangle points.
  * <point3> P : Point used to find coords.
* Return
  * <Point3> Barycentric coordinates in format [u, v, 0].

***

`private fn _GetCommonVertices f1 f2`

Get the vertices shared between the two given world-space faces.

* Arguments
  * <int> f1 : Face index 1.
  * <int> f2 : Face index 2.
* Return
  * <Array> Returns undefined if more or less than 2 values are found. Returns an array containing the vertex indices of both faces, ordered in a way where the shared indices are at the front. Example, return value could be #(#(2, 3, 1, 4),#(4, 3, 1, 2)). This means that, if you get the vertices of the faces from meshop / polyop, f1's 2nd and 3rd vertex in the list are equal to f2's 4th and 3rd value.

***

`private fn _ComputeNewUVsPoly faceNum currentChannel`

Computes the position of 2 new map vertices using barycentric coordinates. Called when painting in poly mode.

* Arguments
  * <int> faceNum : The painted-on face index.
  * <int> currentChannel : The UV channel where data is queried and written to.
* Return
  * <bool> If the process was done successfully.

***

`private fn _ComputeNewUVsMesh faceNum currentChannel`

Computes the position of 2 new map vertices using barycentric coordinates. Called when painting in tri mode.

* Arguments
  * <int> faceNum : The painted-on face index.
  * <int> currentChannel : The UV channel where data is queried and written to.
* Return
  * <bool> If the process was done successfully.


# struct UVPainter_Main - public

`private fn WeldPaint faceNum currentChannel`

Weld the painted vertices directly without moving them. Called when painting while control is pressed.

* Arguments
  * <int> faceNum : The painted-on face index.
  * <int> currentChannel : The UV channel where data is queried and written to.
* Return
  * <bool> If the process was done successfully.

***

`public fn ComputeNewUVs faceNum currentChannel`

Computes the position of 2 new map vertices using barycentric coordinates. Will call _ComputeNewUVsMesh or _ComputeNewUVsPoly depending on the selected mode.

* Arguments
  * <int> faceNum : The painted-on face index.
  * <int> currentChannel : The UV channel where data is queried and written to.
* Return
  * <bool> If the process was done successfully.

***

`public fn GetMapChannel obj`

Get the UV channel requested by the artist to draw on.

* Arguments
  * <Node> obj: The obj containing the channels.
* Return
  * <Array> The array containing all the channel index the artist can draw on.

***

`public fn UpdateViewport`

Updates every variable related to viewport rendering, forcing a refresh by next frame.

***

`public fn UpdateViewportRendering`

Called via a registered callback when the views are redrawn. If UpdateViewport was called, it will display the markers shown during the painting process.


# rollout UVPainter_Main
_(Rollout functions cannot be given an access modifier, defaults to private.)_

`fn GetObjUnderCursor`

Gets the face found under the mouse from an Editable Poly object.

* Return
  * <int> Returns -1 if no face was found. Returns a face index if one was found.

***

`fn ResetModifierState`

Resets the selected object to a state where you can use the tool on it (collapsed + UnwrapUVW).

***

`fn SetModifierState`

Sets the tool and the selected object to the state needed by the tool.

* Arguments
  * <bool> flag : If true, the object will be collapsed to be painted upon and painting will start. If false, an UnwrapUVW will be added and options unavailable during painting will re-enable.

***

`fn MeshFaceToPolyFace obj meshID`

Converts the mesh face id to poly face id.

* Arguments
  * <Node> obj : Object that was used to get the meshID.
  * <int> meshID : MeshID that needs to be converted.
* Return
  * <int> The resulting poly face ID.

***

`fn UVPaint msg ir obj faceNum shift ctrl alt forceObj:false`

Main tool loop, called whenever the mousetrack event sends a message. Handles input while painting.

* Arguments
  * <string> msg : The message name sent by the mousetrack event.
  * <ray> ir : Unused, but needed as argument. The grid or surface intersection normal Ray at the current mouse position.
  * <Node> obj : Unused, but needed as argument. The obj currently under the mouse.
  * <int> faceNum : Only used in tri mode and fill painting. The index of the face under the mouse.
  * <bool> shift : Unused, but needed as argument. If the shift key is down.
  * <bool> ctrl : If the control key is down.
  * <bool> alt : Unused, but needed as argument. If the alt key is down.
  * <bool> forceObj : If called via fill painting in poly mode, prevents getting the face under the mouse multiple times by using the passed-in value.
* Messages
  * #freeMove - Mouse was moved while left click is up.
  * #mouseMove - Mouse was moved while left click is down.
  * #mouseAbort - Right click is down.

***

`fn GW_DisplayViewportHelpers`

Acts as a liaison function between the rollout start function (which registers this callback) and UpdateViewportRendering in the data struct.

***

`fn GetClampedDot v1 v2`

Returns the result of a dot operation, clamped between -1 and 1.

* Arguments
  * <point3> v1 : First vector in dot equation.
  * <point3> v2 : Second vector in dot equation.
* Return
  * <float> Result of the dot equation, clamped.

***

`fn CompareFnFaceNormals face1 face2 obj referenceNormal`

Comparison function for sorting a face array by dot result.

* Arguments
  * <int> face1 : First face to compare.
  * <int> face2 : Second face to compare.
  * <Node> obj : Object data is queried from.
  * <point3> referenceNormal : Reference normal for the dot function.
* Return
  * <int> -1 if face1 has a smaller dot result than face2. 1 if face2 is smaller or equal than face1.

***

`fn DoAutoPropagateMesh faceNum obj`

Mesh version of the fill painting code. Gets all the faces connected to the selected face (under restriction) and paints them together.

* Arguments
  * <int> faceNum : Selected face to start the chain from.
  * <Node> obj : Object data is queried from.

***

`fn DoAutoPropagatePoly faceNum obj`

Poly version of the fill painting code. Gets all the faces connected to the selected face (under restriction) and paints them together.

* Arguments
  * <int> faceNum : Selected face to start the chain from.
  * <Node> obj : Object data is queried from.

***

`fn DoAutoPropagate faceNum obj`

Handles the paint propagation when enabling the Fill Paint functionality. Selects DoAutoPropagateMesh or DoAutoPropagatePoly depending on the selected mode.

* Arguments
  * <int> faceNum : Face being painted-on.
  * <Node> obj : Object data is queried from.

***

`fn AutoPropagate msg ir obj faceNum shift ctrl alt`

Main tool loop when Auto-Paint is enabled, called whenever the mousetrack event sends a message. Handles input while auto-painting.

* Arguments
  * <string> msg : The message name sent by the mousetrack event.
  * <ray> ir : Unused, but needed as argument. The grid or surface intersection normal Ray at the current mouse position.
  * <Node> obj : Unused, but needed as argument. The obj currently under the mouse.
  * <int> faceNum : Only used in tri mode. The index of the face under the mouse.
  * <bool> shift : Unused, but needed as argument. If the shift key is down.
  * <bool> ctrl : If the control key is down.
  * <bool> alt : Unused, but needed as argument. If the alt key is down.
* Messages
  * #freeMove - Mouse was moved while left click is up.
  * #mouseMove - Mouse was moved while left click is down.
  * #mouseAbort - Right click is down.

***

`fn SetPolyTriState isPoly button:false`

Sets if the tool is working in poly or tri mode, changing the selected accordingly if possible.

* Arguments
  * <bool> isPoly : If the new mode is poly mode. False if new mode is tri mode.
  * <bool> button : If this function is currently called from the UI button, to prevent recursion. Default value set to false.

***

`fn SetOriginNeighborState isOrigin`

Sets if the limit while fill painting uses the origin face as its limit calculation reference point or the last neighboring face.

* Arguments
  * <bool> isOrigin : If the tool uses the origin face or not.

***

`fn OnEnabledFlagChanged flag check:true`

Sets if the tool is ready to be used.

* Arguments
  * <bool> flag : If the tool is ready.
  * <bool> check : If false, the tool will bypass checks to set the new value. Default value set to true.

***

`fn OnSelectedFlagChanged flag check:true`

Sets if an object is selected in the world.

* Arguments
  * <bool> flag : If the an object is selected.
  * <bool> check : If false, the tool will bypass checks to set the new value. Default value set to true.

***

`fn OnModPanelSelChanged initial`

Callback function, called whenever the modifier panel updates. Handles recording the state of the world to update the tool accordingly.

* Arguments
  * <bool> initial : If this call is done manually in the start method.

# rollout UVPainter_Main Events

![image](https://user-images.githubusercontent.com/7960042/171484245-3f015260-0ffb-4e1c-b2c0-d05614610763.png)

--. on rlt_UVPainter_Main open : Start function of the tool. Initializes variables and callbacks.

1. lbl_Messages shows the state of the tool.

2. on bt_Confluence pressed : Opens Confluence.

3. on bt_Flare pressed : Opens Flare.

4. on ck_AutoWeld pressed : Enables Auto-Weld and unlocks the Average button and Threshold spinner.

5. on ck_AverageWeld changed : Enables Average Auto-Weld.

6. on sp_WeldThreshold changed : Sets the Weld Threshold.

7. on ck_PropagSmoothGroup changed : While painting, makes it so Smoothing Groups are painted as well.

8. on ck_PropagMaterial changed : While painting, makes it so Material IDs are painted as well.

9. on sp_CurrentMapChannel changed : Sets one channel for painting.

10. on ck_PaintByPoly changed : Sets the painting mode to poly, collapsing the selected object to Editable_Poly and adding an Unwrap UVW modifier on it. Is toggled off if Paint by Tri is enabled.

11. on ck_PaintByTri changed : Sets the painting mode to tri, collapsing the selected object to Editable_Mesh and adding an Unwrap UVW modifier on it. Is toggled off if Paint by Poly is enabled.

12. on ck_DisplayTri changed : Only enabled when Paint by Tri is enabled. Toggles the Edges Only visual option.

13. on sp_FillPaintThreshold changed : Sets the auto-paint threshold value.

14. on ck_FillVSOrigin changed : Sets the value that the fill painting uses as a way to check the fill limit to the origin face. Is toggled off if FillVSNeighbor is enabled.

15. on ck_FillVSNeighbor changed : Sets the value that the fill painting uses as a way to check the fill limit to the last neighboring face. Is toggled off if FillVSOrigin is enabled.

16. on ck_FillSelection changed : Sets if fill painting only cares about selection or it cares about the whole mesh.

17. on bt_AddUnwrap pressed : Adds an Unwrap UVW modifier to the selected object.

18. on ck_StartPaintUV changed : Enables the tool to start painting. Is disabled if the required conditions aren't reached.

19. on bt_FillPaint pressed : Enables fill painting.

--. on rlt_UVPainter_Main close : Restore the original state of the Edges Only option and remove all callbacks, making sure the tool cannot be called when closed.