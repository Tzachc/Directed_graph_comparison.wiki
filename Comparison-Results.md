### Welcome to the Directed_graph_comparison wiki!

### In this page i'll show my result for the comparison between python,java and Networkx.

we are going to compar 3 method's : shortest_path, connected_component and connected_components.

All results were tested on identical graphs.

##  PYTHON : 

| Graph name  | shortest_path   | connected_components | connected_component(node_id)|
| ------------- | ------------- | -------------------  | ----------------------------|
| G_10_80_0     | 0.0           | 0.01                 | 0
| G_100_800_0   | 0.0           | 0.03                 | 0.03
| G_1000_8000_0 | 0.25         | 0.35                  | 0.33
| G_10000_80000_0 | 0.270        | 2.432               | 0.501
|G_20000_160000_0 | 0.601       | 7.775                | 1.139
|G_30000_240000_0 | 1.012       | 28.945               | 1.823

## Networkx : 

| Graph name    | shortest_path | connected_components|
| ------------- | ------------- | -------------------|
| G_10_80_0     | 0.0           | 0                  |
| G_100_800_0   | 0.0           | 0                  |
| G_1000_8000_0 | 0.0           | 0.0                |
| G_10000_80000_0 | 0.0        | 0.342               |
|G_20000_160000_0 | 0.0       | 1.01                 |
|G_30000_240000_0 | 0.0       | 4.389                |

## JAVA:

| Graph name  | shortest_path   | connected_components | connected_component(node_id)|
| ------------- | ------------- | -------------------  | ----------------------------|
| G_10_80_0     | 0.00          | 0.0                  | 0.0
| G_100_800_0   | 0.001         | 0.05                 | 0.05
| G_1000_8000_0 | 0.03          | 0.10                 | 0.27
| G_10000_80000_0 | 0.21        | 0.53                 | 0.33
|G_20000_160000_0 | 0.48        | 1.35                 | 0.28
|G_30000_240000_0 | 0.1         | 3.88                 | 0.44

