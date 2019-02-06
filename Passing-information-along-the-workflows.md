Flame predict and build methods make use of 'workflows', instantiating all the objects which will carry different tasks and passing information from one object to the next.

The two main pre-defined workflows are.
- _predict_: _idata -> apply -> odata_
- _build_: _idata -> learn -> odata_

Where
- _idata_: object in charge of handling input and generate formatted data, usable by _apply_ or _learn_
- _learn_: object which uses information provided by _idata_ to build a model
- _apply_: object which uses information provided by _idata_ and a pre-existing model to generate a prediction
- _odata_: object in charge of producing the output

The information is transfered using a class name _Conveyor_, which has a certain characteristics which are described here:

1. Any error must insert a descriptive message using the method _setError_. This produces two effects:
- the workflow is aborted and jumps to _odata_
- the error message is handled by _odata_ to produce meaningful messages to the console or as JSON objects, which can be used by web-based GUIs  

2. The class contains internal variables describing the "metadata"
- _manifest_. This is an index, describing characteristics of every key present (but for these three special keys)
- _meta_. Indicates which ones are important keys to be highlighed in the GUIs
- _origin_. Indicates which workflow has generated this result

3. Information must be inserted using the method _addVal_. This updates the indexes mentioned above (_manifest_ and _meta_)

A JSON version of _Conveyor_ can be produced using class method _getJSON_ 

From the command interface, the JSON version of results is generated using `flame -c manage -e MODELNAME -a predict`