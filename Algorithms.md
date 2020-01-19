The graph uses a algorithms class "Graph_Algo", that implements the Interface "graph_algorithms" to different algorithmic calculations. the Class has one private variable graph of type DGraph
 
1. init - init Graph_Algo from given graph
`public void init(graph g) `
2. Init - init Graph_Algo from file, as the class also implement "Serializble" java interface 
` public void init(String file_name) `
3. Save - save Graph_Algo object to file, Using the Serializable methods
`   public void save(String file_name)`
4. isConnected - The is connected method returns True if from each node in the graph, there is a way to every other node in the graph, False if not
` public boolean isConnected()`
5. shortestPathDist & shortestPath - This methods calculate the shortest path from given node src, to given node dest. The methods are based on the djakarta algorithm. shortestPath return a list of nodes in the path, shortestPathDist returns the total weight of the path (Double).
`public double shortestPathDist(int src, int dest)`
`public List<node_data> shortestPath(int src, int dest)`
6. TSP - the method calculates the fastest road that goes through a given nodes (list of Integers representing node keys). The method returns a new list of nodes by the order of the road.
` public List<node_data> TSP(List<Integer> targets) `
7. Copy - Return a copy of the Algo_Graph graph 
`public graph copy()`