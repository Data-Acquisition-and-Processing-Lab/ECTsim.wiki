# addElement

Adds an element with a given name to a numerical model ('Sensor' cell array). The element must exist in the 'Elements' cell array to be included in the final model and simulation. This function ensures that no element sharing grid points with any other element is added.

**Usage:** `[model] = addElement(model, 'el_name', permittivity, varargin);`

* _model_ - Structure with a numerical model description.
* _el_name_ - Name of the element.
* _permittivity_ - Relative permittivity value (>=1).
* _varargin_ - Optional parameters including conductivity and potential values applied if boundary conditions are set on this element; excitation potential if the potential is switched on the electrode.

# combineElements

Performs an operation (addition, subtraction, or multiplication) on two regions.

**Usage:** `[Index] = combineElements(Index, Index2, operations);`

* _Index_ - First region indices.
* _Index2_ - Second region indices.
* _operations_ - Defined as sum, difference, or product of the two regions.
* _returns_ - Vector of indices resulting from the operation on two regions.

# defineWorkspace

Initiates work on a model. Input arguments describe the size of the area in which the model will be constructed. Values for width and height should be provided in mm. This function creates global variables:
* _Elements_ - A cell array that stores all created simple and complex elements.
* _Sensor_ - A cell array that stores elements making up the final sensor model.
* _nargin_ - 2 for 2D, 3 for 3D.

**Usage:** `[model] = defineWorkspace(width, height, depth);`

* _model_ - Structure with a numerical model description.
* _width_ - Workspace width.
* _height_ - Workspace height.
* _depth_ - Workspace depth (optional for 3D).

# makeTomograph

Optionally prepares the entire body of a cylindrical sensor quickly.

**Usage:** `[model] = makeTomograph(model, radius, height, wallWidth, insulationWidth, numElectrodes, ringPositions, ringRadius, electrodeHeight, electrodeWidthDeg, electrodeThickness, const);`

* _model_ - Structure with numerical model definition (post-_defineWorkspace_ and _defineMesh_).
* _radius_ - Inner radius of the cylindrical sensor.
* _height_ - Height of the cylindrical sensor.
* _wallWidth_ - Thickness of the cylinder wall.
* _insulationWidth_ - Thickness of inner insulation.
* _numElectrodes_ - Number of electrodes.
* _ringPositions_ - Z-position of the center of electrode rings.
* _ringRadius_ - Radius of electrode rings.
* _electrodeHeight_ - Height of the electrodes.
* _electrodeWidthDeg_ - Angular width of a single electrode.
* _electrodeThickness_ - Thickness of electrodes.
* _const_ - A structure containing lists of electrical permittivities and conductivities of the materials used in the sensor construction.

# newComplexElement

Creates a new complex element by combining existing elements. The new element is added to the 'Elements' cell array in the numerical model.

**Usage:** `[model] = newComplexElement(model, name, formula);`

* _model_ - Structure with model description.
* _name_ - Name of the element to be created.
* _formula_ - Operation on elements represented as 'el1+el2', 'el1-el2', or 'el1&el2'.

# newSimpleElement

Creates a new solid geometry element and adds it to the 'Elements' cell array in the numerical model. This function checks whether the name has already been used and selects the appropriate function for calculating the geometry.

**Usage:** `[model] = newSimpleElement(model, shape, name, coord, angle, dimensions, bounding_angle1, bounding_angle2, ring_width);`

**Example:** `[model] = newSimpleElement(model, 'cylinder', 'test_element1', [0, 0, 0], [0, 45, 15], [50, 50, 50], 0, 270, 25);`

* _model_ - Structure with a numerical model description.
* _shape_ - Shape of the element, options include: 'ellipse', 'rectangle', 'ellipsoid', 'cuboid', and 'cylinder'.
* _name_ - Name of the new element.
* _coord_ - Coordinates of the center of the shape, matching the dimensionality of the model.
* _angle_ - Rotation angle of the element.
* _dimensions_ - Dimensions of the object along the x, y, and z axes (for 3D objects).
* _bounding_angle1_ - Start angle for an ellipse segment; default is 0.
* _bounding_angle2_ - End angle for an ellipse segment; default is 360.
* _ring_width_ - Width of a created ring; default creates a solid interior.

# prepareMaps

Prepares three essential maps for discretizing the mesh.

**Usage:** `[model] = prepareMaps(model);`

* _model_ - Structure with a numerical model description.
* List of prepared maps:
  * _model.eps_map_ - Map of relative permittivity (epsilon).
  * _model.sigma_map_ - Map of conductivity (sigma).
  * _model.patternImage_ - Map of elements in the model.

# readFormula

Extracts names of elements and symbols of operations from an algebraic expression. This function is primarily used by `newComplexElement`.

**Usage:** `[components, operations] = readFormula(formula);`

* _formula_ - Algebraic expression, e.g., from `newComplexElement`.
* _components_ - Names of the elements in the formula.
* _operations_ - Operational symbols used in the formula.

# specifyFOV

Determines the indices of the area of interest inside the sensor. These indices are subsequently used by functions to present data and in `upscaleModel` during nonlinear reconstruction.

**Usage:** `[model] = specifyFOV(model, name);`

* _model_ - Structure with a numerical model description.
* _name_ - Name of the element to be saved as the Field of View (FOV).
