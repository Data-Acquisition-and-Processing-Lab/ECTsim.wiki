# clearFields

Function to remove specified fields from structures to reduce their memory usage.

**usage:** model = clearFields(model, nestedFieldsToRemove);

* _model_ - cell array containing model names as strings (e.g., {'model1', 'model2'})
* _nestedFieldsToRemove_ - cell array containing nested field names to be removed (e.g., {'qt.vt', 'dd'})

# defineMeshInvp

Distributes points (pixels) over the workspace. It creates two variables - matrices X and Y storing respectively. X and Y co-ordinates that represent the grid. Values at the input are numbers of points spread along the width and height of the workspace 

* nargin = 3 ->2D
* nargin = 4 ->3D

**usage:** [model] = defineMeshInvp(model,widthPoints,heightPoints,(depthPoints));

* _model_     - structure with a numerical model description
* _widthPoints_        -  mesh width
* _heightPoints_       -  mesh height
* _depthPoints_        -  mesh depth

# downscaleModel 

Interpolates model to a coarser mesh used in inverse problem. Decimation. Sensitivity for complex permittivity distribution in the model. Complex permittivity distribution in object.

**usage:** [model] = downscaleModel(mesh, model);

* _mesh_ - inverse problem mesh
* _model_ - structure with a numerical model description

# findIndexInvp

FindIndexInvp finds indices in a coarse mesh of inverse problem.

**usage:** [Index] = findIndexInvp(modelInvp, element_name);

* _modelInvp_ - structure with a numerical model description 
* _element_name_ - a name of the element 

# Landweber

Performs Landweber algorithm.

**usage:** [invp] = Landweber(invp,maxiter,alpha);

* _invp_ - structure with inverse model description
* _maxiter_ - a max number of iteration
* _alpha_ - a relaxation factor values

# LBP

Performs Linear Back-Projection algorithm.

**usage:** [invp] = LBP(invp);

_invp_ -  structure with inverse model description

# PINV

Performs Moore–Penrose pseudoinverse.

**usage:** [invp] = PINV(invp);

_invp_ - structure with inverse model description
_tol_ - a damping parameter value

# semiLM

Performs semilinear Levenberg Marquardt algorithm.

**usage:** [invp] = semiLM(invp,maxiter,alpha,lambda,maxUpdate);

* _invp_ - structure with inverse model description
* _maxiter_ - a max number of iteration
* _alpha_ - a relaxation factor values
* _lambda_ - a damping parameter value
* _maxUpdate_ - a max number of sensitivity matrix update

# upscaleModel

upscaleModel interpolates permittivity map to finer qt mesh; This function requires expanding of FOV data (extrapolating at FOV's edges). 

**usage:** [model] = upscaleModel(eps_map, model);

* _eps_map_ - inverse problem mesh
* _model_ - structure with a numerical model description

# withoutRepetition 

Function converts sensitivity matrices for the minimum, maximum and object from 'all measurements' to 'without repetitions';
number of rows is reduced by half in the sensitivity matrix;

**usage:** [model] = WithoutRepetition(model, modelList);

* _model_ - vector with application electrode numbers
* _modelList_  - list of matrices to convert; example matrices {min, max, pha}

