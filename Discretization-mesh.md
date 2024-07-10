
# defineMesh 

Distributes points (pixels) over the workspace. It creates two variables - matrices X and Y storing respectively x and y co-ordinates that represent the grid. Values at the input are numbers of points spread along the width and height of the workspace.

* nargin = 3 ->2D
* nargin = 4 ->3D

**usage:** [model] = defineMesh(model,varargin);

varargin -> widthPoints,heightPoints,depthPoints

* _model_ - structure with a numerical model description
* _widthPoints_ -  mesh width
* _heightPoints_ -  mesh height
* _depthPoints_ -  mesh depth

# findIndexFwdp

Finds indices in a quadtree mesh.

**usage:** [index] = findIndexFwdp(model, element_name);

* _model_  - structure with a numerical model description 
* _element_name_  - a name of the element 

# findNeighbors

Finds pixels (4 neighbors in 2D and 6 in 3D) near a pixel with a given index

**usage:** [QT] = findNeighbors(QT,index);

* _QT_ - quadtree structure with a numerical model description
* _index_ - a pixel's index for which the neighbors are searched

# fineMesh

Modifies a pattern image used by the meshing algorithm. Generation of a pattern in a given geometrical element makes a finer mesh in this area. A chessboard pattern is genereted in the selected element of the space.

**usage:** model = fineMesh(model,element,elementSize,draw);

* _model_ - structure with a numerical model description
* _element_ - a name of the element
* _elementSize_ - determines the mesh size

# meshing

Function meshing creates and manages quadtree of image

**usage:** [model] = meshing(model, pixMin, pixMax);

* _model_ - structure with a numerical model description
* _pixMin_ - min pixel size in a mesh
* _pixMax_ - max pixel size in a mesh

# qtComp

qtComp function recreates full mat from quadtree sparse with new chosen values.

**usage:** [fullMat] = qtComp(model,varargin);

_fullMat_ - full matrix (uniform) with values
_QT_ - structure with a numerical model description necessary to create a quadtree
_varargin_ - nonuniform mesh to be presented in uniform mesh

# qtCut 

Function for single cut in quadtree structure. Used as recurency function by _qtDecom_.

**usage:** [qt] = qtCut(QT, A, S, param, pixMin, pixMax);

* _qt_ - quadtree mesh structure
* _A_ - full matrix to cut
* _S_ - temporary matrix that is part of A
* _param_ - measure of non-uniformity
* _pixMin_ - min pixel size in a mesh
* _pixMax_ - max pixel size in a mesh

# qtDecom

Function to create quadtree structure. Used in _meshing_.

**usage:** qt = qtDecom(QT, A, param, pixMin, pixMax);

* _QT_ - structure with a numerical model description necessary to create a quadtree
* _A_ - a map used for formation a uniform mesh
* _param_ - measure of non-uniformity
* _pixMin_ - min pixel size in a mesh
* _pixMax_ - max pixel size in a mesh
* _qt_ - quadtree structure with a numerical model description

# recNeighSearch

**usage:** [nList] = recNeighSearch(QT, index, pixSize, nList, plane)

Recurrent neighbors searching. Used by _findNeighbors_.

* _QT_ - quadtree structure with a numerical model description
* _index_ - a pixel's index for which the neighbors are searched
* _pixSize_ - size of a element
* _nList_ - structure with latest list of neigbours in plane
* _plane_ - name of a plane to search 1 - k, 2 - j, 3 - i
