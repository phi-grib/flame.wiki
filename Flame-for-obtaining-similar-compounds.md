# Objectives

Flame functionality is being expanded to support compound similarity searches.
Searches can be carried out in multiple chemical spaces, using diverse descriptors and similarity measures. The idea is to use a procedure similar to the one used for build models. 

During the equivalent of model building (simbuild), Flame will receive a chemical database as a large SDFile plus an optional parameter file. Then, in a separate folder, it will copy the file, compute the descriptors and precompute a persistent file optimized for searching.

During the equivalent of predicton (search), Flame will receive a single compound a reference to a  target "model" (database) and an optional parameter file. Then it will carry out a similarity search using the same descriptors used for the database building and the optional parameters (number of similar compounds to retrieve and similarity metrics). The output will be a collection of the n most similar compounds in the target database, each one with a similarity scoring.

The coding will require to produce:

1. simbuild.py: new workflow for database building: idata -> space -> odata
2. search.py: new workflow for similarity search: idata -> lookup -> odata
3. space.py: code for generating the persistent, pre-computed version of the database
4. lookup.py: code for selecting the n most similar compounds to the input 

