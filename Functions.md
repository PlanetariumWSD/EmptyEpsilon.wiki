[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Functions

**addGMFunction** <br>
addGMFunction(name, function) <br>
Add a function that can be called from the GM console. This can be used to create helper scripts for the GM. Or to give the GM console certain control over the scenario.
removeGMFunction
removeGMFunction(name) Remove a function from the GM console
clearGMFunctions
clearGMFunctions() Remove all the GM functions from the GM console.
getGMSelection
getGMSelection() Returns an list of objects that the GM currently has selected.
setCommsMessage
setCommsMessage(message) Sets the message/reply shown to the comms officer.
addCommsReply
addCommsReply(message, function) Add an reply option for communications.
require
require(filename) Run the script with the given filename in the same context as the current running script.
victory
victory(string) Called with a faction name as parameter, sets a certain faction as victor and ends the game.
globalMessage
globalMessage(string) Show a global message on the main screens of all active player ships.
setBanner
setBanner(string) Show a scrolling banner containing this text on the cinematic and top down views.
getPlayerShip
getPlayerShip(index) Return the player's ship, use -1 to get the first active player ship.
getObjectsInRadius
getObjectsInRadius(x, y, radius) Return a list of all space objects at the x,y location within a certain radius.
getAllObjects
getAllObjects() Return a list of all space objects. (Use with care, this could return a very long list which could slow down the game when called every update)
getScenarioVariation
getScenarioVariation() Returns the currently used scenario variation.
setScenario
setScenario(script_name, variation_name) Change the current scenario to a different one.
shutdownGame
Shutdown the game. Calling this function will close the game. Mainly usefull for a headless server setup.
getLongRangeRadarRange
Return the long range radar range, normally 30.000, but can be configured per game.
playSoundFile
Play a sound file on the server. Will work with any file supported by SFML (.wav, .ogg, .flac) Note that the sound is only played on the server. Not on any of the clients.
random
random(min_value, max_value) Generate a random number between the min and max value.
irandom
random(min_value, max_value) Generate a random number between the min and max value.
destroyScript
Destroy this script instance. Note that the script will keep running till the end of the current script call.