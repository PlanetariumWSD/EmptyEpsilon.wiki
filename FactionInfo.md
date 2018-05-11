[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## FactionInfo

**FactionInfo:setName(string name)**<br>
Description here:<br>This is how you will set the name of the faction, this is also how to reference the faction in script.<br>
Parameters:<br>
#1) string name -> This is entered as a word, as in _"name"_. You will use this word to reference the faction in script 
<br><br>

**FactionInfo:setGMColor(int r, int g, int b)**<br>
Description Here:<br>This is how to set the color of the indicator for each faction.<br>
Parameters:<br>
#1) int r -> This is the red scale of the color. This is put in as an integer.<br>
#2) int g -> This is the green scale of the color. This is put in as an integer.<br>
#3) int b -> This is the blue scale of the color. This is put in as an integer.<br><br>

**FactionInfo:setDescription(string description)**<br>
Description Here:<br>In the science database, this will be displayed as a description of each race or faction.<br>
Parameters:<br>
#1) string description -> This is put in as an string/word, this is different _[[...]]_, This will be read by the science db panel.<br><br>

**FactionInfo:setEnemy(P<FactionInfo> other)**<br>
Description Here:<br>This is how to set said faction as an enemy to another faction.<br>
Parameters:<br>
#1) P<FactionInfo> other -> This will be the name of another faction (the string name!)<br><br>

**FactionInfo:setFriendly(P<FactionInfo> other)**<br>
Description Here:<br>This is how to set said faction as a friend to another faction.<br>
Parameters:<br>
#1) P<FactionInfo> other -> This will be the name of another faction (the string name!)<br><br>

**FactionInfo:isValid()**<br>
Descritpion:<br>Check if this is still looking at a valid object. Returns false when the ojects that this variable references is destroyed.<br>
Parameters:<br>
NONE<br><br>

**FactionInfo:typeName()**<br>
Description:<br>Returns the class name of this object.<br>
Parameters:<br>
NONE<br><br>

**FactionInfo:destroy()**<br>
Description:<br>Removes this object from the game.<br>
Parameters:<br>
NONE