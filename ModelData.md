[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ModelData

ModelData:setName(string name)
ModelData:setMesh(string mesh_name)
ModelData:setTexture(string texture_name)
ModelData:setSpecular(string specular_texture_name)
ModelData:setIllumination(string illumination_texture_name)
ModelData:setRenderOffset(sf::Vector3f mesh_offset)
ModelData:setScale(float scale)
ModelData:setRadius(float radius)
ModelData:setCollisionBox(sf::Vector2f collision_box)
ModelData:addBeamPosition(sf::Vector3f position)
ModelData:addTubePosition(sf::Vector3f position)
ModelData:addEngineEmitor(sf::Vector3f position, sf::Vector3f color, float scale)
ModelData:addEngineEmitter(sf::Vector3f position, sf::Vector3f color, float scale)
ModelData:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
ModelData:typeName()
Returns the class name of this object.
ModelData:destroy()
Removes this object from the game.