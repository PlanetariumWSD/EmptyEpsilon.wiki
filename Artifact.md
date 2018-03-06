[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Artifact
Subclass of: SpaceObject<br>



An artifact. Can be used for mission scripting.<br><br>
**Artifact:setModel(string name)**<br>
Set the 3D model used for this artifact. Example: setModel("artifact6"), setModel("shield_generator"), setModel("ammo_box"). Check model_data.lua for all possible options.<br><br>


**Artifact:explode()**<br>
Have this object explode with a visual explosion. The Artifact is destroyed by this action.<br><br>


**Artifact:allowPickup(bool allow)**<br>
Set if this artifact can be picked up or not. When it is picked up, this artifact will be destroyed.<br><br>