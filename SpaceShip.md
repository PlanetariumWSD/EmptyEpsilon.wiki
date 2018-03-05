[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## SpaceShip
Subclass of: ShipTemplateBasedObject <br><br>
**SpaceShip:isFriendOrFoeIdentified()**<br>Description here:
**SpaceShip:isFullyScanned()**<br>Description here:
**SpaceShip:isFriendOrFoeIdentifiedBy(P<SpaceObject> other)**<br>Description here:
**SpaceShip:isFullyScannedBy(P<SpaceObject> other)**<br>Description here:
**SpaceShip:isFriendOrFoeIdentifiedByFaction(int faction_id)**<br>Description here:
**SpaceShip:isFullyScannedByFaction(int faction_id)**<br>Description here:
**SpaceShip:isDocked(P<SpaceObject> target)**<br>Description here:
**SpaceShip:getTarget()**<br>Description here:
**SpaceShip:getWeaponStorage(EMissileWeapons weapon)**<br>Description here:
**SpaceShip:getWeaponStorageMax(EMissileWeapons weapon)**<br>Description here:
**SpaceShip:setWeaponStorage(EMissileWeapons weapon, int amount)**<br>Description here:
**SpaceShip:setWeaponStorageMax(EMissileWeapons weapon, int amount)**<br>Description here:
**SpaceShip:getShieldsFrequency(void)**<br>Description here:
**SpaceShip:setShieldsFrequency(float freq)**<br>Description here:
**SpaceShip:getMaxEnergy()**<br>Description here:
**SpaceShip:setMaxEnergy(float amount)**<br>Description here:
**SpaceShip:getEnergy()**<br>Description here:
**SpaceShip:setEnergy(float amount)**<br>Description here:
**SpaceShip:getSystemHealth(ESystem system)**<br>Description here:
**SpaceShip:setSystemHealth(ESystem system, float health)**<br>Description here:
**SpaceShip:getSystemHeat(ESystem system)**<br>Description here:
**SpaceShip:setSystemHeat(ESystem system, float heat)**<br>Description here:
**SpaceShip:getSystemPower(ESystem system)**<br>Description here:
**SpaceShip:setSystemPower(ESystem system, float power)**<br>Description here:
**SpaceShip:getSystemCoolant(ESystem system)**<br>Description here:
**SpaceShip:setSystemCoolant(ESystem system, float coolant)**<br>Description here:
**SpaceShip:getImpulseMaxSpeed()**<br>Description here:
**SpaceShip:setImpulseMaxSpeed(float speed)**<br>Description here:
**SpaceShip:getRotationMaxSpeed()**<br>Description here:
**SpaceShip:setRotationMaxSpeed(float speed)**<br>Description here:
**SpaceShip:setCombatManeuver(float boost, float strafe)**<br>Description here:
**SpaceShip:hasJumpDrive()**<br>Description here:
**SpaceShip:setJumpDrive(bool has_jump)**<br>Description here:
**SpaceShip:setJumpDriveRange(float min, float max)**<br>Description here:
**SpaceShip:hasWarpDrive()**<br>Description here:
**SpaceShip:setWarpDrive(bool has_warp)**<br>Description here:
**SpaceShip:getBeamWeaponArc(int index)**<br>Description here:
**SpaceShip:getBeamWeaponDirection(int index)**<br>Description here:
**SpaceShip:getBeamWeaponRange(int index)**<br>Description here:
**SpaceShip:getBeamWeaponTurretArc(int index)**<br>Description here:
**SpaceShip:getBeamWeaponTurretDirection(int index)**<br>Description here:
**SpaceShip:getBeamWeaponCycleTime(int index)**<br>Description here:
**SpaceShip:getBeamWeaponDamage(int index)**<br>Description here:
**SpaceShip:getBeamWeaponEnergyPerFire(int index)**<br>Description here:
**SpaceShip:getBeamWeaponHeatPerFire(int index)**<br>Description here:
**SpaceShip:setBeamWeapon(int index, float arc, float direction, float range, float cycle_time, float damage)**<br>Description here:
**SpaceShip:setBeamWeaponTurret(int index, float arc, float direction, float rotation_rate)**<br>Description here:
**SpaceShip:setBeamWeaponTexture(int index, string texture)**<br>Description here:
**SpaceShip:setBeamWeaponEnergyPerFire(int index, float energy)**<br>Description here:
**SpaceShip:setBeamWeaponHeatPerFire(int index, float heat)**<br>Description here:
**SpaceShip:setWeaponTubeCount(int amount)**<br>Description here:
**SpaceShip:getWeaponTubeCount()**<br>Description here:
**SpaceShip:getWeaponTubeLoadType(int index)**<br>Description here:
**SpaceShip:weaponTubeAllowMissle(int index, EMissileWeapons type)**<br>Description here:
**SpaceShip:weaponTubeDisallowMissle(int index, EMissileWeapons type)**<br>Description here:
**SpaceShip:setWeaponTubeExclusiveFor(int index, EMissileWeapons type)**<br>Description here:
**SpaceShip:setWeaponTubeDirection(int index, float direction)**<br>Description here:
**SpaceShip:setRadarTrace(string trace)**<br>Description here:
Set the icon to be used for this ship on the radar. For example, ship:setRadarTrace("RadarBlip.png") will show a dot instead of an arrow for this ship. Note: Icon is only shown after scanning, before the ship is scanned it is always shown as an arrow.
**SpaceShip:addBroadcast(int threshold, string message)**<br>Description here: