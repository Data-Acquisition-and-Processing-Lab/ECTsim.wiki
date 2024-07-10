# addElement

addElement adds an element of given name to a numerical model ('Sensor' cell array). The element must exist in the 'Elements' cell array. This means it will be included in the final model and simulation. It prevents from adding element that shares grid points with any other element in the numerical model.

**usage:** [model] = addElement(model,'el_name',permittivity,varargin);

* _model_ - structure with a numerical model description
* _elname_ - a name of the element
* _permittivity_ - relative permittivity value (>=1)
* _conductivity_ - conductivity value
* _varargin_ - potential value applied if boundary conditions are set on this element; excitation potential if the potential is switched on the electrode

# addNoise

Adds noise to measurements.

**usage:** [model] = addNoise(model, SNRdb);
 
* _model_ - structure with a numerical model description
* _SNRdb_ - signal to noise ratio of measurement

# boundaryVoltageVector

* finds points with boundary conditions;
* finds points with unknown potential;
* sets the voltage on electrodes and screen (Dirichlet); generates a linear vector (1D) 
  of voltage distribution for given electrode number;
  the matrix B is built using the collumn vectors of boundary voltage;
  IMPORTANT: the voltage can be reduced slowly at the tips of the electrodes
  to avoid singular points on the sharp edges using the smotting
  coefficient;
* write result to the model struct

*usage:* [model] = boundaryVoltageVector(model, varargin);

* _model_ - structure with a numerical model description

If _varargin_: 

* _scoeff_ - optional value in the range (0; 0.5> which controls the smoothness

# combineElements

Function performs an operation (addition, or, substraction ) of two region

**usage:** [Index]=combineElements(Index, Index2, operations);

* _Index_ - first region indices
* _Index2_ - second region indices
* _operations_ - define as sum, difference or product of two regions
* _returns_: vector of indices operation on 2 region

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

# electrodePairs

calculates two indices of electrode numbers for electrode pairs; (application electrode, sensing electrode)
position in the vectors coresponds to the order of measurement of mutual capacitance of electrodes.

**usage:** [application, receiving] = electrodePairs(elecNum, all);

_elecNum_     - number of electrodes in the sensor
_all_         - 0 - without, 1 with repeting measurements (1-2 and 2-1)
 
_application_    - vector with application electrode numbers
_receiving_      - vector with sensing electrode numbers

# findBoundaryCondInd

Finds mesh points where: 
* boundary conditions are set (every point in the model that has a known value of electric potential);
* potential is switched (e.g. excitation electrodes)
* potential is unknown and should be calculated
 
**usage:** [bcInd, elInd, calcInd] = findBoundaryCondInd(model);

* _model_     - structure with a numerical model description
* _returnes_ - three set of point indices

# findElement

Finds an element of the given name in the cell array and returns its index.  
If no element of that name exists the function returns 0.

**usage:** [n] = findElement(name,cellArray);
 
* _name_       - a name of the element 
* _cellArray_  - model.elements or model.Sensor
* _n_          - an elements index

# findIndex

FindIndex finds indices in a coarse mesh.

**usage:** Index = findIndexInvp(model, element_name);

* _model_ - structure with a numerical model description 
* _element_name_  - a name of the element 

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

# getConductivityMap

Create vector of conductivity of the elements in the workspace.

**usage:** [sigmaMap] = getConductivityMap(model);

* _model_  - structure with a numerical model description
* _sigmaMap_ - map of sigma/(2*pi*f*eps0)

# getElementMap

getElementMap generates a pixel map of elements in the model. Pixel values is equal to the unique number of the element.

**usage:** [epsilon_map, sigma_map] = getElementMap(model);

* _model_ - structure with a numerical model description
* _epsilon_map_ - 2D matrix with epsilon values in the described model
* _sigma_map_ - 2D matrix with sigma values in the described model

# getPermittivityMap

Create vector of permittivity of the elements in the workspace 

**usage:** [epsMap] = getPermittivityMap(model);
 
* _model_  - structure with a numerical model description
* _epsMap_ - relative epsilon(permittivity) map

# meshing

Function meshing creates and manages quadtree of image

**usage:** [model] = meshing(model, pixMin, pixMax);

* _model_ - structure with a numerical model description
* _pixMin_ - min pixel size in a mesh
* _pixMax_ - max pixel size in a mesh

# newComplexElement 
 
Creates a new complex element by combining already existing elements. The element is added to the 'Elements' cell array in the numerical model.

**usage:** [model] = newComplexElement(model, name, formula);

* _model_     - structure with model description
* _name_    - a name of an element to be created
* _formula_ - sum, difference or product of two regions - 'el1+el2', 'el1-el2' or 'el1&el2'

# newSimpleElement

Function newSimpleElement creates a new solid geometry element. The element is added to the 'Elements' cell array in the Numerical model. Checks whether the name has been used before and chooses the approperiate function for calculating the geometry.

**usage:**  [model] = newSimpleElement(model, shape, name, coord, angle, dimensions, (bounding_angle1, bounding_angle2, ring_width));

**example:** [model] = newSimpleElement(model, 'cylinder', 'test_element1', [0, 0, 0], [0, 45, 15], [50, 50, 50], 0, 270, 25);

* _model_ - structure with a numerical model description
* _shape_ - shape string, choice of: 'ellipse', 'rectangle', 'ellipsoid', 'cuboid' and 'cylinder'
* _name_  - a name of an element to be created
* _coord_ - coordinates of the centre of the shape. Dimension has to be equal to the dimension of the model
* _angle_ - rotation of the created element
* _dimensions_ - dimentions of the object in x, y and for 3d objects z axis

If varargin:
* _bounding_angle1_   - if ellipse segment, start angle; default 0
* _bounding_angle2_   - if ellipse segment, end angle; default 360
* _ring_width_        - if ring, width of the created ring. Default is 0 and creates a solid interior

# qtComp

qtComp function recreates full mat from quadtree sparse with new chosen values.

**usage:** [fullMat] = qtComp(model,varargin);

_fullMat_ - full matrix (uniform) with values
_QT_ - structure with a numerical model description necessary to create a quadtree
_varargin_ - nonuniform mesh to be presented in uniform mesh

# qtDecom

Function to create quadtree structure

**usage:** qt = qtDecom(QT, A, param, pixMin, pixMax);

* _QT_ - structure with a numerical model description necessary to create a quadtree
* _A_ - a map used for formation a uniform mesh
* _param_ - measure of non-uniformity, unused now
* _pixMin_ - min pixel size in a mesh
* _pixMax_ - max pixel size in a mesh
* _qt_ - quadtree structure with a numerical model description

# readFormula

Function extracts names of elements and symbols of operations out of a formula at the input

**usage:** [components,operations] = readFormula(formula);

* _formula_ - algebraic expression e.g. from newComplexElement
* _components_ - components in formula name
* _operations_ - operation in formula character

# sensorElectrodePairs 

sets number of electrode numbers in the electrode pairs
sets vector of excitation voltages on excitation and receiving electrodes

**usage:** [model] = sensorElectrodePairs(model);

_model_    - structure with model description (function requires some sensor field to be set befor running: sensor.measurements_all)

# setElectrodes

finds elements with the excitation potential and enumerates electrodes;

**usage:** [model] = setElectrodes(model);

* _model_ - structure with a numerical model description

# upscaleModel

upscaleModel interpolates permittivity map to finer qt mesh; This function requires expanding of FOV data (extrapolating at FOV's edges). 

**usage:** [model] = upscaleModel(eps_map, model);

* _eps_map_ - inverse problem mesh
* _model_ - structure with a numerical model description