# MPR

**usage:** mpr();

# oneSliceView

**usage:** oneSliceView();

# plotMeasurement 
Plots mutual measurements of electrodes. Maximally 8 plots.
 
**usage:** [] = plotMeasurements(mode, part, index, modelList, (nameList));

* _mode_  - linear, log
* _part_  - C, G
* _index_ - range of dispalyed pairs of electrodes - 1:31
* _modelList_ - list of models - {modelMin; modelMax}
* _nameList_ - list of names for capacitances vectors used in legend - {'min';'max'} if no name list then default names are used model1, model2 ...
