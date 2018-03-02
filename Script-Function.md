[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Script Function

Object which can be used to create and run another script. Other scripts have their own lifetime, update and init functions. Scripts can destroy themselves, or be destroyed by the main script.
Script:run(string filename)
Run a script with a certain filename
Script:setVariable(string variable_name, string value)
Set a global variable in this script instance, this variable can be accessed in the main script.
Script:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
Script:typeName()
Returns the class name of this object.
Script:destroy()
Removes this object from the game.