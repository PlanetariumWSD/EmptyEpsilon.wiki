[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Artifact
Subclass of: SpaceObject<br>

An artifact. Can be used for mission scripting.<br><br>
Artifact:setModel(string name)<br>
**Description:** <br>Create an object that looks like another.<br>
**Parameters:**<br>
#1) string name -> type in the name of the item that you wish the artifact to look like.<br>
**Example Code:**<br>


**Artifact:explode()**<br>
**Description:** <br>Have this object explode with a visual explosion. The Artifact is destroyed by this action.<br>
**Parameters:**<br>
#1) **!NO PARAMETERS NEEDED!**<br><br>

**Artifact:allowPickup(bool allow)**<br>
**Description:** <br>Set if this artifact can be picked up or not. When it is picked up, this artifact will be destroyed.<br>
**Parameters:**<br>
#1) bool allow -> this is the true or false statement (false= not allowed to pick up; true= allowed to pick up)