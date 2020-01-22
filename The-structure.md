the program contain several packages and classes.
we will explain them to let you know the program in the best possible way.

the packages - 

* algorithms
* dataStructure
* elements
* gameClient
* gui
* utils

**algorithms:**

Graph_algo class that implements the interface "graph_algorithms" and consist of "regular" Graph Theory algorithms including shortest path algorithm and used in the game to move the robot in the automaticlly mode, in shortest path each move.

the package is from our previous project- Graphs.

here's a link to the Graphs project for more information-
https://github.com/maor6/Graphs 

**dataStructure:**

DGraph class that implements the interface "graph" and create a directional weighted graph. The class has a road-system or communication network in mind - and should support a large number of nodes (over 100,000). The implementation based on two HashMaps to sure compact representation with a relatively short run time. the class support the set of operations applicable on a graphs such as - remove node/edge , add node/edge , get the numbers of nodes/edges and more.

Node class that implements the interface "node_data" and create Node and the set of operations applicable on a node (vertex) in a directional weighted graph.

Edge class that implements the interface "edge_data" and create edge and the set of operations applicable on a directional edge(src,dest) in a directional weighted graph.

the package is from our previous project- Graphs.

here's a link to the Graphs project for more information-
https://github.com/maor6/Graphs 

**elements:**

fruit class represent a fruit in the game from the server. 
fruit has a few parametars according to the server - location, type(banana or apple), value , and an image for the graphical game.

**gameClient:**

- MyGameGui class represent a graphical game by using the GameServer API.
 the class allowing to choose a scenario to the game, place the robots and play the game
manually or watch a automatic mode game. 

in addition, the class allowing to displays the score , and the time left to the end of the game.

the manually game allow to play the game by mouse press (on a robot, and the on node on
the graph).

- recordsTable class used to allow retrieval from MySQL Data-Base information such as-
 1. how many times did you play 
 2. you'r maximum open level 
 3. the best score each level 
 4. you'r position in each level in relation to others in the data-base.

- autoGame class represent a automatic game.

the class allowing an effective automatic game ,
by move the robots to an edges on the graph with a fruit, in shortest path.

- KML_loger class create a KML file to the automatic game from the class "MyGameGui". 
the name of the file will be the scenario number of the game, and the file will save in a folder call "KML_games".

KML is a file format used to display geographic data in an Earth browser such as Google Earth.

- SimpleGameClient class- represents a simple example for using the GameServer API.

**gui:**

Graph_GUI class display a graph on a window. to show the graph optimally, the
 class make all the adjustments such as:

 - change the scales window according
 to the vertices value and edges on the graph.

 - put an image in size that
 fits the window.

**utils:**

Point3D class represents a 3D point in space, with several methods
for 2D including Point-Line test.

range class represents a simple 1D range of shape [min,max].

StdDraw class provides a basic capability for creating drawings
with programs. used to draw all the game, the moves and more!
