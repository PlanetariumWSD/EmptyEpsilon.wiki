[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## ShipTemplateBasedObject
Subclass of: SpaceObject
ShipTemplateBasedObject:setTemplate(string template_name)
Set the ship template to be used for this station. Stations use ship-templates to define hull/shields/looks
ShipTemplateBasedObject:setShipTemplate(string template_name)
[Depricated]
ShipTemplateBasedObject:setTypeName(string type_name)
Set the class name of this object. Normally the class name is copied from the template name (Ex "Cruiser") but you can override it with this function.
ShipTemplateBasedObject:getTypeName()
ShipTemplateBasedObject:getHull()
Get the current amount of hull
ShipTemplateBasedObject:getHullMax()
Get the maximum hull value
ShipTemplateBasedObject:setHull(float amount)
Set the current hull value, note that setting this to 0 does not destroy the station.
ShipTemplateBasedObject:setHullMax(float amount)
Set the maximum amount of hull for this station. Stations never repair hull damage, so this only effects the percentage displays
ShipTemplateBasedObject:setCanBeDestroyed(bool enabled)
Set if the object can be destroyed or not. true or false
ShipTemplateBasedObject:getCanBeDestroyed()
Get if the object can be destroyed or not. true or false
ShipTemplateBasedObject:getShieldLevel(int index)
Get the current shield level, stations only have a single shield, unlike ships that have a front&back shield
ShipTemplateBasedObject:getShieldCount()
Get the amount of shields fit on this object.
ShipTemplateBasedObject:getShieldMax(int index)
Get the maxium shield level.
ShipTemplateBasedObject:setShields(std::vector<float> amounts)
Set the current amount of shields.
ShipTemplateBasedObject:setShieldsMax(std::vector<float> amounts)
Set the maximum shield level. Note that this does low the current shield level when the max becomes lower, but it does not increase the shield level. A seperate call to setShield is needed for that.
ShipTemplateBasedObject:setRadarTrace(string trace)
Set the icon to be used for this station on the radar. For example, station:setRadarTrace("RadarArrow.png") will show an arrow instead of a dot for this station.
ShipTemplateBasedObject:getShieldsActive()
Are the shields online or not. Currently always returns true except for player ships, as only players can turn off shields.
ShipTemplateBasedObject:getSharesEnergyWithDocked()
ShipTemplateBasedObject:setSharesEnergyWithDocked(bool enabled)
ShipTemplateBasedObject:getRepairDocked()
ShipTemplateBasedObject:setRepairDocked(bool enabled)
ShipTemplateBasedObject:getFrontShield()
[Depricated]
ShipTemplateBasedObject:getFrontShieldMax()
[Depricated]
ShipTemplateBasedObject:setFrontShield(float amount)
[Depricated]
ShipTemplateBasedObject:setFrontShieldMax(float amount)
[Depricated]
ShipTemplateBasedObject:getRearShield()
[Depricated]
ShipTemplateBasedObject:getRearShieldMax()
[Depricated]
ShipTemplateBasedObject:setRearShield(float amount)
[Depricated]
ShipTemplateBasedObject:setRearShieldMax(float amount)
[Depricated]