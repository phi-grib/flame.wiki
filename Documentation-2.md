# Model documentation

Flame will support model documentation in the following ways:

1. Defining a documentation class with all the required information
2. Populating automatically the documentation class fields that describe methodological aspects, either defined as modeling parameters, or quality analysis results
3. Supporting the input of user-defined documentation class fields, like the description of the endpoint, the name and address of the modeling engineer, etc.
4. Generating diverse model documentation formats (e.g. QMRF) as PDF or other exportable/editable text formats
5. Providing API access to the documentation  

Key features:

* Model documentation will be stored within the model folder of each version, making it exportable
* Only end-user input will be stored as a YAML file. All the rest of the information will be retrieved on the fly from respective classes (parameters/results) uppon request, to guarantee full consistency
* End-user input and report generation will be supported by manage commands, as well as from API calls 
* Model ID will not be automatically generated. Uniqueness in a certain domain (project, company, etc.) is a responability of the end-user

[under development]