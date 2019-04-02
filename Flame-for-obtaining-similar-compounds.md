# Objectives

Flame functionality is being expanded to support compound similarity searches.
Searches can be carried out in multiple chemical spaces, using diverse descriptors and similarity measures. The idea is to use a procedure similar to the one used for build models. 

# Strategy for the implementation
Databases are equivalent to models and will be created exactly in the same way

`flame -c manage -a new -e MYDATABASE`

During the equivalent of model building (sbuild), Flame will receive a chemical database as a single SDFile plus an optional parameter file. 

`flame -c sbuild -e MYDATABASE -f MYDATABASE.sdf -p delta.txt`

Then, the input file will be copied to the model folder, descriptors will be computed and Flame will create and store in the folder a persistent file optimized for searching.

During the equivalent of predicton (search), Flame will receive a single compound a reference to a  target "model" (database) and an optional parameter file. 

flame -c search -e MYDATABASE -f MYQUERY.sdf -p search.txt

Then it will carry out a similarity search using the same descriptors used for the database building and the optional parameters (number of similar compounds to retrieve and similarity metrics). The output will be a collection of the n most similar compounds in the target database, each one with a similarity scoring.

# Coding

1. sbuild.py: new workflow for database building: idata -> slearn -> odata
2. search.py: new workflow for similarity search: idata -> similar -> odata
3. slearn.py: code for generating the persistent, pre-computed version of the database
4. similar.py: code for selecting the n most similar compounds to the input 

