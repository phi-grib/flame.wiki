# Documentation strategy

## Scope

Documentation of models aims to make persistent in an organized way all relevant information resulting from model development.

## Type of information

Currently, three levels of documentation are considered according to the final user of the model.

1. Level 1: Basic information (Date, endpoint, contact details, short description)
2. Level 2: Contains details on model building (descriptors, parameters, applicability domain technique etc). Intended to facilitate reproducibility among modelers.
3. Level 3: Intended for regulators. Contains extended information of the model as well as justification of its use.

## Documentation in flame

At this moment, there is available a YAML file with all documentation fields. Includes meta-information and a empty field witch is filled (partially) during model building.

### Information sources:

* Parameters.YAML: Contains configuration information that is necessary for documentation of the model.
* results.pkl: Contains information resulting from model pre-processing of data and model performance.
* user: Information that the user should fill by hand (e.g., detailed information of the endpoint, justification of model applicability etc (Basically level 3 information and some level 1 fields)

## Class documentation.py

This class will load into documentation.YAML all the fields that can be automatically assigned after model building and manage the different types of output documents to generate as well.

Documents to be generated:

Model information:
  - Spreadsheet template: Template defined to document models in a machine-readable format.
  - Markdown draft: Template defined to document models in QMRF format.

Prediction report:
  - Report on the application of the model to query compounds (QPRF like template). This QPRF will can be generated using the last set of compounds predicted by a model. This implies the serialization of some information just after the prediction (i.e., date, molecules, etcétera). 

Created documents will be stored in model folder. 


