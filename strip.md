This script will create 1x2 strips. They will all be on the same height with three blocks in between them.

Strip mining in minecraft is a way to efficiently search for ores in a certain area underground. Ore veins are randomly spawned underground at world creation. To find them in an area underground, parallel tunnels (or strips) are created instead of digging out the complete volume. 

### Usage
* place the turtle in front of the first strip you want to dig
* fill its first inventory slot with fuel and its secon inventory slot with torches
* place an empty chest behind the turtle
* place a chest to the left (when looking down the strips) of the item chest. This one is for the fuel. The fuel in the chest has to be of the same type as the fuel that has been placed in the turtle
* place another chest to the left of the fuel chest. This one is for the torches
* every time the turtles inventory is full it will return to the item chest and empty its inventory. After that it will fill its fuel slot at the fuel chest and then fill its torch slot at the torch chest. When it can't empty its inventory or can't fill its fuel of torch slots to the maximum it will wait until it can
* start the program. The turtle will ask for three parameters: 
    * direction: the direction in which new strips will be created
    * strip length: the length of the strips that will be created
    * number of strips: the number of strips that will be created

### Problems
* It doesn't search for ores or other blocks. It just creates strips that later have to be mined manually. All items it mines during the process are collected in a chest
