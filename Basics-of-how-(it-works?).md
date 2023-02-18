So, if you're just here to fuck around with shapes, this is the main thing to start with:

The `DrawingParameters.cs` file is largely where you'll be spending your time, it's split into 3 main sections:

## Declaration
This area is where you should probably declare the objects you'll be using. You can declare them in the other sections, but for static-like objects, you'll want them here. Technically, you can also declare these objects anywhere in the file, but that's messy.

## Setup
This function is called once when the program is loaded. This sets the scene for your objects and shows their default positioning.

## Frame
This is called on a loop. As of 18/2/23, there's no implemented way to control how many times `Frame` is called per second, but gonna work something out eventually (very much open to suggestions). This is where you'll get your objects to actually do stuff.

The default loaded demo should show you how these sections work.

Adding to the `Setup` section, whenever you declare an object that'll be drawn, it must be added to the draw list by calling `Add(_NewShape)` where *_NewShape* is your `DrawObject`. This'll make more sense later.