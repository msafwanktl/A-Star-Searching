import networkx as nx
import matplotlib.pyplot as plt

# 1. Create the directed graph
G = nx.DiGraph()

# 2. Add edges with actual travel costs (weights)
G.add_edge("S", "A", weight=3)
G.add_edge("S", "D", weight=2)
G.add_edge("A", "B", weight=5)
G.add_edge("A", "C", weight=10)
G.add_edge("B", "C", weight=2)
G.add_edge("B", "E", weight=1)
G.add_edge("D", "E", weight=4)
G.add_edge("C", "G", weight=4)
G.add_edge("E", "G", weight=3)

# 3. Define Heuristic (Estimated cost to goal 'G')
h_value = {
    "S": 7,
    "A": 9,
    "B": 4,
    "C": 2,
    "D": 5,
    "E": 3,
    "G": 0
}

def heuristic(u, v):
    # NetworkX passes the current node 'u' and the target 'v'
    # We only need 'u' to look up our table
    return h_value[u]

# 4. Run A* Algorithm
# We pass the graph, start, end, heuristic function, and the edge weight key
path = nx.astar_path(G, "S", "G", heuristic=heuristic, weight='weight')
cost = nx.astar_path_length(G, "S", "G", heuristic=heuristic, weight='weight')

# 5. Print Results
print("-" * 30)
print(f"Shortest Path: {path}")
print(f"Total Cost:    {cost}")
print("-" * 30)


# --- OPTIONAL: Visualize the Graph ---
# (You can remove this part if you don't have matplotlib)
pos = nx.spring_layout(G, seed=42) # distinct layout
nx.draw(G, pos, with_labels=True, node_size=2000, node_color='lightblue', font_size=15)
edge_labels = nx.get_edge_attributes(G, 'weight')
nx.draw_networkx_edge_labels(G, pos, edge_labels=edge_labels)
plt.title("A* Search Graph")
plt.show()
