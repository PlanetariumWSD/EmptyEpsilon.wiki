[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## PlayerSpaceship
Subclass of: SpaceShip<br><br>

**PlayerSpaceship:getWaypoint(int index)**<br>
Description Here:<br><br>

**PlayerSpaceship:getWaypointCount()**<br>
Description Here:<br><br>

**[PlayerSpaceship:getAlertLevel()](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/PlayerSpaceship:getAlertLevel())**<br>
Description Here:<br><br>

**PlayerSpaceship:setShieldsActive(bool active)**<br>
Description Here:<br><br>

**PlayerSpaceship:addToShipLog(string message, sf::Color color)**<br>
Description Here:<br><br>

**PlayerSpaceship:transferPlayersToShip(P<PlayerSpaceship> other_ship)**<br>
Description Here:<br><br>

**PlayerSpaceship:transferPlayersAtPositionToShip(ECrewPosition position, P<PlayerSpaceship> other_ship)**<br>
Description Here:<br><br>

**PlayerSpaceship:hasPlayerAtPosition(ECrewPosition position)**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsInactive()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsOpening()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsBeingHailed()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsBeingHailedByGM()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsFailed()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsBroken()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsClosed()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsChatOpen()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsChatOpenToGM()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsChatOpenToPlayer()**<br>
Description Here:<br><br>

**PlayerSpaceship:isCommsScriptOpen()**<br>
Description Here:<br><br>

**PlayerSpaceship:setEnergyLevel(float amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:setEnergyLevelMax(float amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:getEnergyLevel()**<br>
Description Here:<br><br>

**PlayerSpaceship:getEnergyLevelMax()**<br>
Description Here:<br><br>

**PlayerSpaceship:setScanProbeCount(int amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:getScanProbeCount()**<br>
Description Here:<br><br>

**PlayerSpaceship:setMaxScanProbeCount(int amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:getMaxScanProbeCount()**<br>
Description Here:<br><br>

**[PlayerSpaceship:addCustomButton()](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/PlayerSpaceship:addCustomButton())**<br>
Add a custom crew console button that runs a function.<br><br>

**PlayerSpaceship:addCustomInfo(ECrewPosition position, string name, string caption)**<br>
Description Here:<br><br>

**PlayerSpaceship:addCustomMessage(ECrewPosition position, string name, string caption)**<br>
Description Here:<br><br>

**PlayerSpaceship:addCustomMessageWithCallback(ECrewPosition position, string name, string caption, ScriptSimpleCallback callback)**<br>
Description Here:<br><br>

**PlayerSpaceship:removeCustom(string name)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandTargetRotation(float target)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandImpulse(float target)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandWarp(int8_t target)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandJump(float distance)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetTarget(P<SpaceObject> target)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandLoadTube(int8_t tubeNumber, EMissileWeapons missileType)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandUnloadTube(int8_t tubeNumber)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandFireTube(int8_t tubeNumber, float missile_target_angle)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetShields(bool enabled)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandMainScreenSetting(EMainScreenSetting mainScreen)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandMainScreenOverlay(EMainScreenOverlay mainScreen)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandScan(P<SpaceObject> object)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetSystemPowerRequest(ESystem system, float power_level)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetSystemCoolantRequest(ESystem system, float coolant_level)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandDock(P<SpaceObject> station)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandUndock()**<br>
Description Here:<br><br>

**PlayerSpaceship:commandAbortDock()**<br>
Description Here:<br><br>

**PlayerSpaceship:commandOpenTextComm(P<SpaceObject> obj)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandCloseTextComm()**<br>
Description Here:<br><br>

**PlayerSpaceship:commandAnswerCommHail(bool awnser)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSendComm(uint8_t index)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSendCommPlayer(string message)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetAutoRepair(bool enabled)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetBeamFrequency(int32_t frequency)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetBeamSystemTarget(ESystem system)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetShieldFrequency(int32_t frequency)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandAddWaypoint(sf::Vector2f position)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandRemoveWaypoint(int32_t index)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandMoveWaypoint(int32_t index, sf::Vector2f position)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandActivateSelfDestruct()**<br>
Description Here:<br><br>

**PlayerSpaceship:commandCancelSelfDestruct()**<br>
Description Here:<br><br>

**PlayerSpaceship:commandConfirmDestructCode(int8_t index, uint32_t code)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandCombatManeuverBoost(float amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetScienceLink(int32_t id)**<br>
Description Here:<br><br>

**PlayerSpaceship:commandSetAlertLevel(EAlertLevel level)**<br>
Description Here:<br><br>

**PlayerSpaceship:getRepairCrewCount()**<br>
Description Here:<br><br>

**PlayerSpaceship:setRepairCrewCount(int amount)**<br>
Description Here:<br><br>

**PlayerSpaceship:setAutoCoolant(bool active)**<br>
Description Here:<br><br>

**PlayerSpaceship:setControlCode(string code)**<br>
Description Here:<br><br>