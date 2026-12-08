# 1. Architectural Model (CDK5 Section 2.3)

## 1.1 Communicating Entities

CDK5 distinguishes between system-oriented entities, such as nodes, processes, and threads, and problem-oriented entities, such as objects, components, and services (pp. 42–43). The swarm incorporates both perspectives, with Kubernetes providing the system-level infrastructure and Python modules providing the application-specific functionality.

```mermaid
flowchart TD
    subgraph Edge["Tier 1 - Simulated Edge Robot Fleet"]
        A0["robot-a0"]
        A1["robot-a1"]
        A2["robot-a2"]
        A3["robot-a3"]
    end

    subgraph Controller["Tier 2 - Centralized Python Controller"]
        T["Telemetry State Bus"]
        D["Track 3 Event Injection"]
        J["Pending Cargo Jobs"]
        S["Scenario Module"]
        G["E-CARGO GRA Solver"]
        O["Swarm Orchestrator"]

        D -->|"Modify simulated telemetry"| T
        T -->|"Agent telemetry snapshot"| S
        J -->|"Mission demand"| S
        S -->|"Q, L_min, L_max"| G
        G -->|"Optimal assignment X"| O
    end

    subgraph K8s["Tier 3 - Kubernetes Control Plane"]
        API["Kubernetes API Server"]
        DB[("etcd")]
        API <-->|"Cluster state"| DB
    end

    A0 -.-> T
    A1 -.-> T
    A2 -.-> T
    A3 -.-> T

    O -->|"HTTPS GET / PATCH"| API
    API -->|"API response"| O
    API -->|"Update pod role metadata"| Edge

    classDef edge fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef control fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef infra fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A0,A1,A2,A3 edge
    class T,D,J,S,G,O control
    class API,DB infra
```

*Figure 1: E-CARGO swarm architecture. Dashed arrows represent conceptual telemetry communication, while solid arrows represent implemented data flow and control operations.*

### Architectural Components

| Entity | Placement | Role and Implementation |
| :--- | :--- | :--- |
| **Robot agent pods** | Simulated edge tier | Four Kubernetes pods representing heterogeneous robots. Each has a unique identity and an `ecargo.role` label identifying its assigned responsibility. |
| **Telemetry state bus** | Centralized Python process | `telemetry_bus.py` provides a snapshot of agent battery levels, LiDAR health, payload capacity, signal strength, distance, and pending cargo jobs. |
| **Scenario module** | Centralized Python process | `group_scenario.py` evaluates telemetry to calculate agent qualification scores and role staffing requirements. It also simulates the Track 3 communication decay event. |
| **E-CARGO GRA solver** | Centralized controller, locally invoked solver | `ecargo_gra_solver.py` uses integer linear programming to maximize overall swarm utility while satisfying role staffing constraints. |
| **Swarm orchestrator** | Centralized Python process | `swarm_orchestrator.py` coordinates optimization, retrieves current pod roles, and applies necessary metadata changes through the Kubernetes API. |
| **Kubernetes API server** | Kubernetes control plane | Provides a remote interface for retrieving and modifying Kubernetes resources. |
| **etcd** | Kubernetes control plane | Provides persistent storage for Kubernetes cluster state, including pod metadata and assigned roles. |

## 1.2 Communication Paradigms

CDK5 identifies interprocess communication, remote invocation, and indirect communication as the primary communication paradigms within distributed systems (pp. 43–45). The swarm architecture incorporates conceptual indirect communication for telemetry ingestion and direct request-reply communication for role reconfiguration.

### Indirect Communication — Telemetry Ingestion

Indirect communication uses an intermediary to separate information producers from consumers. CDK5 describes this separation through space and time uncoupling, where communicating entities do not necessarily need to know one another or operate simultaneously.

```mermaid
flowchart LR
    A["Robot Agents"] -.->|"Telemetry updates"| B["Telemetry State Bus"]
    B -->|"State snapshot"| C["Scenario Module"]
    C -->|"Q and L"| D["GRA Solver"]
```

*Figure 2: Conceptual indirect telemetry communication.*

In the intended architecture, robot agents publish hardware and environmental measurements to the telemetry bus, allowing the controller to evaluate swarm conditions without directly requesting measurements from each robot. This resembles the publish-subscribe paradigm.

### Direct Communication — Kubernetes Request-Reply

remote invocation is a two-way communication exchange in which a client invokes an operation on a remote server and receives a corresponding response.

```mermaid
sequenceDiagram
    participant O as Swarm Orchestrator
    participant A as Kubernetes API Server
    participant E as etcd

    O->>A: GET pod metadata
    A-->>O: Current role

    alt Current role differs from optimal role
        O->>A: PATCH ecargo.role
        A->>E: Persist updated metadata
        E-->>A: Confirmation
        A-->>O: Updated pod response
    else Roles match
        Note over O: No modification required
    end
```

*Figure 3: Direct request-reply communication during swarm reconciliation.*

The orchestrator uses `read_namespaced_pod()` to retrieve each agent's current role and `patch_namespaced_pod()` to update its role when necessary. These operations provide an RPC-like abstraction through the Kubernetes Python client.

Unlike indirect telemetry communication, these operations explicitly target a remote service and execute synchronously, with the orchestrator waiting for a response before proceeding.

## 1.3 Placement and Mapping

placement is the mapping of logical entities onto physical distributed infrastructure. Tiered architectures further separate functionality into distinct responsibilities that can be deployed across different processes or physical nodes.

The swarm architecture consists of three logical tiers.

| Tier | Components | Responsibility |
| :--- | :--- | :--- |
| **Distributed edge tier** | Robot agent pods | Represents geographically distributed robots with independent hardware capabilities and operational responsibilities. |
| **Centralized application tier** | Telemetry bus, scenario module, GRA solver, orchestrator | Evaluates global swarm conditions and determines optimal role assignments. |
| **Kubernetes control plane** | API server and etcd | Manages and persists the operational configuration of the swarm. |

In a physical deployment, robot agents would operate on separate devices connected through a wireless network. In the demonstration, the agents are represented by Kubernetes pods, while their physical characteristics are simulated through telemetry values.

Centralizing the decision-making components allows the GRA solver to evaluate all agents and mission requirements simultaneously. However, this also introduces a dependency on the availability of the centralized controller.

### Dynamic Role Reconfiguration

During Track 3, `inject_scenario_event()` simulates communication degradation by increasing `robot-a0`'s distance to 120 metres and reducing its RSSI to -91 dBm.

The `compute_q_and_bounds()` function detects that the RSSI has fallen below the -85 dBm threshold and requires exactly one signal-relay agent. Qualification scores favour agents positioned near the midpoint between the gateway and the distant robot.

The GRA solver then maximizes overall swarm utility:

$$
\max \sum_{i=0}^{3}\sum_{j=0}^{5}Q_{ij}X_{ij}
$$

Subject to each agent receiving exactly one role and all role staffing requirements being satisfied.

The expected resulting configuration is:

| Agent | Baseline Role | Disrupted Role |
| :--- | :--- | :--- |
| robot-a0 | Lead scout | Lead scout |
| robot-a1 | Precision mapper | **Signal relay** |
| robot-a2 | Cargo carrier | Cargo carrier |
| robot-a3 | Standby | **Precision mapper** |

These assignments are calculated from telemetry and role constraints rather than hardcoded into the scenario.

### Reconfiguration Transparency

Reconfiguration transparency is achieved by separating an agent's assigned role from its container implementation. The orchestrator modifies only the `ecargo.role` metadata label, leaving the pod specification and running container unchanged.

```mermaid
flowchart LR
    subgraph Before["Before Reconfiguration"]
        A["robot-a1"]
        B["Role: precision-mapper"]
        C["Running Container"]
        A --- B
        A --- C
    end

    subgraph After["After Reconfiguration"]
        D["robot-a1"]
        E["Role: signal-relay"]
        F["Same Running Container"]
        D --- E
        D --- F
    end

    B -->|"Metadata PATCH"| E
    C -.->|"No restart required"| F
```

*Figure 4: Role reassignment through Kubernetes metadata patching.*

This also relates to the architectural pattern of reflection described in CDK5 (p. 58). The orchestrator performs introspection by retrieving current pod metadata and a form of intercession by dynamically modifying the assigned roles.

The orchestrator only patches pods whose roles differ from their calculated assignments, making reconciliation idempotent for an unchanged desired configuration.

In the current demonstration, the containers do not execute role-specific robotic behaviour. Therefore, reconfiguration transparency is demonstrated at the Kubernetes metadata level without requiring container restarts.

## References

Coulouris, G., Dollimore, J., Kindberg, T., & Blair, G. (2012). *Distributed Systems: Concepts and Design* (5th ed.). Pearson.

| CDK5 Pages | Referenced Concepts |
| :--- | :--- |
| 42–43 | Communicating entities |
| 43–44 | Remote invocation and request-reply |
| 44–45 | Indirect communication and publish-subscribe |
| 46 | Client-server architecture |
| 48–49 | Placement and mapping |
| 52–54 | Tiered architecture |
| 58 | Reflection, introspection, and intercession |

---
