[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Script Function

<div> Object which can be used to create and run another script. Other scripts have their own lifetime, update and init functions. Scripts can destroy themselves, or be destroyed by the main script.
</div><dl><dt>Script:run(string filename)</dt><dd> Run a script with a certain filename
</dd><dt>Script:setVariable(string variable_name, string value)</dt><dd> Set a global variable in this script instance, this variable can be accessed in the main script.</dd><dt>Script:isValid()</dt><dd>Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.</dd><dt>Script:typeName()</dt><dd>Returns the class name of this object.</dd><dt>Script:destroy()</dt><dd>Removes this object from the game.</dd></dl></div>