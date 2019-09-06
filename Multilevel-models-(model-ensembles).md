# Concept of model ensemble
Flame can build models using as object descriptors (X variables) the results of other (1 or n) models (Y variables). This feature can be used to develop multilevel models, when the top models are built with the results of the lower models or to integrate the results of multiple models for the same endpoint.

# Features
This feature is not limited to two-levels. In theory it is possible to build a model A using the prediction of models B, C and D, where model C uses the results of model E and F.

The key idea is that the top model uses as "input" the output of 1/n models defined as an "ensemble". This output contains both the prediction and the confidence of the prediction (when available). This allow to integrate the results at the top model in a smart way which gives more importance (weight) to the more reliable results.

# How building a model ensemble
For building a model ensemble, we must define the parameter input_type as model_ensemble and define a list of existing models by providing a list of names in parameter ensemble_names. By default the models are built with version 0, but an especific version can also be entered using parameter ensemble_versions

input_type                     : model_ensemble
ensemble_names                 : ['nDIPL2', 'nDIPL3']             
ensemble_versions              : [1,1]  


# Combo models

