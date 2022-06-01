# General Utility

`public fn VectorToArray vect`

Transforms a point3 vector into an array. 

Note : Only needed in the tri pipeline since polyop already uses arrays rather than vectors.

* Argument
  * <Point3> vect: A vector.
* Return
  * <Array> Array containing point 3 components. Will always be size 3.

***

`public fn GetFaceUnderCursor obj`

Gets the tri found under the mouse.

* Arguments
  * <Node> obj : Object where the tri should be located on.
* Return
  * <Int> Returns a face index if one was found. Returns -1 if no face was found.

***

`public fn MeshFaceToPolyFace obj meshID`

Converts the mesh face id to poly face id. Object needs to be an Editable_Poly since function is useless for an Editable_Mesh.

* Arguments
  * <Node> obj : Object that was used to get the meshID.
  * <Int> meshID : MeshID that needs to be converted.
* Return
  * <Int> The resulting poly face ID.

***

`public fn CompareFaceNormals face1 face2 obj: referenceNormal: type:`

Comparison function for sorting a face array by dot result. Formatted to be used with the qsort function.

* Arguments
  * <Int> face1 : First face to compare.
  * <Int> face2 : Second face to compare.
  * <Node> obj : Object data is queried from. Is given via qsort declaration.
  * <Point3> referenceNormal : Reference normal for the dot function. Is given via qsort declaration.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly). Is given via qsort declaration.
* Return
  * <Int> -1 if face1 has a smaller dot result than face2. 1 if face2 is smaller or equal than face1.

# Math Utility

`public fn CloseTo f1 f2 eps:0.001`

Compares two float value to see if they're equal, taking into account an epsilon value for inacuracies.

* Arguments
  * <Float> f1 : First value to compare.
  * <Float> f2 : Second value to compare.
  * <Float> eps : Defaulted to 0.001f. Margin of error for comparison.
* Return
  * <Bool> If the difference between the two values is under the epsilon.

***

`public fn UnitToMeter unitVal`

Converts 3DS Max's own measurement unit to meters. Function works with multiple variable types.

* Arguments
  * <Float || Point3> unitVal : Value to convert to meters.
* Return
  * <Float || Point3> Value in meters.

***

`public fn TriangleSidesToArea side1 side2 side3`

Finds a triangle's area using Heron's Formula and the length of all three sides.

* Arguments
  * <Float> side1 : The length of side 1.
  * <Float> side2 : The length of side 2.
  * <Float> side3 : The length of side 3.
* Return
  * <Float> Area of the triangle.

***

`public fn RotateAroundCenter pt center rot`

Rotates a 3D value around a central point by a degree value.

* Arguments
  * <Point3> pt : Point to rotate.
  * <Point3> center : Central point pt will be rotated around.
  * <Float> rot : Value in degree to rotate by.
* Return
  * <Point3> pt after being rotated.

***

`public fn ComputePointUsingBarycentricCoord A B C u v`

Opposite of ComputeBarycentricCoordUsingPoint. Computes a point using barycentric coordinates.

* Arguments
  * <Point3> A B C : Triangle points.
  * <Point3> u v : Weights to determine point.
* Return
  * <Point3> Return point with barycentric coordinates.

***

`public fn ComputeBarycentricCoordUsingPoint A B C P`

Opposite of ComputePointUsingBarycentricCoord. Uses a point to find the barycentric coordinates.

* Arguments
  * <Point3> A B C : Triangle points.
  * <Point3> P : Point used to find coords.
* Return
  * <Point3> Barycentric coordinates in format [u, v, 0].

***

`public fn GetClampedDot v1 v2`

Returns the dot result between v1 and v2, clamped between -1 and 1.

* Arguments
  * <Point3> v1 : First vector in dot equation.
  * <Point3> v2 : Second vector in dot equation.
* Return
  * <Float> Result of the dot equation, clamped.

# Geometry Utility

`public fn GetCommonGeometryVertices obj f1 f2 type`

Get the vertices shared between the two given world-space faces.

* Arguments
  * <Node> obj : Object the vertices are on.
  * <Int> f1 : Face index 1.
  * <Int> f2 : Face index 2.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly).
* Return
  * <Array> Returns undefined if more or less than 2 values are found. Returns an array containing the vertex indices of both faces, ordered in a way where the shared indices are at the front. Example, return value could be #(#(2, 3, 1, 4),#(4, 3, 1, 2)). This means that, if you get the vertices of the faces from meshop / polyop, f1's 2nd and 3rd vertex in the list are equal to f2's 4th and 3rd value.

# Mapping Utility

`public fn GetNearbyTVert vert obj currentChannel type`

Get all nearby texture vertices. Since one regular vertex doesn't always equal one map vertex, the array will contain every possible related vertices, which can include unwanted vertices. Use the data only if you have ways to check and verify.

* Arguments
  * <Int> vert: Target world-space vertex.
  * <Node> obj: Object that contains the vertex (either Editable Mesh or Editable Poly).
  * <Int> currentChannel : The map channel where data is queried from.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly).
* Return
  * <Array> Array containing all related map vertices. Quantity is not certain.

***

`public fn WeldTVerts obj tv1 tv2 currentChannel type`

Weld two vertices together without moving the attached face. Can cause deformations.

* Arguments
  * <Node> obj : The object the vertices are onto.
  * <Int> tv1 : Map vertex 1.
  * <Int> tv2 : Map vertex 2.
  * <Int> currentChannel : The map channel where data is written to.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly).
* Return
  * <Void>

***

`public fn AddMapAndResize len width height type obj type`

Adds a map onto the object, places the gizmo's position matrix in the center and resizes it based on gives arguments.

* Arguments
  * <Float len : Length of the new UVW map.
  * <Float> width : Width of the new UVW map.
  * <Float> height : Height of the new UVW map.
  * <Int> type : Type of UVW map to add to the object.
  * <Node> obj : Selected object to add a map onto.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly).
* Return
  * <Void>

***

`public fn ResizeToRatio uvWidth uvHeight obj unwrap type moveToCenter`

Resize the selection to fit the given pixel ratio.

* Arguments
  * <Float> uvWidth : How big the UV's width should be for 1 meter.
  * <Float> uvHeight : How big the UV's height should be for 1 meter.
  * <Node> obj : Object containing the face to resize.
  * <Modifier> unwrap : Unwrap UVW modifier used for resizing.
  * <Type> type : The type of the object being worked on (usually Editable_Mesh and Editable_Poly).
  * <Bool> moveToCenter : If the resized face cluster should be moved at the center of the UV map.
* Return
  * <Void>