The building designs for the tool have an easy to follow guideline and rules.  This is because of the way this tool is implemented. Any number of customizations can be broken down to simple commands and then executed through functions.  Additionally, by accounting for adjacent grids, we can combine grids and make larger structures.

## Building Space
Each square is 13x13.  Without accounting for any use of adjacent squares, the standard build size of a structure will need to fit in this space.

We also need to account for building landscaping, stairs, potential roads, or other things parts that go into a building.  This is because if we build everything to 13x13, then its going to be one giant row house which is not the intent of this application.

Every grid container and grid square allows for CSS Box Model-like building.  
![](https://www.washington.edu/accesscomputing/webd2/student/unit3/images/boxmodel.gif)

The below graphic shows the breakdown of build-able space
![](https://github.com/blandofgod/Minecraft_Building_Generator/blob/Development/images/wiki/BuildingSpace.png?raw=true)

Multiple Configurations for Building dimensions. 

**Purple and Blue Grid Square on the right**
* Purple Area - Represents the 13x13 grid (Margin)
* Blue Area - Represents the buildable area (Content)

**Red, Yellow, and Blue Grid Square on the left**
* Red Area - Represents the 13x13 grid (Margin)
* Yellow Area - Represents the Margin area (Border)
* Blue Area - Represents the content (Content)

These are also just two of the types of building dimensions that are used right now.
The system is also capable of handling offsets for unique designs .