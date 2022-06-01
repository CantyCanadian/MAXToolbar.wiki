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

* Argument
  * <int> vert : Target world-space vertex.
  * <Node> obj : Object that contains the vertex (either Editable Mesh or Editable Poly).
  * <int> currentChannel : The map channel where data is queried from.
* Return
  * <Array> Array containing all related map vertices. Quantity is not certain.

***

`private fn _WeldTVerts tv1 tv2 currentChannel`

Weld two vertices together without moving the attached face. Can cause deformations.

* Argument
  * <int> tv1 : Map vertex 1.
  * <int> tv2 : Map vertex 2.
  * <int> currentChannel : The map channel where data is written to.