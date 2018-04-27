[\PlayerSpaceship](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/PlayerSpaceship)
##
**PlayerSpaceship():getAlertLevel()**

**DESCRIPTION:** <br>
Returns the alert level of a player spaceship. Cpuships do not have an alert level. The returned values are strings, specifically the strings are "Normal", "YELLOW ALERT", and "RED ALERT

**PARAMETERS:** <br>
None

**EXAMPLE SCRIPT:**
backup = CpuShip():setShipTemplate("Fighter"):setFaction("Human Navy"):orderIdle() <br>
player = PlayerSpaceship():setShipTemplate("Stalker R7"):setFaction("Human Navy") <br>
if player:getAlertLevel() == "RED ALERT" then <br>
     backup:orderDefendTarget(player) <br>
end