There are two primary Grid types within the system:
* Grid Container
* Grid Square

## Grid Container
A grid container is 169 x 169 blocks for a total of 28,561 blocks^2 and contains 169, 13x13 Grid Squares.

Each container also retains primary attributes that define it: 
* Start and End Coordinate
* list of Adjacent blocks
* Center point
* and a 2D-array of all grid squares within the container.

## Grid Square
Grid squares make up the larger container and there are 169 of these squares in each container.

Just like the containers, each of the squares contains attributes that define it:
* Start and End Coordinate
* list of Adjacent blocks
* and Center point

## Primary Grid
The primary grid contains all of this information which allows the application to precisely identify a location and then build anything there, and then repeat. 

## Why 169 and 13 size grids?
The reason for this is because of the limits from Minecraft Commands.

Each command is only capable of impacting 32,761 blocks.  The largest square the we can make to fit that 32k limit, is 181x181, but how do we break that up into nice even smaller chunks?  it can be done, but I didn't feel like trying to crack that nut.  Instead, I found the largest size I could that still broke down to another square, basically I did a double square root:      
* sqrt((28561)) = 169
* sqrt(sqrt((28561))) = 13

With this uniformed pattern and layout it was easy to determine a state space for which to operate in.  Every grid square and grid container was the same dimensions so this made iterating over those grids easy.   And because this application prints out to individual commands in a function file, the system can do all the math necessary to properly build between points. Additionally because function files have a 10k limit for the number of commands, the system is also capable of writing to a second function file if the first one did not complete all the tasks.