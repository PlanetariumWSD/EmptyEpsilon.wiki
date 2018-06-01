[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Functions

**[addGMFunction(name, function)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/addGMFunction(),-removeGMFunction())** <br>
Add a function that can be called from the GM console. This can be used to create helper scripts for the GM. Or to give the GM console certain control over the scenario.<br><br>

**[removeGMFunction(name)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/addGMFunction(),-removeGMFunction())**<br>
 Remove a function from the GM console.<br><br>


**clearGMFunctions()**<br>
 Remove all the GM functions from the GM console.<br><br>


**getGMSelection()**<br>
 Returns a list of objects that the GM currently has selected.<br><br>


**setCommsMessage(message)**<br>
 Sets the message/reply shown to the comms officer. No known data.<br><br>


**addCommsReply(message, function)**<br>
 Add a reply option for communications. No Known data.<br><br>


**[require(string)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/require())**<br>
 Run the script with the given filename in the same context as the current running script.<br><br>


**[victory(Faction Name)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/victory())**<br>
 Called with a faction name as a parameter, sets a certain faction as victor and ends the game.<br><br>


**globalMessage(string)**<br> 
Show a global message on the **main screens** of all active player ships.<br><br>


**setBanner(string)**<br> 
Show a scrolling banner containing this text on the **cinematic** and **top down** views.<br><br>


**[getPlayerShip(index)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/getPlayerShip())**<br> 
Return the player's ship, use -1 to get the first active player ship.<br><br>


**getObjectsInRadius(x, y, radius)**<br>
 Return a list of all space objects at the x,y location within a certain radius.<br><br>


**getAllObjects()**<br>
 Return a list of all space objects. (Use with care, this could return a very long list which could slow down the game when called every update)<br><br>


**getScenarioVariation()**<br>
 Returns the currently used scenario variation.<br><br>


**setScenario(script_name, variation_name)**<br>
 Change the current scenario to a different one.<br><br>


**shutdownGame**<br>
Shutdown the game. Calling this function will close the game. Mainly usefull for a headless server setup.<br><br>


**getLongRangeRadarRange**<br>
Return the long range radar range, normally 30.000, but can be configured per game.<br><br>


**[playSoundFile](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/playSoundFile())**<br>
Play a sound file on the server. Will work with any file supported by SFML (.wav, .ogg, .flac) Note that the sound is only played on the server. Not on any of the clients.<br><br>


**[random](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/iRandom()-and-Random())**<br>
random(min_value, max_value) Generate a random number between the min and max value.<br><br>


**[irandom](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/iRandom()-and-Random())**<br>
random(min_value, max_value) Generate a random number between the min and max value.<br><br>


**destroyScript**<br>
Destroy this script instance. Note that the script will keep running till the end of the current script call.<br><br>