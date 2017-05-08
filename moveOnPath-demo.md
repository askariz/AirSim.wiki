I added a moveOnPath command to DroneShell which calls the DroneControlBase::moveOnPath method.  So to demonstrate this I downloaded the [Modular Neighborhood pack](https://www.unrealengine.com/marketplace/modular-neighborhood-pack) from Unreal marketplace, and set the player start position to the following location:

`x=310.0 cm, y=11200.0 cm, z=235.0 cm`

Then I arm the drone and takeoff, then I executed this command:

`Moveonpath -path 0,-256,-2,126,-256,-2,126,0,-2,-5,0,-2 -velocity 10 -lookahead 10`

Here's the result, see [demo video](https://youtu.be/9CkHgC0a2Xs):

[![Watch the video](images/moveOnPath.jpg)](https://youtu.be/9CkHgC0a2Xs)


