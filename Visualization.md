# MPR

**usage:** mpr();

# oneSliceView

**usage:** oneSliceView();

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
