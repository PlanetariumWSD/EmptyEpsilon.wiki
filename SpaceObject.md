[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)

## SpaceObject

The SpaceObject is the base for every object which can be seen in space. General properties can read and set for each object. Each object has a position, rotation and collision shape.<br><br><br>



**SpaceObject:setPosition(sf::Vector2f v)**<br>
Description here:Set the position of this object in 2D space, in meters<br><br>

**SpaceObject:setRotation(float angle)**<br>
Description here:Sets the absolute rotation of this object. In degrees.<br><br>


**SpaceObject:getPosition()**<br>
Description here:Gets the position of this object, returns x, y Example: local x, y = obj:getPosition()<br><br>


**SpaceObject:getRotation()**<br>
Description here:Gets the rotation of this object. In degrees. 0 degrees is pointing to the right of the world. So this does not match the heading of a ship. The value returned here can also go below 0 degrees or higher then 360 degrees, there is no limiting on the rotation.<br><br>


**SpaceObject:getHeading()**<br>
Description here:Get the heading of this object, in the range of 0 to 360. The heading is 90 degrees off from the rotation.<br><br>


**SpaceObject:setHeading(float heading)**<br>
Description here:<br><br>


**SpaceObject:getVelocity()**<br>
Description here:Gets the velocity of the object, in 2D space, in meters/second<br><br>


**SpaceObject:getAngularVelocity()**<br>
Description here: Gets the rotational velocity of the object, in degree/second<br><br>


**SpaceObject:setFaction(string faction_name)**<br>
Description here: Sets the faction to which this object belongs. Requires a string as input. <br><br>


**SpaceObject:getFaction()**<br>
Gets the faction name to which this object belongs.<br><br>


**SpaceObject:setFactionId(unsigned int faction_id)**<br>
Sets the faction to which this object belongs. Requires a index in the faction list.<br><br>


**SpaceObject:getFactionId()**<br>
Gets the index in the faction list from this object. Can be used in combination with setFactionId to make sure two objects have the same faction. Example: other:setFactionId(obj:getFactionId())<br><br>


**SpaceObject:setCommsScript(string script_name)**<br>
Description Here: <br><br>


**SpaceObject:setCommsFunction(ScriptSimpleCallback callback)**<br>
Description Here: <br><br>


**SpaceObject:isEnemy(P<SpaceObject> obj)**<br>
Description Here: <br><br>


**SpaceObject:isFriendly(P<SpaceObject> obj)**<br>
Description Here: <br><br>


**SpaceObject:setCallSign(string new_callsign)**<br>
Set a custom callsign for this object. Objects get assigned random callsigns at creation, but you can overrule this from scenario scripts.<br><br>


**SpaceObject:getCallSign()**<br>
Description Here: <br><br>


**SpaceObject:areEnemiesInRange(float range)**<br>
Description Here: <br><br>


**SpaceObject:getObjectsInRange(float range)**<br>
Description Here: <br><br>


**SpaceObject:setReputationPoints(float amount)**<br>
Sets the reputation to a value.<br><br>


**SpaceObject:getReputationPoints()**<br>
Return the current amount of reputation points.<br><br>


**SpaceObject:takeReputationPoints(float amount)**<br>
Take a certain amount of reputation points, returns true when there are enough points to take. Returns false when there are not enough points and does not lower the points.<br><br>


**SpaceObject:addReputationPoints(float amount)**<br>
Add a certain amount of reputation points.<br><br>


**SpaceObject:getSectorName()**<br>
Get the name of the sector this object is in (A4 for example)<br><br>


**SpaceObject:openCommsTo(P<PlayerSpaceship> target)**<br>
Hail a player ship from this object. The ship will get a notification and can accept or deny the hail. Warning/ToFix: If the player refuses the hail, no feedback is given to the script in any way. Return true when the hail is enabled with succes. Returns false when the target player cannot be hailed right now (because it's already communicating with something else)<br><br>


**SpaceObject:sendCommsMessage(P<PlayerSpaceship> target, string message)**<br>
Hail a player ship from this object. The ship will get a notification and can accept or deny the hail. Warning/ToFix: If the player refuses the hail, no feedback is given to the script in any way. Return true when the hail is enabled with succes. Returns false when the target player cannot be hailed right now (because it's already communicating with something else) This function will display the message given as parameter when the hail is answered.<br><br>


**SpaceObject:takeDamage(float damage_amount, DamageInfo info)**<br>
Let this object take damage, the DamageInfo parameter can be empty, or a string which indicates if it's energy, kinetic or emp damage.<br><br>


**SpaceObject:setDescription(string description)**<br>
Set the description of this object. The description is visible on the Science station.<br><br>


**SpaceObject:setDescriptionForScanState(EScannedState state, string description)**<br>
Description Here: <br><br>


**SpaceObject:getDescription(getScannedStateFor(obj)**<br>
Description Here: <br><br>


**SpaceObject:setDescriptions(string unscanned_description, string scanned_description)**<br>
Sets the description of this object in scanned and unscanned states. First parameter is the description in unscanned state, while the 2nd parameter is in scanned state.<br><br>


**SpaceObject:setRadarSignatureInfo(float grav, float elec, float bio)**<br>
Set the radar signature of this object. Objects' signatures create noise on the Science station's raw radar signal ring.<br><br>


**SpaceObject:getRadarSignatureGravity()**<br>
Description Here: <br><br>


**SpaceObject:getRadarSignatureElectrical()**<br>
Description Here: <br><br>


**SpaceObject:getRadarSignatureBiological()**<br>
Description Here: <br><br>


**SpaceObject:scanningComplexity(P<SpaceObject> target)**<br>
Get the scanning complexity of this object (amount of bars in the minigame)<br><br>


**SpaceObject:scanningChannelDepth(P<SpaceObject> target)**<br>
Get the scanning depth of this object (number of minigames to complete)<br><br>


**SpaceObject:setScanningParameters(int complexity, int depth)**<br>
Set the scanning complexity and depth for this object.<br><br>


**SpaceObject:isScanned()**<br>
[DEPRICATED] Check if this object is scanned already.<br><br>


**SpaceObject:isScannedBy(P<SpaceObject> obj)**<br>
Check if this object is scanned by the faction of another object<br><br>


**SpaceObject:isScannedByFaction(string faction)**<br>
Check if this object is scanned by another faction<br><br>


**SpaceObject:setScanned(bool scanned)**<br>
Set if this object is scanned or not by every faction.<br><br>


**SpaceObject:setScannedByFaction(string faction_name, bool scanned)**<br>
Set if this object is scanned or not by a particular faction.<br><br>


**SpaceObject:isValid()**<br>
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.<br><br>


**SpaceObject:typeName()**<br>
Returns the class name of this object.<br><br>


**SpaceObject:destroy()**<br>
Removes this object from the game.<br><br>

