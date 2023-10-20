Script usually goes in your character folder (mod/characters/bf/character.hx)
# Functions
## healthIcon(h:HealthIcon)
Calls this function when the health icons loaded
## create()
Called when the script first starts
## draw()
Called whenever a "draw" is called in Character.hx
## drawPost()
Called after a "draw" is called in Character.hx
## getColors()
Self explanitory
## update()
called every frame
## dance()
Called whenever the character dances (aka plays idle anim)
## onAnim(AnimName, Force, Reversed, Frame)
Called when an animation is played
* AnimName - Animation name
* Force - If the animation is forced
* Reversed - Whether the animation plays in reverse
* Frame - Specific frame the animation starts on
# Variables
## curCharacter - current character used ("bf", "pico", etc)
## character - Character itself