Modifies a pattern image used by the meshing algorithm. Generation of a pattern in a given geometrical element makes a finer mesh in this area. A chessboard pattern is genereted in the selected element of the space.

**usage:** model = fineMesh(model,element,elementSize,draw)

* _model_ - structure with a numerical model description
* _element_ - a name of the element
* _elementSize_ - determines the mesh size