# clearFields

Function to remove specified fields from structures to reduce their memory usage.

**Usage:** `model = clearFields(model, nestedFieldsToRemove);`

* _model_ - A cell array containing model names as strings (e.g., `{'model1', 'model2'}`).
* _nestedFieldsToRemove_ - A cell array containing nested field names to be removed (e.g., `{'qt.vt', 'dd'}`).

# defineMeshInvp

Distributes points (pixels) over the workspace and creates two matrices, X and Y, which store the x and y coordinates representing the grid. The input values are the number of points spread along the width and height of the workspace.

**Usage:** `[model] = defineMeshInvp(model, widthPoints, heightPoints, depthPoints);`

* _model_ - Structure with a numerical model description.
* _widthPoints_ - Mesh width.
* _heightPoints_ - Mesh height.
* _depthPoints_ - Mesh depth (optional, for 3D).

# downscaleModel

Interpolates a model to a coarser mesh used in the inverse problem. This process involves decimation and sensitivity adjustment for the complex permittivity distribution within the model.

**Usage:** `[model] = downscaleModel(mesh, model);`

* _mesh_ - Inverse problem mesh.
* _model_ - Structure with a numerical model description.

# findIndexInvp

Finds indices in a coarse mesh for the inverse problem.

**Usage:** `[Index] = findIndexInvp(modelInvp, element_name);`

* _modelInvp_ - Structure with a numerical model description.
* _element_name_ - Name of the element.

# Landweber

Performs the Landweber iterative algorithm.

**Usage:** `[invp] = Landweber(invp, maxiter, alpha);`

* _invp_ - Structure with an inverse model description.
* _maxiter_ - Maximum number of iterations.
* _alpha_ - Relaxation factor.

# LBP

Performs the Linear Back-Projection algorithm.

**Usage:** `[invp] = LBP(invp);`

* _invp_ - Structure with an inverse model description.

# PINV

Performs the Moore–Penrose pseudoinverse operation.

**Usage:** `[invp] = PINV(invp);`

* _invp_ - Structure with an inverse model description.
* _tol_ - Damping parameter value (optional).

# semiLM

Performs the semilinear Levenberg-Marquardt algorithm.

**Usage:** `[invp] = semiLM(invp, maxiter, alpha, lambda, maxUpdate);`

* _invp_ - Structure with an inverse model description.
* _maxiter_ - Maximum number of iterations.
* _alpha_ - Relaxation factor.
* _lambda_ - Damping parameter value.
* _maxUpdate_ - Maximum number of sensitivity matrix updates.

# upscaleModel

Interpolates the permittivity map to a finer qt mesh. This function requires the expansion of FOV data (extrapolating at FOV's edges).

**Usage:** `[model] = upscaleModel(eps_map, model);`

* _eps_map_ - Permivitity map from an inverse problem mesh.
* _model_ - Structure with a numerical model description.

# withoutRepetition

Converts sensitivity matrices from 'all measurements' to 'without repetitions', reducing the number of rows in the sensitivity matrix by half.

**Usage:** `[model] = WithoutRepetition(model, modelList);`

* _model_ - Vector with application electrode numbers.
* _modelList_ - List of matrices to convert; example matrices include `{min, max, pha}`.
