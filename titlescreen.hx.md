Script goes in yourMod/data/titlescreen.hx
## TitleState.hx
## Callbacks
### create()
Called on the state when it loads
### createPost()
Called after everything has been loaded
### update(elaped:Float)
Called every frame
### postUpdate(elaped:Float)
Called After Every Frame
### updatePost(elaped:Float)
Same as the one above, most likely kept so old mods dont break
### onPressEnter()
Called when you press enter after the intro texts
### onPressEnterPost()
Called After you press enter
### onUpdateCheck()
Called when the engines checking for an update
### onUpdateData(data:String)
Called when its checking for update data
### stepHit(curStep:Int)
Called every step
### beatHit(curBeat:Int)
Called every beat
### textShit(curBeat:Int)
Called when intro texts are called
### onSkipIntro()
When you skip intro texts
### onSkipIntroPost
Called after you skip intro texts