[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## SpaceShip
Subclass of: ShipTemplateBasedObject <br><br>

**SpaceShip:isFriendOrFoeIdentified()**<br>Description here:<br><br>
**SpaceShip:isFullyScanned()**<br>Description here:<br><br>

**SpaceShip:isFriendOrFoeIdentifiedBy(P<SpaceObject> other)**<br>Description here:<br><br>

**SpaceShip:isFullyScannedBy(P<SpaceObject> other)**<br>Description here:<br><br>

**SpaceShip:isFriendOrFoeIdentifiedByFaction(int faction_id)**<br>Description here:<br><br>

**SpaceShip:isFullyScannedByFaction(int faction_id)**<br>Description here:<br><br>

**SpaceShip:isDocked(P<SpaceObject> target)**<br>Description here:<br><br>

**SpaceShip:getTarget()**<br>Description here:<br><br>

**SpaceShip:getWeaponStorage(EMissileWeapons weapon)**<br>Description here:<br><br>

**SpaceShip:getWeaponStorageMax(EMissileWeapons weapon)**<br>Description here:<br><br>

**SpaceShip:setWeaponStorage(EMissileWeapons weapon, int amount)**<br>Description here:<br><br>

**SpaceShip:setWeaponStorageMax(EMissileWeapons weapon, int amount)**<br>Description here:<br><br>

**SpaceShip:getShieldsFrequency(void)**<br>Description here:<br><br>

**SpaceShip:setShieldsFrequency(float freq)**<br>Description here:<br><br>

**SpaceShip:getMaxEnergy()**<br>Description here:<br><br>

**SpaceShip:setMaxEnergy(float amount)**<br>Description here:<br><br>

**SpaceShip:getEnergy()**<br>Description here:<br><br>

**SpaceShip:setEnergy(float amount)**<br>Description here:<br><br>

**SpaceShip:getSystemHealth(ESystem system)**<br>Description here:<br><br>

**SpaceShip:setSystemHealth(ESystem system, float health)**<br>Description here:<br><br>

**SpaceShip:getSystemHeat(ESystem system)**<br>Description here:<br><br>

**SpaceShip:setSystemHeat(ESystem system, float heat)**<br>Description here:<br><br>

**SpaceShip:getSystemPower(ESystem system)**<br>Description here:<br><br>

**SpaceShip:setSystemPower(ESystem system, float power)**<br>Description here:<br><br>

**SpaceShip:getSystemCoolant(ESystem system)**<br>Description here:<br><br>

**SpaceShip:setSystemCoolant(ESystem system, float coolant)**<br>Description here:<br><br>

**SpaceShip:getImpulseMaxSpeed()**<br>Description here:<br><br>

**SpaceShip:setImpulseMaxSpeed(float speed)**<br>Description here:<br><br>

**SpaceShip:getRotationMaxSpeed()**<br>Description here:<br><br>

**SpaceShip:setRotationMaxSpeed(float speed)**<br>Description here:<br><br>

**SpaceShip:setCombatManeuver(float boost, float strafe)**<br>Description here:<br><br>

**SpaceShip:hasJumpDrive()**<br>Description here:<br><br>

**SpaceShip:setJumpDrive(bool has_jump)**<br>Description here:<br><br>

**SpaceShip:setJumpDriveRange(float min, float max)**<br>Description here:<br><br>

**SpaceShip:hasWarpDrive()**<br>Description here:<br><br>

**SpaceShip:setWarpDrive(bool has_warp)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponArc(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponDirection(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponRange(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponTurretArc(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponTurretDirection(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponCycleTime(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponDamage(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponEnergyPerFire(int index)**<br>Description here:<br><br>

**SpaceShip:getBeamWeaponHeatPerFire(int index)**<br>Description here:<br><br>

**SpaceShip:setBeamWeapon(int index, float arc, float direction, float range, float cycle_time, float damage)**<br>Description here:<br><br>

**SpaceShip:setBeamWeaponTurret(int index, float arc, float direction, float rotation_rate)**<br>Description here:<br><br>

**SpaceShip:setBeamWeaponTexture(int index, string texture)**<br>Description here:<br><br>

**SpaceShip:setBeamWeaponEnergyPerFire(int index, float energy)**<br>Description here:<br><br>

**SpaceShip:setBeamWeaponHeatPerFire(int index, float heat)**<br>Description here:<br><br>

**SpaceShip:setWeaponTubeCount(int amount)**<br>Description here:<br><br>

**SpaceShip:getWeaponTubeCount()**<br>Description here:<br><br>

**SpaceShip:getWeaponTubeLoadType(int index)**<br>Description here:<br><br>

**SpaceShip:weaponTubeAllowMissle(int index, EMissileWeapons type)**<br>Description here:<br><br>

**SpaceShip:weaponTubeDisallowMissle(int index, EMissileWeapons type)**<br>Description here:<br><br>

**SpaceShip:setWeaponTubeExclusiveFor(int index, EMissileWeapons type)**<br>Description here:<br><br>

**SpaceShip:setWeaponTubeDirection(int index, float direction)**<br>Description here:<br><br>

**SpaceShip:setRadarTrace(string trace)**<br>Description here:
Set the icon to be used for this ship on the radar. For example, ship:setRadarTrace("RadarBlip.png") will show a dot instead of an arrow for this ship. Note: Icon is only shown after scanning, before the ship is scanned it is always shown as an arrow.<br><br>

**SpaceShip:addBroadcast(int threshold, string message)**<br>Description here:<br><br>
