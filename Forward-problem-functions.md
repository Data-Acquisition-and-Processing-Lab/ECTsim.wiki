# addNoise

Adds noise to measurements based on the specified signal-to-noise ratio.

**Usage:** `[model] = addNoise(model, SNRdb);`

* _model_ - structure with a numerical model description.
* _SNRdb_ - Signal to Noise Ratio (SNR) of the measurement.

# boundaryVoltageVector

Identifies points with boundary conditions, finds points with unknown potential, sets the voltage on electrodes and screens (Dirichlet), and generates a linear vector (1D) of voltage distribution for a given electrode number. The matrix B is constructed using the column vectors of boundary voltage.

**Important:** The voltage can be gradually reduced at the tips of the electrodes to avoid singular points at sharp edges using a smoothing coefficient.

**Usage:** `[model] = boundaryVoltageVector(model, varargin);`

* _model_ - structure with a numerical model description.
* _varargin_ (if used):
  * _scoeff_ - optional value in the range (0, 0.5] which controls the smoothness.

# calculateComponents

Calculates values of measurement components, used by the `calculateMeasurement` function.

**Usage:** `[model] = calculateComponents(model);`

* _model_ - structure with a numerical model description.
* Calculated values include:
  * _model.C_ - Capacitance.
  * _model.G_ - Conductivity.
  * _model.Y_ - Admittance.

# calculateElectricField

Calculates electric field vectors at the points of a nonuniform mesh stored in the qt structure. Electric field components [Ex, Ey] are stored in two matrices: qt.Ex and qt.Ey, where the number of rows equals the number of leaves, and the number of columns equals the number of excitations. Varargin is used only by the `calculatePotential` function.

**Usage:** `[model] = calculateElectricField(model, varargin);`

* _model_ - structure with a numerical model description.
* _varargin_ (if used by `calculatePotential`):
  * _mode_ - 'mldivide' (default) or 'bicgstab'; 'bicgstab' is iterative and suggested for 3D simulations with an excessive number of mesh elements.
  * _tol_ - tolerance value for the 'bicgstab' algorithm, default is 1e-3.

# calculateMeasurement

Calculates values of measurements.

**Usage:** `[model] = calculateMeasurements(model);`

* _model_ - structure with a numerical model description.
* Calculated values:
  * _model.K_ - Complex capacitance.
  * Uses `calculateComponents` to obtain:
    * _model.C_ - Capacitance.
    * _model.G_ - Conductivity.
    * _model.Y_ - Admittance.

# calculatePotential

Calculates electric field potential at the points of a nonuniform mesh stored in the qt structure. If a 3D simulation in Matlab results in an "out of memory" error, an iterative calculation can be used by setting the mode to 'bicgstab'.

**Usage:** `[model] = calculatePotential(model, mode, tol);`

* _model_ - structure with a numerical model description.
* _mode_ - 'mldivide' (default) or 'bicgstab'; 'bicgstab' is iterative and is suggested for 3D simulations with an excessive number of mesh elements.
* _tol_ - tolerance value for the 'bicgstab' algorithm, default is 1e-3.

# calculateSensitivityMaps

Calculates sensitivity at the points of a nonuniform mesh stored in the qt structure using a scalar product with the conjugate. Sensitivity is stored in sparse vectors S(elem,pair), where the number of rows equals the number of leaves and the number of columns equals the number of electrode pairs. The calculated sensitivity depends on the size of the pixel and requires normalization before interpolation to a uniform mesh.

**Usage:** `[model] = calculateSensitivityMaps(model);`

* _model_ - structure with a numerical model description.

# electrodePairs

Calculates two indices of electrode numbers for electrode pairs (application electrode, sensing electrode). The position in the vectors corresponds to the order of measurement of mutual capacitance of electrodes.

**Usage:** `[application, receiving] = electrodePairs(elecNum, all);`

* _elecNum_ - number of electrodes in the sensor.
* _all_ - 0 for without, 1 with repeating measurements (1-2 and 2-1).
* _application_ - vector with application electrode numbers.
* _receiving_ - vector with sensing electrode numbers.

# findBoundaryCondInd

Finds mesh points where:
* Boundary conditions are set (every point in the model that has a known value of electric potential).
* Potential is switched (e.g., excitation electrodes).
* Potential is unknown and should be calculated.

**Usage:** `[bcInd, elInd, calcInd] = findBoundaryCondInd(model);`

* _model_ - structure with a numerical model description.
* Returns three sets of point indices.

# findElement

Finds an element by name within a cell array and returns its index. If no element with the given name exists, the function returns 0.

**Usage:** `[n] = findElement(name, cellArray);`

* _name_ - The name of the element.
* _cellArray_ - Could be model.elements or model.sensor.
* _n_ - The index of the element.

# findIndex

Finds indices in a mesh based on the element name.

**Usage:** `index = findIndex(model, element_name);`

* _model_ - Structure with a numerical model description.
* _element_name_ - The name of the element.

# getConductivityMap

Creates a vector of conductivity values for the elements in the workspace.

**Usage:** `[sigmaMap] = getConductivityMap(model);`

* _model_ - Structure with a numerical model description.
* _sigmaMap_ - Map of conductivity values normalized by \(2\pi f \epsilon_0\).

# getElementMap

Generates a pixel map of elements in the model, where pixel values correspond to the unique number of each element.

**Usage:** `[epsilon_map, sigma_map] = getElementMap(model);`

* _model_ - Structure with a numerical model description.
* _epsilon_map_ - 2D matrix containing epsilon values for the model.
* _sigma_map_ - 2D matrix containing sigma values for the model.

# getPermittivityMap

Creates a vector of permittivity values for the elements in the workspace.

**Usage:** `[epsMap] = getPermittivityMap(model);`

* _model_ - Structure with a numerical model description.
* _epsMap_ - Map of relative permittivity values.

# sensorElectrodePairs

Sets the number of electrode pairs and assigns excitation voltages to both excitation and receiving electrodes.

**Usage:** `[model] = sensorElectrodePairs(model);`

* _model_ - Structure with a model description. This function requires some sensor fields to be set before running: sensor.measurements_all.

# setElectrodes

Identifies and enumerates electrodes based on their excitation potential within the model.

**Usage:** `[model] = setElectrodes(model);`

* _model_ - Structure with a numerical model description.
