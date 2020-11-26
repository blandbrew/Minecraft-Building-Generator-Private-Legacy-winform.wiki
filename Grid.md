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