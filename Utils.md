For some methods and functions in the project ,a helper classes are used. This classes placed in the utils package:
1. Point3D - represents a point of the format (x,y,z) and used mostly as the location variable of NodeData and in the GUI to place objects like nodes, numbers, edges and different ranges in the frame. 
2. Range - Calculates x and y ranges. used to set the range in the GUI frame and the ratios between the objects. 
3. StdDraw - The main GUI library. This library is based on a GUI library writen by Princeton students and used as an extention to Java's JFrame. We added some changes to this library to match the project: 
* ststic variables of type DGraph and Graph_Algo
`public static DGraph gui_graph = new DGraph();`
`public static Graph_Algo gui_algo = new Graph_Algo();`
* Extended the menu bar & action listener 
* Added functions for node & edge draw 
* Added functions for each algorithm draw 

To draw a graph using the StdDraw library, use the command `StdDraw.drawGraph(g)` when g in an object of type graph