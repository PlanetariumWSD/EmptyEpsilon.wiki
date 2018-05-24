[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ShipTemplate

ShipTemplates are created when EmptyEpsilon is started, and are used to fill the ship starting statistics, and other information.<br><br><br>



**ShipTemplate:setName(string name)**<br>
-Use this to choose a name for a spaceship.<br>
Parameters:<br>
#1) string name -> the name of the spaceship, enclosed in quotations, as shown in the example.  <br>
<u>-Example:</u> template:setName(“Millenium Falcon”)
<br><br>


**ShipTemplate:setClass(string class_name, string sub_class_name)**<br>
-Set the class name, and subclass name for the ship. Used to divide ships into different classes.<br>
Paramaters:<br>
#1) string class_name -> the name of the ship class that this particular ship belongs to.<br>
#2) string sub_class_name -> the name of the SUB class that this particular ship belongs to.<br>
<u>-Example:</u> template:setClass(“Corvette”, “Destroyer”)
<br><br>


**ShipTemplate:setDescription(string description)**<br>
-Describes information about a spaceship, like a bio. This information can be viewed in the DATABASE, which is in the SCIENCE division.<br>
Parameters:<br>
#1) string description -> The description of a ship. Can be however long you want.<br>
<u>-Example:</u> template:setDescription("This is a very small, but fast spaceship.")<br><br> 


**ShipTemplate:setType(TemplateType type)**<br>
-Set what type of object the item is, such as a player spaceship, or a station.<br>
Parameters:<br>
#1) TemplateType type -> the type of object. This includes AI ships, player ships, and stations.<br>
<u>-Example:</u>template:setType("playership")<br><br>


**ShipTemplate:setDefaultAI(string default_ai_name)**<br>
-Set the default AI behaviour. Empty Epsilon has 3 types of AI coded into the game right now: "default", "fighter", and "missilevolley"<br>
Parameters:<br>
#1) string default_ai_name -> the name of the AI type, enclosed in quotations.<br>
<u>-Example:</u> template:setDefaultAI('fighter')<br><br>


**ShipTemplate:setModel(string model_name)**<br>
-Set the 3D model to be used for this template. The model corresponds with the data set in the model_data.lua file.<br>
Parameters:<br>
#1) string model_name -> the file name of the template you want to use for the ship.<br>
<u>-Example:</u> template:setModel(“battleship_destroyer_1_upgraded”)
<br><br>


**ShipTemplate:setDockClasses(std::vector<string> classes)**<br>
-The parameters determine which ship classes are allowed to dock at certain places. These places typically include support and freighter ships.<br>
<u>-Example:</u> template:setDockClasses(“Starfighter”, “Frigate”)
<br><br>


**ShipTemplate:setEnergyStorage(float energy_amount)**<br>
-Set the amount of energy available for this ship. Note that only player ships use energy. So setting this for anything else is useless.<br>
Paramaters:<br>
#1) float energy_amount -> the amount of energy available for a ship. Can be a whole or decimal number.<br>
<u>-Example:</u> template:setEnergyStorage(400)<br><br>


**ShipTemplate:setRepairCrewCount(int amount)**<br>
-Set the number of crew members available for a ship.<br>
Paramaters:<br>
#1) int amount -> the number of crew members.<br>
<u>-Example:</u> template:setRepairCrewAmount(2) <br><br>


**ShipTemplate:setBeam(int index, float arc, float direction, float range, float cycle_time, float damage)**<br>
Setup a beam weapon and it's stats for a ship. Variables for index, arc, direction, range, cycle time, and damage are all needed.<br>
Paramaters:<br>
#1) int index -> the beam number. Remember, the first beam is represented by "0" in programming.<br>
#2) float arc -> the arc length that a beam is activated in.<br>
#3) float direction -> how long the beam can reach. Think of this like the radius of a circle.<br>
#4) float range -> <br>
#5) float cycle_time -> <br>
#6) float damage - > how much damage this beam weapon does.<br>
<u>-Example:</u> template:setBeam(0, 30, 0, 700.0, 4.0, 2)<br><br>


**ShipTemplate:setBeamWeapon(int index, float arc, float direction, float range, float cycle_time, float damage)**<br>
Does the same thing as "ShipTemplate:setBeam". See above ^<br><br>


**ShipTemplate:setBeamWeaponTurret(int index, float arc, float direction, float rotation_rate)**<br>
Setup a beam's turret.<br><br>


**ShipTemplate:setBeamTexture(int index, string texture)**<br>
Setup a beam weapon texture.<br><br>


**ShipTemplate:setBeamWeaponEnergyPerFire(int index, float energy)**<br>
Description Here: <br><br>


**ShipTemplate:setBeamWeaponHeatPerFire(int index, float heat)**<br>
Description Here: <br><br>


**ShipTemplate:setTubes(int amount, float load_time)**<br>
Set the amount of missile tubes, limited to a maximum of 16.<br>
Parameters:<br>
#1) int amount -> the number of missile tubes on this ship.<br>
#2) float load_time -> how long it takes for a weapon to load in these tubes.<br>
<u>-Example:</u> template:setTubes(16)<br><br>


**ShipTemplate:setTubeLoadTime(int index, float load_time)**<br>
Set how long it takes for a new weapon to load. Index indicates the tube number, load_time is the actual time. <br>
Parameters:<br>
#1) int index -> specifies what tube is being modified.<br>
#2) float load_time - > how long it takes for a weapon to load in this tube.<br><br>


**ShipTemplate:weaponTubeAllowMissle(int index, EMissileWeapons type)**<br>
Allow a specific type of weapon in a specific number tube. Index indicates the tube number. <br>
Parameters:<br>
<u>-Example:</u> template:weaponTubeAllowMissle(0, "HVLI") <br><br>


**ShipTemplate:weaponTubeDisallowMissle(int index, EMissileWeapons type)**<br>
Disallow a specific type of weapon in a specific number tube. Index indicates the tube number.<br>
<u>-Example:</u> template:weaponTubeDisallowMissle(1, "HVLI") <br><br>


**ShipTemplate:setWeaponTubeExclusiveFor(int index, EMissileWeapons type)**<br>
Specify which tubes can hold which weapons. Only the weapon listed will be allowed to be loaded in that specific tube. <br>
<u>-Example:</u> template:setWeaponExclusiveFor(0, "HVLI") <br><br>


**ShipTemplate:setTubeDirection(int index, float direction)**<br>
Description Here: <br><br>


**ShipTemplate:setHull(float amount)**<br>
Set the amount of starting hull<br><br>


**ShipTemplate:setShields(std::vector<float> values)**<br>
Set the shield levels, amount of parameters defines the amount of shields. (Up to a maximum of 8 shields)<br>
<u>-Example:</u> setShieldData(400) setShieldData(100, 80) setShieldData(100, 50, 50)<br><br>


**ShipTemplate:setSpeed(float impulse, float turn, float acceleration)**<br>
Set the impulse speed, rotation speed and impulse acceleration for this ship.<br><br>


**ShipTemplate:setCombatManeuver(float boost, float strafe)**<br>
Sets the combat maneuver power of this ship.<br><br>


**ShipTemplate:setWarpSpeed(float warp)**<br>
Set the warp speed for warp level 1 for this ship. Setting this will indicate that this ship has a warpdrive. (normal value is 1000)<br>
<u>-Example:</u> template:setWarpSpeed(1000)<br><br>


**ShipTemplate:setSharesEnergyWithDocked(bool enabled)**<br>
Set if this ship shares energy with docked ships.<br>
<u>-Example:</u> template:setSharesEnergyWithDocked(false)<br><br>


**ShipTemplate:setJumpDrive(bool enabled)**<br>
Set if this ship has a jump drive.<br>
<u>Example:</u> template:setJumpDrive(true)<br><br>


**ShipTemplate:setJumpDriveRange(float min, float max)**<br>
Set the minimum AND maximum distances that a ship can travel using warp drive. <br>
<u>-Example:</u> template:setJumpDriveRange(10.0,50.0)<br><br>


**ShipTemplate:setCloaking(bool enabled)**<br>
Set if this ship has cloaking abilities. Set to true if it does, set to false if it doesn't. <br>
<u>-Example:</u> template:setCloaking(true)<br><br>


**ShipTemplate:setWeaponStorage(MissileWeapons weapon, int amount)**<br>
-Give a spaceship a certain number of a certain weapon. Call this function multiple times per ship to add different types of weapons.<br>
-MissleWeapons weapon: Type of weapon<br>
-int amount: How many of that weapon <br>
<u>-Example:</u> template:setWeaponStorage(“HVLI”, 12)
<br><br>


**ShipTemplate:addRoom(sf::Vector2i position, sf::Vector2i size)**<br>
Description Here: <br><br>


**ShipTemplate:addRoomSystem(sf::Vector2i position, sf::Vector2i size, ESystem system)**<br>
Description Here: <br><br>


**ShipTemplate:addDoor(sf::Vector2i position, bool horizontal)**<br>
Description Here: <br><br>


**ShipTemplate:setRadarTrace(string trace)**<br>
Description Here: <br><br>


**ShipTemplate:copy(string new_name)**<br>
Return a new template with the given name, which is an exact copy of this template. Used to make easy variations of templates.<br><br>


**ShipTemplate:isValid()**<br>
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.<br><br>


**ShipTemplate:typeName()**<br>
Returns the class name of this object.<br><br>


**ShipTemplate:destroy()**<br>
Removes this object from the game.<br><br>