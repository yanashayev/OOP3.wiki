The project is based of three main Data structures: 
1. Node - represented by the class NodeData, Implements the interface node_data. the node is the a v in the G(V,E) graph. NodeData has five private variables: 
* key - "Node'S ID"
* location - Nodes location on the axis (of type Point3D, see ulits)
* weight - Nodes Weight (used in algorithms) default set as maximum double
* tag- (used in algorithms) default set as 0
* Info - (used in algorithms) default set as "False"

2. Edge - represented by the class EdgeData, Implements the interface edge_data. the node is e in the G(V,E) graph. EdgeData has five private variables: 
* source - Source node key
* destination - Destination node key
* weight - Edges Weight
* tag- (used in algorithms) default set as 0
* Info - (used in algorithms) default set as ""

3. Graph -  represented by the class DGraph, Implements the interface graph. the graph is the G in the G(V,E) graph. DGraph has two private variables of type hashmap:
* nodes - represents the group of nodes in the graph. 
  key = (int) node key, value = (node_data) Node object
* edges - represents the group of edges in the graph. 
  key = (int) source node key, value = hash Map ---->  key = (int) destination node value, value = (edge_data) Edge object
