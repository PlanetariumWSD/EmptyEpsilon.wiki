[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## CpuShip
CpuShips are AI controlled ships. They can get different orders. <br> Example: CpuShip():setTemplate("Fighter"):setPosition(random(-10000, 10000), random(0, 3000)):setFaction("Human Navy"):orderRoaming():setScanned(true)
Subclass of: SpaceShip
**CpuShip:setAI(string new_ai)**
Switch the AI to a different type. AI can be set per ship, or left per default which will be taken from the shipTemplate then.
**CpuShip:orderIdle()**
Order this ship to stand still and do nothing.
**CpuShip:orderRoaming()**
Order this ship to roam around the world and attack targets
**CpuShip:orderStandGround()**
Order this ship to stand still, but still target and try to hit nearby enemies
**CpuShip:orderDefendLocation(sf::Vector2f position)**
Order this ship to defend a specific location. It will attack enemies near this target.
**CpuShip:orderDefendTarget(P<SpaceObject> object)**
Order this ship to defend a specific object. It will attack enemies near this object.
**CpuShip:orderFlyFormation(P<SpaceObject> object, sf::Vector2f offset)**
Order this ship to fly in formation with another ship. It will attack nearby enemies.
**CpuShip:orderFlyTowards(sf::Vector2f target)**
Order this ship to fly to a location, attacking everything alogn the way.
CpuShip:orderFlyTowardsBlind(sf::Vector2f target)
Order this ship to fly to a location, without attacking anything
CpuShip:orderAttack(P<SpaceObject> object)
Order this ship to attack a specific target. If the target is destroyed it will fall back to roaming orders.
CpuShip:orderDock(P<SpaceObject> object)
Order this ship to dock at a specific object (station or otherwise)