# TopoProto

This repository accompanies the paper *TopoProto: A Topology-Calibrated Dual-Prototype Prompt-Tuning Framework for Few-Shot Graph Anomaly Detection*.

With only a few labeled anomalies, the estimated anomaly prototype can shift depending on which nodes are labeled. TopoProto uses the local graph context of each labeled anomaly to calibrate this prototype in the branch that captures local differences, then scores nodes by comparing them with the normal and anomaly prototypes.
