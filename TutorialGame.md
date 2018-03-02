[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## TutorialGame
The TutorialGame object is normally never created. And it only used to setup the special tutorial level. It contains functions to assist in explaining the game, but do not work outside of the tutorial.
TutorialGame:setPlayerShip(P<PlayerSpaceship> ship)
TutorialGame:switchViewToMainScreen()
TutorialGame:switchViewToTactical()
TutorialGame:switchViewToLongRange()
TutorialGame:switchViewToScreen(int n)
TutorialGame:showMessage(string message, bool show_next)
TutorialGame:setMessageToTopPosition()
TutorialGame:setMessageToBottomPosition()
TutorialGame:onNext(ScriptSimpleCallback callback)
TutorialGame:finish()
TutorialGame:isValid()
Check if this is still looking at a valid object. Returns false when the objects that this variable references is destroyed.
TutorialGame:typeName()
Returns the class name of this object.
TutorialGame:destroy()
Removes this object from the game.