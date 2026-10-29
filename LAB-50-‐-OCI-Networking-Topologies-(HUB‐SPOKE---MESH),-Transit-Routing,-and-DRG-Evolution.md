Before and After 2021 (OCI DRG V2 vs LEGACY DRG), Modern Transit Routing & Decoupled Route Table, Hybrid Policies on a Single DRG.

**Architecture of Virtual Cloud Networks in OCI directly dictates security enforcement, complexity, latency, and cost. There are two distinct networking topology Hub-and-Spoke Topology, and Mesh Topology, both have there pros and cons which decide their industrial usecase.**

# Hub-and-Spoke Topology

**A centralized topology where a Hub VCN acts as the central transit router and inspection point. Spoke VCNs do not peer directly to each other instead all inter-VCN, ingress, and egress traffic traverses the Hub. Scales linearly**