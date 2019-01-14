# Introduction
The most important input for Flame are molecular structures in SDFile format. Very often, one or many of the structures present within this file are wrong or contain some problem preventing them to be processed in the workflow. 

Error handling is oriented to capture these errors, prevent program crashing and show informative messages. Most of it  is implemented in `idata`, but there is also code in other modules in the `/chem` folder.

# Workflow
The processing of an input SDFile in idata is summarized in the following workflow


![Flowchart of idata (1/2)](https://github.com/phi-grib/flame/blob/master/images/flowchart-errors-1.png)

![Flowchart of idata (2/2)](https://github.com/phi-grib/flame/blob/master/images/flowchart-errors-2.png)


# General principles
1. RDKit is used for SDFile handling. Compounds unable to produce a valid molecular object in RDKit are discarded from the beggining and do not count in the list of valid input structures. This principle is illustrated in the following code:

>     suppl = Chem.SDMolSupplier(ifile)
>     num_mols = 0
>     for mol in suppl:
>         if mol is not None :
>             num_mols += 1
>     return num_mols

This principle must be applied everywhere. Alternative methods to count molecules within a SDFile (e.g. len(suppl))) must be avoided, because they included pieces of the SDFile discarded by the method above, leading to inconsistencies

2. Methods used to process SDFiles must return a list of booleans (success_list) for every input compound which indicates if the output file contains this compound (True) or not (False). 

Please note that False must be interpreted "This compound is absent in the output file" and not that the structure is wrong or has associated any other problem


