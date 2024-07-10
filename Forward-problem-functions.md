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

# calculateComponents

Calculates values of measurement components. Function used by calculateMeasurement.

**usage:** [model] = calculateComponents(model);
  
* _model_ - structure with a numerical model description

Calculeted values:
* _model.C_ - capacitance
* _model.G_ - conductivity
* _model.Y_ - admitance

# calculateElectricField

Calculates electric field vectros in the points of nonuniform mesh stored in qt structure. Electric field components [Ex,Ey] stored in 2 matrices qt.Ex and qt.Ey  number of rows equals a number of leafs,  number of columns equals a number of excitations. 
Varargin is used only by _calculatePotential_ function. For 3D simulation 'mldivide' can take to much memory. If Matlab gives error "out of memory" you can use iterative calculaton by using _mode_ (varargin).

**usage:** [model] = calculateElectricField(model, varargin);

* _model_     - structure with a numerical model description

If varargin (used by _calculatePotential_):
* _mode_ - 'mldivide' or 'bicgstab', 'mldivide' is default, 'bicgstab' is iterative and it is sugested for 3D with excesive number of mesh elements
* _tol_ - is a tolerance value for 'bicgstab' algorithm, 1e-3 is default.

# calculateMeasurement

Calculates values of measurements.

**usage:** [model] = calculateMeasurements(model);
  
* _model_ - structure with a numerical model description

Calculeted values:
* _model.K_ - complex capacitance

And uses _calculateComponents_ to obtain
* _model.C_ - capacitance
* _model.G_ - conductivity
* _model.Y_ - admitance

# calculatePotential

CCalculates electric field potential in the points of nonuniform mesh stored in qt structure. For 3D simulation 'mldivide' can take to much memory. If Matlab gives error "out of memory" you can use iterative calculation by using 'bicgstab' mode. This function is called by _calculateElectricField_.

**usage:** [model] = calculatePotential(model, mode, tol);

* _model_     - structure with a numerical model description
* _mode_ - 'mldivide' or 'bicgstab', 'mldivide' is default, 'bicgstab' is iterative and it is sugested for 3D with excesive number of mesh elements
* _tol_ - is a tolerance value for 'bicgstab' algorithm, 1e-3 is default.

# calculateSensitivityMaps

Calculates sensitivity in the points of nonuniform mesh stored in qt structure. Sensitivity is calculated using scalar product with conjugate.
* sparse vectors S(elem,pair) 
* number of rows equals a number of leafs, 
* number of columns equals the number of electrode pairs;
* calculated sensitivity depends on the size of the pixel;
* the display requires normalization before interpolation to uniform mesh;

**usage:** [model] = calculateSensitivityMaps(model);

_model_     - structure with a numerical model description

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

FindIndex finds indices in a mesh.

**usage:** Index = findIndex(model, element_name);

* _model_ - structure with a numerical model description 
* _element_name_  - a name of the element 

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

# sensorElectrodePairs 

sets number of electrode numbers in the electrode pairs
sets vector of excitation voltages on excitation and receiving electrodes

**usage:** [model] = sensorElectrodePairs(model);

_model_    - structure with model description (function requires some sensor field to be set befor running: sensor.measurements_all)

# setElectrodes

finds elements with the excitation potential and enumerates electrodes;

**usage:** [model] = setElectrodes(model);

* _model_ - structure with a numerical model description
