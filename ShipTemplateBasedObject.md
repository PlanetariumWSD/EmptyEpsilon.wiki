[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ShipTemplateBasedObject
Subclass of: SpaceObject<br><br><br>



**ShipTemplateBasedObject:setTemplate(string template_name)**<br>
Set the ship template to be used for this station. Stations use ship-templates to define hull/shields/looks<br><br>


**ShipTemplateBasedObject:setShipTemplate(string template_name)**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:setTypeName(string type_name)**<br>
Set the class name of this object. Normally the class name is copied from the template name (Ex "Cruiser") but you can override it with this function.<br><br>


**ShipTemplateBasedObject:getTypeName()**<br>
Description Here: <br><br>


**ShipTemplateBasedObject:getHull()**<br>
Get the current amount of hull<br><br>


**ShipTemplateBasedObject:getHullMax()**<br>
Get the maximum hull value<br><br>


**ShipTemplateBasedObject:setHull(float amount)**<br>
Set the current hull value, note that setting this to 0 does not destroy the station.<br><br>


**ShipTemplateBasedObject:setHullMax(float amount)**<br>
Set the maximum amount of hull for this station. Stations never repair hull damage, so this only effects the percentage displays.<br><br>


**ShipTemplateBasedObject:setCanBeDestroyed(bool enabled)**<br>
Set if the object can be destroyed or not. true or false<br><br>


**ShipTemplateBasedObject:getCanBeDestroyed()**<br>
Get if the object can be destroyed or not. true or false<br><br>


**ShipTemplateBasedObject:getShieldLevel(int index)**<br>
Get the current shield level, stations only have a single shield, unlike ships that have a front&back shield<br><br>


**ShipTemplateBasedObject:getShieldCount()**<br>
Get the amount of shields fit on this object.<br><br>


**ShipTemplateBasedObject:getShieldMax(int index)**<br>
Get the maxium shield level.<br><br>


**ShipTemplateBasedObject:setShields(std::vector<float> amounts)**<br>
Set the current amount of shields.<br><br>


**ShipTemplateBasedObject:setShieldsMax(std::vector<float> amounts)**<br>
Set the maximum shield level. Note that this does low the current shield level when the max becomes lower, but it does not increase the shield level. A seperate call to setShield is needed for that.<br><br>


**ShipTemplateBasedObject:setRadarTrace(string trace)**<br>
Set the icon to be used for this station on the radar. For example, station:setRadarTrace("RadarArrow.png") will show an arrow instead of a dot for this station.<br><br>


**ShipTemplateBasedObject:getShieldsActive()**<br>
Are the shields online or not. Currently always returns true except for player ships, as only players can turn off shields.<br><br>


**ShipTemplateBasedObject:getSharesEnergyWithDocked()**<br>
Description Here: <br><br>


**ShipTemplateBasedObject:setSharesEnergyWithDocked(bool enabled)**<br>
Description Here: <br><br>


**ShipTemplateBasedObject:getRepairDocked()**<br>
Description Here: <br><br>


**ShipTemplateBasedObject:setRepairDocked(bool enabled)**<br>
Description Here: <br><br>


**ShipTemplateBasedObject:getFrontShield()**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:getFrontShieldMax()**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:setFrontShield(float amount)**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:setFrontShieldMax(float amount)**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:getRearShield()**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:getRearShieldMax()**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:setRearShield(float amount)**<br>
[Depricated]<br><br>


**ShipTemplateBasedObject:setRearShieldMax(float amount)**<br>
[Depricated]<br><br>

