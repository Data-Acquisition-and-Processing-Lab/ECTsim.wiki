# defineMesh

Distributes points (pixels) across the workspace. It creates two variables—matrices X and Y—that store x and y coordinates, representing the grid. The inputs are numbers of points spread along the width and height of the workspace.

* `nargin = 3` -> 2D
* `nargin = 4` -> 3D

**Usage:** `[model] = defineMesh(model, varargin);`

`varargin` -> widthPoints, heightPoints, depthPoints

* _model_ - structure with a numerical model description
* _widthPoints_ - mesh width
* _heightPoints_ - mesh height
* _depthPoints_ - mesh depth

# findIndexFwdp

Finds indices in a quadtree mesh.

**Usage:** `[index] = findIndexFwdp(model, element_name);`

* _model_ - structure with a numerical model description
* _element_name_ - the name of the element

# findNeighbors

Finds pixels (four neighbors in 2D and six in 3D) near a pixel with a given index.

**Usage:** `[QT] = findNeighbors(QT, index);`

* _QT_ - quadtree structure with a numerical model description
* _index_ - the index of the pixel for which neighbors are searched

# fineMesh

Modifies a pattern image used by the meshing algorithm. Generating a pattern in a specific geometrical element creates a finer mesh in that area. A chessboard pattern is generated in the selected element of the space.

**Usage:** `model = fineMesh(model, element, elementSize, draw);`

* _model_ - structure with a numerical model description
* _element_ - the name of the element
* _elementSize_ - determines the mesh size

# meshing

The meshing function creates and manages a quadtree of an image.

**Usage:** `[model] = meshing(model, pixMin, pixMax);`

* _model_ - structure with a numerical model description
* _pixMin_ - minimum pixel size in a mesh
* _pixMax_ - maximum pixel size in a mesh

# qtComp

The qtComp function recreates a full matrix from a quadtree sparse with new chosen values.

**Usage:** `[fullMat] = qtComp(model, varargin);`

* _fullMat_ - full matrix (uniform) with values
* _QT_ - structure with a numerical model description necessary to create a quadtree
* _varargin_ - nonuniform mesh to be represented in a uniform mesh

# qtCut

Function for a single cut in a quadtree structure. Used as a recursive function by _qtDecom_.

**Usage:** `[qt] = qtCut(QT, A, S, param, pixMin, pixMax);`

* _qt_ - quadtree mesh structure
* _A_ - full matrix to cut
* _S_ - temporary matrix that is part of A
* _param_ - measure of non-uniformity
* _pixMin_ - minimum pixel size in a mesh
* _pixMax_ - maximum pixel size in a mesh

# qtDecom

Function to create a quadtree structure. Used in _meshing_.

**Usage:** `qt = qtDecom(QT, A, param, pixMin, pixMax);`

* _QT_ - structure with a numerical model description necessary to create a quadtree
* _A_ - a map used for forming a uniform mesh
* _param_ - measure of non-uniformity
* _pixMin_ - minimum pixel size in a mesh
* _pixMax_ - maximum pixel size in a mesh
* _qt_ - quadtree structure with a numerical model description

# recNeighSearch

Recurrent neighbor searching. Used by _findNeighbors_.

**Usage:** `[nList] = recNeighSearch(QT, index, pixSize, nList, plane);`

* _QT_ - quadtree structure with a numerical model description
* _index_ - the index of the pixel for which the neighbors are searched
* _pixSize_ - size of an element
* _nList_ - structure with the latest list of neighbors in plane
* _plane_ - name of the plane to search: 1 - k, 2 - j, 3 - i
