`````spwrap````` configurations are read from System properties using `System.getProperty(String, String)` method.

List of properties:

* * * * * `````spwarp.use_status_fields`````
Default value: `````true`````
Description: 
Every Stored procedure that is being invoked by `````spwrap````` by default should have the most last parameters as output parameters of type `````SMALLINT````` and `````VARCHAR````` to represent the stored procedure status code and message respectively.

However you might not to use this way of returning execution status of your stored procedure, so to turn this feature of set this property to `false`.

* * * * * `````spwarp.success_code`````
Default value: `````0`````
Description:
As mentioned in the description of `````spwarp.use_status_fields`````, that every stored procedure _____by default_____ need to provide 2 additional output parameters at the last of parameter list to represent stored procedure execution status code and optional message. by default the code `````0````` means success, so if your stored procedure returns values other than `````0`````, then a CallException will be thrown by `````spwrap`````, however according to `````spwarp.use_status_fields````` you can turn this feature off at all, however if you just want to change the success value, then use this property `````spwarp.success_code`````.


