[\Functions](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Functions)

**playSoundFile("FileName")**

**Description:**
<br>Able to play a sound file(.wav, .ogg, .flac) out of the server. File has to be in the resource folder. Has to include full name including the extension name. The example code will play the audio file once to completion. 

**Parameters:**
<br>#1: FileName -> what file you want to play.
<br>"string" -> "StarWarsKlaxon.ogg"

**Example Script:**
<br>function init()

	player = PlayerSpaceship():setTemplate("Atlantis"):setFaction("Human Navy")

	player:addCustomButton("Relay","Red Button" ,"Red Alert",function()
	           playSoundFile("SW-RedAlertAlarm.ogg")
	end)
end
