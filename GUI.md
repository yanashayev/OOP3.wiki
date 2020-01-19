The Graph_GUI class is the main class to run the GUI frames from. It has a `main` function where graphs are generated and the `StdDraw.drawGraph(g);` command is called. 

**note** - the StdDraw is a singletone class which means that only one graph can be displayed  (only one drawGraph call ) each time

How to use the GUI -
After running the drawGraph command, A window should pop-up with the drawing of the graph. 
the window has a menu bar on the top with two options: File & Algo.

hoover the mouse on the file and a menu will roll down. 
*  Save to File (as photo) - will save a photo of the frame. 
*  Save to File (as binary file) - will use the Serializble implementation to save the graph object .
*  Open from file - will open a file explorer, choose a file to load the graph object.

hoover the mouse on the algo and a menu will roll down. 
* Is graph connected? - the graph will change to green if the graph is connected, red if not
* Shortest path - Enter source and destination node keys in the popping dialog windows. the path will be colored in blue 
* TSP - Enter a list of node keys. the path will be colored in blue. 