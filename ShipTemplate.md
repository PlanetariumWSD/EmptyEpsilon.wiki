[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ShipTemplate

ShipTemplates are created when EmptyEpsilon is started. And used to fill the ship starting statistics, and other information.<br><br><br>



**ShipTemplate:setName(string name)**<br>
Description here:<br><br>


**ShipTemplate:setClass(string class_name, string sub_class_name)**<br>
Set the class name, and subclass name for the ship. Used to divide ships into different classes.<br><br>


**ShipTemplate:setDescription(string description)**<br>
Set the description shown for this ship in the science database.<br><br>


**ShipTemplate:setType(TemplateType type)**<br>
Sets the type of template. Defaults to normal ships, so then it does not need to be set. Example: template:setType("ship"), template:setType("playership"), template:setType("station")<br><br>


**ShipTemplate:setDefaultAI(string default_ai_name)**<br>
Set the default AI behaviour. EE has 3 types of AI coded into the game right now: "default", "fighter", "missilevolley"<br><br>


ShipTemplate:setModel(string model_name)
Set the 3D model to be used for this template. The model referers to data set in the model_data.lua file.
ShipTemplate:setDockClasses(std::vector<string> classes)
Supply a list of ship classes that can be docked to this ship. setDockClasses("Starfighter") will allow all small starfighter type ships to dock with this ship.
ShipTemplate:setEnergyStorage(float energy_amount)
Set the amount of energy available for this ship. Note that only player ships use energy. So setting this for anything else is useless.
ShipTemplate:setRepairCrewCount(int amount)
ShipTemplate:setBeam(int index, float arc, float direction, float range, float cycle_time, float damage)
Setup a beam weapon.
ShipTemplate:setBeamWeapon(int index, float arc, float direction, float range, float cycle_time, float damage)
Setup a beam weapon.
ShipTemplate:setBeamWeaponTurret(int index, float arc, float direction, float rotation_rate)
Setup a beam's turret.
ShipTemplate:setBeamTexture(int index, string texture)
Setup a beam weapon texture
ShipTemplate:setBeamWeaponEnergyPerFire(int index, float energy)
ShipTemplate:setBeamWeaponHeatPerFire(int index, float heat)
ShipTemplate:setTubes(int amount, float load_time)
Set the amount of missile tubes, limited to a maximum of 16.
ShipTemplate:setTubeLoadTime(int index, float load_time)
ShipTemplate:weaponTubeAllowMissle(int index, EMissileWeapons type)
ShipTemplate:weaponTubeDisallowMissle(int index, EMissileWeapons type)
ShipTemplate:setWeaponTubeExclusiveFor(int index, EMissileWeapons type)
ShipTemplate:setTubeDirection(int index, float direction)
ShipTemplate:setHull(float amount)
Set the amount of starting hull
ShipTemplate:setShields(std::vector<float> values)
Set the shield levels, amount of parameters defines the amount of shields. (Up to a maximum of 8 shields) Example: setShieldData(400) setShieldData(100, 80) setShieldData(100, 50, 50)
ShipTemplate:setSpeed(float impulse, float turn, float acceleration)
Set the impulse speed, rotation speed and impulse acceleration for this ship.
ShipTemplate:setCombatManeuver(float boost, float strafe)
Sets the combat maneuver power of this ship.
ShipTemplate:setWarpSpeed(float warp)
Set the warp speed for warp level 1 for this ship. Setting this will indicate that this ship has a warpdrive. (normal value is 1000)
ShipTemplate:setSharesEnergyWithDocked(bool enabled)
Set if this ship shares energy with docked ships. Example: template:setSharesEnergyWithDocked(false)
ShipTemplate:setJumpDrive(bool enabled)
Set if this ship has a jump drive. Example: template:setJumpDrive(true)
ShipTemplate:setJumpDriveRange(float min, float max)
ShipTemplate:setCloaking(bool enabled)
ShipTemplate:setWeaponStorage(EMissileWeapons weapon, int amount)
ShipTemplate:addRoom(sf::Vector2i position, sf::Vector2i size)
ShipTemplate:addRoomSystem(sf::Vector2i position, sf::Vector2i size, ESystem system)
ShipTemplate:addDoor(sf::Vector2i position, bool horizontal)
ShipTemplate:setRadarTrace(string trace)
ShipTemplate:copy(string new_name)
Return a new template with the given name, which is an exact copy of this template. Used to make easy variations of templates.
ShipTemplate:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
ShipTemplate:typeName()
Returns the class name of this object.
ShipTemplate:destroy()
Removes this object from the game.