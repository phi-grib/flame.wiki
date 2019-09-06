# Objectives

Flame functionality is being expanded to support compound similarity searches.
Searches can be carried out in multiple compound collections, using diverse descriptors and similarity measures. The idea is to use a procedure similar to the one used for build models. 

# Strategy for the implementation
Searches are preformed on chemical spaces (a collection of compounds described using certain descriptors) are equivalent to models and will be created exactly in the same way. 

`flame -c manage -a new -s MYSPACE`

Note that the -e is replaced by -s when refering to a chemical space

During the equivalent of model building (sbuild), Flame will receive a collection of compounds as a single SDFile plus an optional parameter file.

`flame -c sbuild -s MYSPACE -f MYSPACE.sdf -p delta.txt`

Then, the input file will be copied to the model folder, descriptors will be computed and Flame will create and store in the folder a persistent file optimized for searching.

During the equivalent of predicton (search), Flame will receive a single compound a reference to a target chemical space and an optional parameter file. 

`flame -c search -s MYDATABASE -f MYQUERY.sdf -p search.txt`

Then it will carry out a similarity search using the same descriptors used for the database building and the optional parameters (number of similar compounds to retrieve and similarity metrics). The output will be a collection of the n most similar compounds in the target chemical space, each one with a similarity scoring.

# Coding

1. sbuild.py: new workflow for database building: idata -> slearn -> odata
2. search.py: new workflow for similarity search: idata -> sapply -> odata
3. slearn.py: code for generating the persistent, pre-computed version of the chemical space
4. sapply.py: code for selecting the n most similar compounds to the input 

# Terminology

* -e to -s
* build to sbuild
* learn to slearn
* predict to search
* apply to sapply


# example of delta file

`similarity_metric : Tanimoto`

`similarity_cutoff_distance : 0.1`

`similarity_cutoff_num : 20`

similarity_metric options are `Tanimoto` and `Euclidean` for now. Tanimoto will work only for fingerprints and Euclidean for quantitative molecular descriptors

Any parameter left empty will not operate limiting the results, even if for development purposes the maximum number of results is limited 