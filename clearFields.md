Function to remove specified fields from structures to reduce their memory usage.

**usage:** model = clearFields(model, nestedFieldsToRemove)

* _models_ - cell array containing model names as strings (e.g., {'model1', 'model2'})
* _nestedFieldsToRemove_ - cell array containing nested field names to be removed (e.g., {'qt.vt', 'dd'})