# Algorithmic-Optimization-of-Enterprise-Networks-MST-Max-Flow-Dijkstra
A network security and optimization project applying graph theory algorithms (Prim’s MST, Ford-Fulkerson Max Flow, and Dijkstra’s Minimum-Risk Path) to redesign and improve the reliability, security, and performance of a large flat enterprise network.
Network Security & Optimization — Graph Theory Project

This repository contains the academic deliverables for the Network Analysis & Graph Algorithms project completed as part of the university Network Analysis course.
The goal of the project is to strengthen the security and performance of a large-scale enterprise network using mathematical modeling and algorithmic optimization.

 Project Context

Large Tunisian organizations often operate flat networks, where every system can reach every other system.
This creates major security risks:

Attackers can move laterally after compromising one device

Sensitive services (Finance, HR, Payment systems) are exposed

Communication overload and bottlenecks appear

No network segmentation or risk prioritization

Our Solution:
Model the entire network as a graph and apply advanced algorithms to:

Segment the network into security zones

Reduce overall risk and lateral movement

Validate routing reliability

Ensure traffic capacity for all branches

Identify bottlenecks and dangerous shortcuts

 Repository Contents
1. Network Project Report

Network.pdf
Contains all analysis, models, diagrams, and algorithm results, including:

Network modeling as a weighted graph

Risk calculation (Sensitivity, Vulnerability, Exposure, Controls)

Capacity estimation

Prim’s Algorithm (Minimum Spanning Tree)

Ford-Fulkerson (Maximum Flow)

Dijkstra’s Algorithm (Minimum-Risk Path)

Business–IT balance of segmentation

Key insights, challenges, and recommendations

 Algorithms Implemented
1. Prim’s Algorithm — Minimum Spanning Tree (Risk Minimization)

Used to build a secure backbone by keeping only the lowest-risk possible connections.
Results:

Network risk reduced by 47.7%

Creation of a stable, optimized security backbone

2. Ford-Fulkerson — Maximum Flow

Used to validate whether segmented network zones can support required bandwidth.
Results:

Maximum flow = 180 Mbps

No congestion for branch traffic

Identification of bottleneck links

3. Dijkstra’s Algorithm — Minimum-Risk Routing

Used to find the safest paths between sensitive systems.
Results:

Finance_Servers identified as a critical source

DC_Core acts as the main routing hub

High-risk paths revealed (ex: Branch_API_Device)

Firewall placement recommendations provided

 Mathematical Model

Nodes: departments, servers, regional hubs, branches

Edges: communication links with

Risk score (0–10)

Capacity (Mbps)

Risk Model:
Sensitivity + Vulnerability + Exposure + Weak Controls

Segmentation Model: firewall zones + MST-reduced topology

Performance Model: max-flow validation across branches

 Key Outcomes
 47.7% reduction in total network risk
 Secure backbone defined via MST
 Validated traffic capacity (180 Mbps max flow)
 Safe routing paths mathematically confirmed
 Identification of:

Risky shortcuts

Bottleneck links

Critical chokepoints

 Challenges Encountered

Missing or outdated network documentation

Legacy systems without risk/capacity data

Balancing segmentation with business access

Temporary access links causing security gaps

Bandwidth inconsistencies across branches

 Final Conclusion

This project provides a modern, secure, and reliable network architecture by combining segmentation, mathematical optimization, and graph theory algorithms.
It creates a scalable foundation for cybersecurity, traffic stability, and system modernization.

