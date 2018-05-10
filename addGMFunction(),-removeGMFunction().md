[\Functions](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Functions)

**addGMFunction(name, function)**
**,  removeGMFunction(name)**

**Description:**<br>
Adds a button to the Game Master's console that runs a function. Has to be in the init function.
<br>

**Parameters:**<br>
#1: name -> what words on the button will appear. Has to be unique<br>
"string" -> The Name of the button.<br>

#2: function -> what you want the button to do.<br>
function<br>

**Example Script**<br>
function init()<br>
addGMFunction("Spawn Enemy", function()<br>
        ship = CpuShip():setTemplate(Atlantis):setFaction(Kraylor)<br>
end)<br>
end<br><br>


**removeGMFunction(name)**<br>

**Description:**<br>
Removes a button from the GM's console. Function name is case sensitive!<br><br>

**Parameters:**<br>
#1: name -> The name of the button you want to remove. Has to be exactly like the name of the button.<br>
"string"<br><br>

**Example Script:**<br>
function init()<br>
removeGMFunction("Spawn Enemy")<br>
end<br>



