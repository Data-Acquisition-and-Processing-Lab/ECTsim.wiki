# addElement

addElement adds an element of given name to a numerical model ('Sensor' cell array). The element must exist in the 'Elements' cell array. This means it will be included in the final model and simulation. It prevents from adding element that shares grid points with any other element in the numerical model.

**usage:** [model] = addElement(model,'el_name',permittivity,varargin)

* _model_ - structure with a numerical model description
* _elname_ - a name of the element
* _permittivity_ - relative permittivity value (>=1)
* _conductivity_ - conductivity value
* _varargin_ - potential value applied if boundary conditions are set on this element; excitation potential if the potential is switched on the electrode

# addNoise

Adds noise to measurements.

**usage:**     |[model] = addNoise(model, SNRdb)|
 
* _model_ - structure with a numerical model description
* _SNRdb_ - signal to noise ratio of measurement
