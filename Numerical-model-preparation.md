# addElement

addElement adds an element of given name to a numerical model ('Sensor' cell array). The element must exist in the 'Elements' cell array. This means it will be included in the final model and simulation. It prevents from adding element that shares grid points with any other element in the numerical model.

**usage:** [model] = addElement(model,'el_name',permittivity,varargin);

* _model_ - structure with a numerical model description
* _elname_ - a name of the element
* _permittivity_ - relative permittivity value (>=1)
* _conductivity_ - conductivity value
* _varargin_ - potential value applied if boundary conditions are set on this element; excitation potential if the potential is switched on the electrode

# combineElements

Function performs an operation (addition, or, substraction ) of two region

**usage:** [Index]=combineElements(Index, Index2, operations);

* _Index_ - first region indices
* _Index2_ - second region indices
* _operations_ - define as sum, difference or product of two regions
* _returns_: vector of indices operation on 2 region

# defineWorkspace

Function initiate the work on a model. The imput arguments are used to describe the size of the area which the model will be constructed in. Values of width and height should be in mm. Function creates global variables: 
* cell array _Elements_ that stores all created simple and complex elements; 
* cell array _Sensor_ that stores elements that make up the final model of the sensor.
* nargin =2 ->2D
* nargin =3 ->3D

**usage:** [model] = defineWorkspace(width, height, (depth));

* _model_ - structure with a numerical model description
* _width_ -  workspace width
* _height_ -  workspace height
* _depth_ -  workspace depth

# makeTomograph

Is a optional function that prepares whole tomograph body (cylindrical sensor) in a fast way.

**usage:** [model] = makeTomograph(model, radius, height, wallWidth, insulationWidth, numElectrodes, ringPositions, ringRadius, electrodeHeight, electrodeWidthDeg, electrodeThickness, const);

* _model_ - structure with numerical model definition (after _defineWorkspace_ and _defineMesh_)
* _radius_ - inner radius of cylindrical sensor
* _height_ - height of the cylindrical sensor
* _wallWidth_ - thickness of cylinder wall
* _insulationWidth_ - thickness of inner insulation
* _numElectrodes_ - number of electrodes
* _ringPositions_ - Z position of the center of electrodes ring
* _ringRadius_ - radius of electrodes ring
* _electrodeHeight_ - height of the electodes
* _electrodeWidthDeg_ - angular width of a single electrode
* _electrodeThickness_ - thickness of electrodes
* _const_ - a structure containing a list of electrical permittivities and conductivities of the materials from which the sensor is made
 const.metal_eps, const.metal_sigma, const.pvc_eps, const.pvc_sigma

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

# prepareMaps

Prepare three maps essential to prepare discretization mesh  

**usage:** [model] = preapreMaps(model);

* _model_  - structure with a numerical model description

List of prepared maps:
* _model.eps_map_ - relative epsilon(permittivity) map
* _model.sigma_map_ - sigma(conductivity) map
* _model.patternImage_ - map of elements in the model

# readFormula

Function extracts names of elements and symbols of operations out of a formula at the input. This function is used by newComplexElement. 

**usage:** [components,operations] = readFormula(formula);

* _formula_ - algebraic expression e.g. from newComplexElement
* _components_ - components in formula name
* _operations_ - operation in formula character

# specifyFOV

Determine the indices of the area of interest inside the sensor. These indices are used later by functions to present data and in _upscaleModel_ during nonlinear reconstruction.

**usage:** [model] = specifyFOV(model,name);

* _model_ - structure with numerical model
* _name_ - name of the element that will be save as FOV