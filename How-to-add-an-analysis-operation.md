## How to add an analysis operation
To add an analysis operation, you need to inherit from **BaseOperationClass**. 
* All the needed parameters need to be set through _set_parameters_. 
* Override _process_data_ to set up the data analysis operation.
* Make sure to give the class a unique name by overriding _\_operation_name_.
* If any parameters used, override both _save_parameters_ and _load_parameters_ to push all the parameters in and get them from a python collection. This methods will be used to save and load the parameters.
* Don't forget to register the operation in the queue. To do so, use the following code:
> baseoperationclass.register(**Your class name**)

See an example of an operation class at **_operationexample.py_**