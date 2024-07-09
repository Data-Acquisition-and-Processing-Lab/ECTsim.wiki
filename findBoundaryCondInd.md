Finds mesh points where: 
* boundary conditions are set (every point in the model that has a known value of electric potential);
* potential is switched (e.g. excitation electrodes)
* potential is unknown and should be calculated
 
**usage:** [bcInd, elInd, calcInd] = findBoundaryCondInd(model);

* _model_     - structure with a numerical model description
* _returnes_ - three set of point indices