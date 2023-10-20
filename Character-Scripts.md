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
Called when an animation is played\n
AnimName - Animation name\n
Force - If the animation is forced\n
Reversed - Whether the animation plays in reverse\n
Frame - Specific frame the animation starts on\n
# Variables
## curCharacter - current character used ("bf", "pico", etc)
## character - Character itself