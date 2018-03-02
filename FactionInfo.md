[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## FactionInfo

FactionInfo:setName(string name)
FactionInfo:setGMColor(int r, int g, int b)
FactionInfo:setDescription(string description)
FactionInfo:setEnemy(P<FactionInfo> other)
FactionInfo:setFriendly(P<FactionInfo> other)
FactionInfo:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
FactionInfo:typeName()
Returns the class name of this object.
FactionInfo:destroy()
Removes this object from the game.
