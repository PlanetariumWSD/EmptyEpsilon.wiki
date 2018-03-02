[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Artifact
Subclass of: SpaceObject
An artifact. Can be used for mission scripting.
Artifact:setModel(string name)
Set the 3D model used for this artifact. Example: setModel("artifact6"), setModel("shield_generator"), setModel("ammo_box"). Check model_data.lua for all possible options.
Artifact:explode()
Have this object explode with a visual explosion. The Artifact is destroyed by this action.
Artifact:allowPickup(bool allow)
Set if this artifact can be picked up or not. When it is picked up, this artifact will be destroyed.