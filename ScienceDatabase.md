[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ScienceDatabase
ScienceDatabase:setName(string name)
ScienceDatabase:addEntry(string name)
ScienceDatabase:addKeyValue(string key, string value)
ScienceDatabase:setLongDescription(string text)
ScienceDatabase:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
ScienceDatabase:typeName()
Returns the class name of this object.
ScienceDatabase:destroy()
Removes this object from the game.