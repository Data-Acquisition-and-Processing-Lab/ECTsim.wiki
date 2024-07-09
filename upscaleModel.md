upscaleModel interpolates permittivity map to finer qt mesh; This function requires expanding of FOV data (extrapolating at FOV's edges). 

**usage:** [model] = upscaleModel(eps_map, model);

* _eps_map_ - inverse problem mesh
* _model_ - structure with a numerical model description
