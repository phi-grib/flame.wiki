Flame predict and build methods make use of 'workflows', instantiating all the objects which will carry different tasks and passing information from one object to the next.
The information is transfered using a dicctionary called 'results', which has a certain characteristics which are described here:

1. Any error must insert a key name 'error' in results, with a descriptive message. This produces two effects:
- the workflow is aborted and jumps to odata
- the error message is handled by odata to produce meaningful messages to the console or as JSON objects, which can be used by web-based GUIs  

2. The dictionary contains three special keys
- manifest. This is an index, describing characteristics of every key present (but for these three special keys)
- meta. Indicates which ones are important keys to be highlighed in the GUIs
- origin. Indicates which workflow has generated this result

3. Information must be inserted using the utility function utils.add_results. This facilitate the updating of the indexes mentioned above (manifest and meta)

A JSON version of results can be returned by odata for prediction and error workflows (defined by a parameter)

For build workflows, the JSON version of results can be accessed using flame -c manage -e MODELNAME -a predict