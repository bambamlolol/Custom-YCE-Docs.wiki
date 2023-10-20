script goes in yourMod/ui/MainMenuState.hx

## Callbacks
### onStoryMode()
When StoryMode button is loaded
### onFreeplay()
When Freeplay button is loaded
### onMods()
When Mods button is loaded
### onMedals()
When Medals button is loaded (and only executes when the mod supports medals)
### onDonate()
When Donate button is loaded
### onCredits()
When Credits button is loaded
### onOptions()
When Options button is loaded
### onToolbox()
When ToolBox button is loaded (and only work if developer mode is on)

### HOW TO ADD NEW BUTTONS
Theres 2 ways to do this
### Scripted Method
This methods probably the easiest, as it only requires a script
`optionShit.add('button name', function() {
	//your function here
}, Paths.getSparrowAtlas('image_file_and_xml'), 'button name unselected', 'button name selected');`

### Json Method
This one requires a json (obviously) so im gonna put a basic one here
(This goes in modFolder/data/mainMenu.json)
`{
    "alignment": "center",
    "bgScroll": true,
    "flickerColor": "#FD719B",
    "autoPos": true,
    "defaultBehaviour": true,
    "autoCamPos": true,
    "options": [
        {
            "name": "Story Mode",
            "image": "FNF_main_menu_assets",
            "staticAnim": "story mode basic",
            "selectedAnim": "story mode white",
            "instant": false,
            "callback": "onStoryMode",
            "devModeOnly": false
        },
        {
            "name": "CustomButton",
            "image": "custom_image_and_xml",
            "staticAnim": "custom basic",
            "selectedAnim": "custom white",
            "instant": false,
            "callback": "scriptCallback",
            "devModeOnly": false
        }
    ]
}`
Now ill go over what each thing in the json means later but for now, to have your custom button work you need to make a script in "yourMod/ui
/MainMenuState.hx" and put this in there:

`function scriptCallback() {
//button code here
}`