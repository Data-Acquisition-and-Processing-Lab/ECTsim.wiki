# clearFields

Function to remove specified fields from structures to reduce their memory usage.

**usage:** model = clearFields(model, nestedFieldsToRemove);

* _model_ - cell array containing model names as strings (e.g., {'model1', 'model2'})
* _nestedFieldsToRemove_ - cell array containing nested field names to be removed (e.g., {'qt.vt', 'dd'})

# LBP

Performs Linear Back-Projection algorithm.

**usage:** [invp] = LBP(invp);

_invp_ -  structure with inverse model description

# PINV

Performs Moore–Penrose pseudoinverse.

**usage:** [invp] = PINV(invp);

_invp_ - structure with inverse model description
_tol_ - a damping parameter value
