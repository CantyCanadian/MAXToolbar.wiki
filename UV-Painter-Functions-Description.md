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