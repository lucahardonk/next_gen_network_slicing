# Next-Gen Network Slicing

![Network allocation poster: six hosts connected to six meshed switches, with an example TCP slice highlighted](network_allocation_poster.png)



**Dynamic TCP flow allocation in a software-defined network.** Built for the Università di Trento Next Generation Networks course (2024/25), this Python project uses Mininet, Open vSwitch, Ryu, and OpenFlow 1.3 to show how a controller can steer selected traffic along an explicit path and how an allocator can track the capacity left on that path.

## What it does

- Loads a topology from CSV or generates a six-switch full mesh with randomized link capacities and one host per switch.
- Lets you request or release a bandwidth allocation between two hosts from an interactive CLI.
- Computes candidate paths, rejects paths without enough residual capacity, and assigns the selected allocation a tunnel ID and TCP service port.
- Programs forwarding for matching TCP traffic through Ryu and shows the initial topology alongside the running allocation state.

The poster uses the checked-in `data/my_topology.csv`: six hosts, six switches, and 21 links initially set to 100 Mbps. It overlays the original README’s example, `h1 → s1 → s4 → s2 → h2`, with an illustrative 8 Mbps reservation on TCP port `5002`. Each highlighted link has 92 Mbps left **in the allocator’s ledger**. 

## What makes the implementation distinctive

| Layer | What the code does |
| --- | --- |
| Path selection | NetworkX orders simple paths by the sum of their current residual-capacity weights. Among the first `K` candidates, the allocator discards paths with any under-capacity link and picks the path with the **smallest post-allocation bottleneck residual**. This is a best-fit heuristic within the candidate set, not a widest-path algorithm. |
| Allocation ledger | The graph is undirected: a bidirectional allocation is debited once per traversed edge. The CLI records the path, bandwidth, tunnel ID, and TCP port in `data/allocated_flow.csv` and stores residual capacities in `data/running_network.csv`. |
| Mininet-to-Ryu handoff | The Flask process resolves logical hops into Mininet interface port numbers and writes directional records to `data/allocated_flows.json`. Ryu polls that file roughly every two seconds, so an API success is not confirmation that every switch rule is already installed. |
| Forwarding | The controller installs a default-drop rule and matches allocated IPv4/TCP traffic by endpoint MAC and IP addresses and TCP service port. It installs rules for request and return traffic and adds static ARP entries in the emulated hosts. The tunnel ID is a bookkeeping identifier, not an encapsulation header. |
| Shaping | Mininet applies the requested rate to both interfaces of each path link. This is **link-wide shaping**, not per-flow metering: allocations that share a link can affect one another, and deletion does not restore the physical shaper to its previous rate. |

## Run locally

Use an isolated Linux VM or lab machine. You’ll need Mininet, Open vSwitch, Ryu, Python with Flask, Requests, NetworkX and Matplotlib, and GNOME Terminal for the GUI launch in `main.py`. Use `iperf` for the example test. Run the commands from the repository root in separate terminals:

```bash
# Terminal 1: start the emulator and choose a topology
sudo python3 mininet_runner.py
```

```bash
# Terminal 2: start Ryu on the port expected by Mininet
ryu-manager --ofp-tcp-listen-port 6633 dynamic_sliced_tunnel_controller.py
```

```bash
# Terminal 3: open the allocator and topology viewers
python3 main.py
```

Wait for the switches to connect to Ryu before allocating. In the allocator, choose **Allocate flow** and enter `h1`, `h2`, a positive `K` (for example, `5`), and a bandwidth in Mbps (for example, `8`). Use the port printed by the CLI; `5002` is the example port. Once the controller has processed the allocation, run the following from the Mininet prompt, replacing `5002` if necessary:

```text
mininet> h2 iperf -s -p 5002 &
mininet> h1 iperf -c 10.0.0.2 -p 5002 -t 10
```

To release the allocation, choose **Deallocate flow** and enter its tunnel ID. When finished, exit Mininet and stop Ryu. The repository also provides `./stop_net.sh` for lab cleanup.

## What I learned

- How to translate a graph path into concrete switch input and output ports and install matching rules with OpenFlow.
- How candidate ordering and a bottleneck-based feasibility check shape where new traffic is placed.
- Why the bandwidth reserved in a control-plane ledger, the rate configured on a link, and throughput measured by an application are three different things.
- Why bidirectional traffic, ARP, and synchronization between the allocator and controller matter even in a small SDN lab.

## Real-world applications

- **Enterprise or campus networks:** prototype traffic steering for backups, video, or other identifiable TCP workloads.
- **Multi-tenant infrastructure:** explore admission control when tenants or services share the same physical links.
- **Private 5G and edge labs:** demonstrate transport-side path selection and capacity accounting separately from radio and core-network slicing.

These are applications of the design concepts, not production deployments or guarantees.
## Source map

| File | Role |
| --- | --- |
| `main.py` | CLI, candidate paths, bandwidth accounting, and flow allocation records |
| `mininet_runner.py` | Topology creation, Mininet CLI, and Flask control API |
| `dynamic_sliced_tunnel_controller.py` | Ryu reconciliation, OpenFlow rules, static ARP, and link shaping requests |
| `visualize_initial_topology.py` | Initial topology view |
| `visualize_running_topology.py` | Running topology view |
| `data/my_topology.csv` | Checked-in topology used by the poster |
| `stop_net.sh` | Lab cleanup script |

## Prototype limits

The CLI materializes the simple-path iterator before taking the first `K`, which can become expensive in dense graphs. File-based state is not transactional: deallocation removes the CSV record before confirming API success, so a failed deletion can leave state inconsistent, this need fail safe checks to be implemented but for now it didn't pose any problem.
