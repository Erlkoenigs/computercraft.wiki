This script makes the turtle place Land Marks in a 63 by 63 square. This is needed for a maximum size Buildcraft Quarry.

A Buildcraft Quarry mines a volume of blocks underneath its starting area. The starting area is setup and defined by landmarks that have to be placed in a square with a maximum size of 63 by 63 blocks.

### Usage
* The turtle has to be set on one of the corners of the area you want to mark.
* It will always turn left, thus it will create the square of Land Marks to the front left of its starting position.
* In the first slot (upper left) it needs fuel.
* In the second slot it needs 4 Land Marks.
* In the third slot it needs a dummy material like dirt or cobblestone. If one of the quarrys corners would be in the air, the dummy material is placed as a base to place the Land Mark on.

### Problems
* This script wont detect liquids. It will place a Land Mark even when it's under water/lava, which will wash away and drop the Land Mark immediately.
* It only turns left
* It only creates maximum sized quarrys
* Materials have to be put in manually and into specific slots
* Mined Items are collected inside the turtles inventory