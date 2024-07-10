# drawElectricField 

Draws a selected component or module of electric field.

**usage:**   [] = drawElectricField(model, mode, part, comp, electrode, (method));

* _model_   - numerical model 
* _mode_  -  'px', 'mm'
* _part_  - 'real', 'imag'
* _comp_    - 'Ex', 'Ey', 'Em' (modulus) 
* _electrode_    -  0 potential maps for every electrode, >0 only selected electrode
* _(method)_ - for 3D it is optional to choose method of presentation - 'mpr' or 'slice';

# drawInterpreter

It is function used by _drawMap_ and _drawInvpMap_ to interpret parameter selected by user.

**usage:** [sets] = drawInterpreter(varargin);

Varargin values can be in any order
* _sets.mode_ - 'mm' or 'px'
* _sets.part_ - 'real' or 'imag'. This is for potential, electric field and sensitivity matrix.
* _sets.electrode_ - number of electrode or pair of electrodes. This is option for potential, electric field and sensitivity matrix.
* _sets.method_ - 'mpr' or 'surf' or 'slice'. This is for 3D only.
* _sets.ix_ - indices of mesh elements that are in area to present, if 0 then whole matrix will be presented. 

# drawInvpMap

Draws maps of selected parameter.

**usage:** [] = drawInvpMap(model, parameter, varargin);

* _model_ - structure with numerical model
* _parameter_ - name of parameter that will be presented:

> * 'permittivity' - permittivity distribution in inverse problem matrix
> * 'conductivity' - conductivity distribution in inverse problem matrix 

Varargin values are interpeted by _drawInterpreter_ and can be given in any order
* _mode_ - 'mm' or 'px'
* _method_ - 'mpr' or 'surf' or 'slice'. This is for 3D only.
* _ix_ - indices of mesh elements that are in area to present, if 0 then whole matrix will be presented.

# drawMap

Draws maps of selected parameter.

**usage:** [] = drawMap(model, parameter, varargin);

* _model_ - structure with numerical model
* _parameter_ - name of parameter that will be presented:

> * 'V' - electric potential distribution
> * 'Em', 'Ex', 'Ey', 'Ez' - electric field distribution
> * 'S' - sensitivity matrix
> * 'pattern' - list of elements in the model
> * 'permittivity', 'epsilon' - permittivity distribution in full matrix or in quadtree
> * 'conductivity', 'sigma' - conductivity distribution in full matrix or in quadtree 

Varargin values are interpeted by _drawInterpreter_ and can be given in any order
* _mode_ - 'mm' or 'px'
* _part_ - 'real' or 'imag'. This is for potential, electric field and sensitivity matrix.
* _electrode_ - number of electrode or pair of electrodes. This is option for potential, electric field and sensitivity matrix.
* _method_ - 'mpr' or 'surf' or 'slice'. This is for 3D only.
* _ix_ - indices of mesh elements that are in area to present, if 0 then whole matrix will be presented.

# drawPatternImage 

Draws pattern image with distribution of objects in the model.

**usage:**   [] = drawPatternImage(model, mode, (method));

* _model_   - numerical model 
* _mode_  -  'px', 'mm'
* _(method)_ - for 3D it is optional to choose method of presentation - 'surf', 'mpr' or 'slice';

# drawPotential 

Draws potential maps for selected excitations.

**usage:**   [] = drawPotential(model, mode, part, electrode, (method));

* _model_   - numerical model 
* _mode_  -  'px', 'mm'
* _part_  - 'real', 'imag'
* _electrode_    -  0 potential maps for every electrode, >0 only selected electrode
* _(method)_ - for 3D it is optional to choose method of presentation - 'mpr' or 'slice';

# drawSensitivityMap 

Draws sensitivity maps for given electrodes.

**usage:**   [] = drawSensitivityMap(model, mode, part, draw, (method));

* _model_   - numerical model 
* _mode_  -  'px', 'mm'
* _part_  - 'real', 'imag'
* _draw_    -  application electrode number (combinations with this electrode are selected) or [e1 e2] pair of electrodes - [2 13]
* _(method)_ - for 3D it is optional to choose method of presentation - 'mpr' or 'slice';

# MPR

Multiplanar reconstruction is a method for 3D data presentation. The three cross-sections are shown in separate images: xy, xz and yz. You can change the presented image by clicking in the selected location with the left mouse button. The crosshairs indicate the current presented position. By dragging the right mouse button, you can control the 'w' and 'c' parameters of windowing. Method can be used by _drawMap_ and _drawInvpMap_ for 3D data.

**usage:** [] = mpr(data, varargin);

* _data_ - 3D matrix with values to present

If varargin:
* _mesh_ - is a structure with X, Y and Z (optional) meshgrid list of pixels coordinates.

# oneSliceView

Is a type of _sliceView_ that present only one slice. It is a method of 2D data presentation. By dragging the right mouse button, you control the 'w' and 'c' parameters of windowing. Method is used by _drawMap_ and _drawInvpMap_ for 2D data.

**usage:** [] = oneSliceView(data, varargin);

* _data_ - 2D matrix with values to present

If varargin:
* _mesh_ - is a structure with X and Y meshgrid list of pixels coordinates.

# plotMeasurement 
Plots mutual measurements of electrodes. Maximally 8 plots.
 
**usage:** [] = plotMeasurements(mode, part, index, modelList, (nameList));

* _mode_  - 'linear', 'log'
* _part_  - 'C', 'G'
* _index_ - range of dispalyed pairs of electrodes - [1:31]
* _modelList_ - list of models - {modelMin; modelMax}
* _nameList_ - list of names for capacitances vectors used in legend - {'min';'max'} if no name list then default names are used model1, model2 ...

# plotNorm 
Plots norms calculeted during reconstruction

**usage:** [] = plotNorm(parameter, model, name, (part));

* _parameter_ - Name of norm to plot - 'residue' or 'error'
* _model_ -  structure with a numerical model description of inverse problem
* _name_ - list of names of models - {'LBP', 'PINV'}
* _part_ - real or imag

# shadedSurfaceDisplay

Function to 3D data presentation using Phong shading. It is used by _drawInvpMap_ and _drawMap_ for permittivity and conductivity distributions.

**usage:** [] = shadedSurfaceDisplay(patternImage, varargin);

* _patternImage_ - 3D matrix with values of parameter to present.

If varargin:
* _mesh_ - is a structure with X, Y and Z meshgrid list of pixels coordinates.

# shadedSurfaceDisplayPattern

It is specific version of shadedSurfaceDisplay for presentation of model elements list. It is used by _drawPatternImage_ with method 'surf'.

**usage:** [] = shadedSurfaceDisplayPattern(patternImage, varargin);

* _patternImage_ - 3D matrix with numbers indicating the numbering of elements in the model.

If varargin:
* _mesh_ - is a structure with X, Y and Z meshgrid list of pixels coordinates.

# sliceView

It is a method of 3D data presentation that uses only one image at a time (a slice across the Z-axis). If you want to view a different cross-section, you can change it by clicking the left mouse button and dragging from left to right or from bottom to top. By dragging the right mouse button, you control the 'w' and 'c' parameters of windowing. Method can used by _drawMap_ and _drawInvpMap_ for 3D data.

**usage:** [] = sliceView(data, varargin);

* _data_ - 3D matrix with values to present

If varargin:
* _mesh_ - is a structure with X, Y and Z  meshgrid list of pixels coordinates.
