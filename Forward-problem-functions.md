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

# combineElements

Function performs an operation (addition, or, substraction ) of two region

**usage:** [Index]=combineElements(Index, Index2, operations);

* _Index_ - first region indices
* _Index2_ - second region indices
* _operations_ - define as sum, difference or product of two regions
* _returns_: vector of indices operation on 2 region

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

# getElementMap

getElementMap generates a pixel map of elements in the model. Pixel values is equal to the unique number of the element.

**usage:** [epsilon_map, sigma_map] = getElementMap(model);

* _model_ - structure with a numerical model description
* _epsilon_map_ - 2D matrix with epsilon values in the described model
* _sigma_map_ - 2D matrix with sigma values in the described model