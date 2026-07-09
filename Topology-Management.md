# Topology Management

Utilities for modeling, visualizing, and validating the PANOSETI DAQ fleet topology using [NetworkX](https://networkx.org/), in `control/src/control/topology/`.

## Overview
<img width="100%" height="auto" alt="topology-pal-ucb" src="https://github.com/user-attachments/assets/73cf5378-54f1-454e-826b-d9ac8f693983" />


The topology system lets operators and developers:
1. **Model** the fleet as a directed graph (`DiGraph`).
2. **Visualize** network and hardware relationships (Head Node → DAQ Node → Gateway → Quabo).
3. **Validate** structural integrity (orphans, bottlenecks, control loops) before touching hardware.

## Components

### 1. `GraphBuilder` (`src/control/topology/graph_builder.py`)

The core engine — parses Pydantic configuration models and constructs a NetworkX graph.
- **Nodes**: HeadNode, DAQNode, Gateway, Module, Quabo.
- **Edges**: Control (gRPC), Network (SSH tunnel), Data (UDP), Logical (aggregation).

### 2. `Visualizer` (`src/control/topology/visualizer.py`)

Renders the graph to images or exports to standard JSON formats.
- `save_topology_image(graph, path)` — generates a PNG via Matplotlib.
- `export_topology_json(graph, path)` — exports to a Cytoscape/D3.js-compatible format.

### 3. Fleet Generator (`src/control/topology/fleet.py`)

Programmatically creates complex n-node configurations for testing and simulation — this is what backs `FleetSpec` in the [software-only test tiers](Testing-the-Control-System).

## Usage examples

### Building and saving a graph

```python
from control.topology.graph_builder import GraphBuilder
from control.topology.visualizer import save_topology_image
from control.utils import config_file

# 1. Load configs
daq_config = config_file.get_daq_config()
quabo_uids = config_file.get_quabo_uids()

# 2. Build graph
builder = GraphBuilder()
graph = builder.build_from_configs(daq_config, quabo_uids)

# 3. Save as PNG
save_topology_image(graph, "topology.png")
```

### Generating an n-node fleet

<img width="100%" height="auto" alt="n-node-topology" src="https://github.com/user-attachments/assets/5f2d616f-d9a3-48d0-b966-7b591a91463d" />


```python
from control.topology.fleet import generate_fleet_configs

# Create a 10-node fleet with 2 modules per node and 50% subnet probability
daq_config, quabo_uids = generate_fleet_configs(
    num_daq_nodes=10,
    modules_per_node=2,
    subnet_probability=0.5
)
```

## Structural simulations

The parameterized simulation suite (`control/src/ci/structural/test_observatory_simulation.py`) tests against complex, randomized topologies, verifying:
- **Graph completeness**: every logical node (Quabo) has a physical parent.
- **Reachability**: the head node has a valid command propagation path to every DAQ node and Quabo.
- **Subnet integrity**: nodes behind gateways maintain their downstream hardware links.

Related structural tests live alongside it: `test_visualizer.py`, `test_topology_graph.py`, `test_fleet_edge_cases.py`, `test_topology_logic.py`.

## Structural validation

`GlobalConfigValidator` (`src/control/utils/global_validator.py`) includes graph-based checks:

| Check | Logic | Severity |
|---|---|---|
| Topology Reachability | Ensures all Quabos/Modules are reachable from the Head Node. | ERROR |
| DAQ Node Bottleneck | Warns if a DAQ node manages more than `daq_node_module_limit` (default: 4). | WARN |
| Control Loop Check | Ensures the topology is a Directed Acyclic Graph (DAG). | ERROR |

### Configuring bottlenecks

Adjust the module limit in `daq_config.json`:
```json
{
    "head_node_ip_addr": "10.0.1.5",
    "daq_node_module_limit": 8,
    "daq_nodes": [...]
}
```

## Testing

```bash
uv run pytest control/src/ci/structural/
```
