# Unit 3 Architectural and Fundamental System Models

**Course:** COSC 3657 Distributed Systems
**CDK5 coverage:** Sections 2.3 and 2.4
**Assigned scenario in this codebase:** Track 3 - Communication Decay and Mesh Relay
**Group members:** `<Add group members>`

This report describes the provided Unit 3 implementation and models how it is intended to behave as a distributed swarm. It distinguishes implemented behavior from deployment assumptions: the demo currently creates telemetry snapshots in the Python process, while the robot pods are placeholder containers rather than telemetry-publishing robot applications.

## 1. Architectural Model - CDK5 Section 2.3

### 1.1 System architecture

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    subgraph ArchEdge["Simulated edge tier"]
        ArchA0["robot-a0 agent pod"]
        ArchA1["robot-a1 agent pod"]
        ArchA2["robot-a2 agent pod"]
        ArchA3["robot-a3 agent pod"]
    end
    subgraph ArchControl["Centralized control tier"]
        ArchSnapshot["Telemetry state snapshot"]
        ArchScenario["Track 3 scenario and Q bounds"]
        ArchSolver["E-CARGO GRA ILP solver"]
        ArchOrchestrator["Swarm orchestrator"]
        ArchAPI["Kubernetes API server"]
        ArchEtcd[("etcd cluster state")]
    end

    ArchA0 -.->|"telemetry concept; simulated in process"| ArchSnapshot
    ArchA1 -.->|"telemetry concept; simulated in process"| ArchSnapshot
    ArchA2 -.->|"telemetry concept; simulated in process"| ArchSnapshot
    ArchA3 -.->|"telemetry concept; simulated in process"| ArchSnapshot
    ArchSnapshot -->|"snapshot passed to scenario"| ArchScenario
    ArchScenario -->|"qualification matrix Q and role bounds L"| ArchSolver
    ArchSolver -->|"optimal assignment matrix X"| ArchOrchestrator
    ArchOrchestrator -->|"HTTPS API read and conditional PATCH"| ArchAPI
    ArchAPI -->|"persist accepted object changes"| ArchEtcd
    ArchEtcd -->|"object state response"| ArchAPI
    ArchAPI -->|"read or patch response"| ArchOrchestrator
```

### 1.2 Communicating entities and placement

| Entity | Tier and role | Implemented behavior |
|---|---|---|
| `robot-a0` through `robot-a3` | Simulated edge agents; each represents a robot with different battery, sensor, payload, RSSI, and distance values. | `manifests/swarm_fleet.yaml` creates four placeholder pods. Their containers only sleep; they do not collect or transmit telemetry. |
| Telemetry state bus | Logical boundary between agent state and the controller. | `core/telemetry_bus.py` defines `AgentTelemetry` and returns a Python dictionary snapshot. It is not a deployed message broker or a network pub-sub service. |
| Track scenario | Control-side policy; translates telemetry and pending jobs into qualifications and staffing bounds. | `scenarios/group_scenario.py` injects the Track 3 RSSI/distance event and calculates `Q`, `L_min`, and `L_max`. |
| E-CARGO GRA solver | Control-side decision component. | `core/ecargo_gra_solver.py` uses PuLP to maximize total qualification subject to one role per agent and role capacity bounds. |
| Swarm orchestrator | Control-side adapter and reconciliation step. | `core/swarm_orchestrator.py` reads each pod's current `ecargo.role`, then patches the label only when the calculated role differs. |
| Kubernetes API server and etcd | Central cluster control plane and persistent cluster state. | The Kubernetes API server authenticates and validates client requests and coordinates persistence in etcd. The demo accesses pods through the Kubernetes Python client; etcd is not called directly. |

The manifest places four independent pods in a Kind cluster, which is a local Kubernetes simulation. The pods stand in for edge robots, while the Python demo process, solver, and Kubernetes API are logically centralized. A real deployment could place robot agents on separate edge nodes and run the controller near the cluster control plane; this repository does not configure that physical topology.

### 1.3 Communication paradigms

**Indirect telemetry communication (intended model).** A robot agent would publish a telemetry update to a shared state service or broker. The controller would read a snapshot without the publisher calling the solver directly, decoupling producers and consumers in space and time. In the current demo, this is represented by a dictionary returned from `get_baseline_state()` and passed synchronously as a function argument; there is no actual publish-subscribe transport, queue, timestamp, or asynchronous network delivery.

**Direct request-reply control communication (implemented).** The orchestrator calls the Kubernetes API to read each pod, conditionally sends a `PATCH` for `metadata.labels.ecargo.role`, and receives API responses. The client calls are synchronous from the Python program's perspective. The API server validates and persists accepted changes to cluster state; the orchestrator does not communicate directly with etcd.

The channels therefore differ in coupling: telemetry is conceptually an indirect, decoupled state exchange, whereas role reconciliation is a direct client/server request with a response. Do not describe the current telemetry dictionary as a deployed message broker.

### 1.4 Placement, mapping, and reconfiguration transparency

The agents are modeled as edge entities and the telemetry policy, optimizer, and orchestrator form a centralized logical control tier. In the demo, both the simulated telemetry and control logic run in the same Python process; the Kubernetes pods are separate cluster objects but do not execute the scenario code.

The GRA result changes a pod's `ecargo.role` **label**, which is Kubernetes metadata. A metadata-only patch does not change the pod spec or container image, so it does not request a container restart. The role transition is transparent to the container lifecycle: the pod remains running while its advertised role changes. The application would still need to observe or consume that label for its behavior to change; the provided placeholder container does not implement role-specific behavior. The orchestrator's read-before-patch check makes unchanged assignments idempotent.

## 2. Fundamental Models - CDK5 Section 2.4

### 2.1 Interaction model

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    IntStart["Phase starts"] --> IntCollect["Collect or construct telemetry snapshot"]
    IntCollect --> IntPolicy["Track policy computes Q and L bounds"]
    IntPolicy --> IntSolve["Local ILP solve produces X"]
    IntSolve --> IntRead["Synchronous API read for each pod"]
    IntRead --> IntCompare["Compare current and desired role"]
    IntCompare -->|"role changed"| IntPatch["Synchronous API PATCH"]
    IntCompare -->|"role unchanged"| IntDone["No write needed"]
    IntPatch --> IntPersist["API server persists accepted change"]
    IntPersist --> IntReply["API response to orchestrator"]
    IntReply --> IntDone
```

**Ordering and timing.** `run_demo.py` performs a baseline reconciliation, sleeps for two seconds, then injects the scenario and performs another reconciliation. Within each reconciliation, policy calculation and the ILP solve happen locally before the orchestrator makes sequential API reads and any required patches. The solver and Kubernetes client calls are synchronous in this implementation. The diagram's telemetry collection is a logical step; the demo constructs the snapshot locally rather than awaiting asynchronous robot messages.

**Asynchronous and synchronous assumptions.** The distributed-system model assumes that real edge agents may produce telemetry independently and that updates can be delayed, reordered, duplicated, or temporarily unavailable. The controller should therefore treat a received snapshot as an observation, not as an instantaneous global truth. The implemented API operations are request-reply calls: a successful return indicates the API accepted the request, not that every robot application has already acted on the new role. The current code does not implement telemetry retries, freshness checks, or an asynchronous broker.

**Latency bounds.** This project sets no network latency bound or real-time deadline. For a live deployment, measure telemetry publication-to-receipt delay, snapshot assembly time, solver duration, API read/patch duration, and end-to-end event-to-reconciliation time. Define an operational maximum age for telemetry and a reconciliation timeout from the mission's requirements; reject or flag snapshots older than that threshold rather than treating an old value as current. Report measured percentiles and timeout behavior in the demo instead of claiming an unmeasured hard bound.

**Clock skew and freshness.** `AgentTelemetry` contains no source timestamp, sequence number, or clock information, so the current implementation cannot detect stale or out-of-order telemetry or quantify clock skew. In a distributed deployment, attach a source timestamp and monotonic sequence number to each update, track receive time at the controller, and use synchronized clocks only when comparing absolute timestamps. Bound clock error or use controller receive-time/sequence policies when clocks cannot be trusted. A stale RSSI reading could trigger an unnecessary relay handoff, while a delayed report of a real link failure could postpone one.

### 2.2 Failure model - Track 3 communication decay

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    FailStart["Track 3 event injected"]
    FailStart --> FailDecay["robot-a0 moves to 120 m"]
    FailDecay --> FailRssi["RSSI falls to -91 dBm"]
    FailRssi --> FailThreshold["Below -85 dBm policy threshold"]
    FailThreshold --> FailRelay["Policy requires one signal relay"]
    FailRelay --> FailMidpoint["Midpoint fitness favors robot-a1 at 60 m"]
    FailMidpoint --> FailSolve["GRA assigns roles using Q and L bounds"]
    FailSolve --> FailPatch["Orchestrator patches changed role labels"]
    FailPatch --> FailContinue["Pods remain running; role labels change"]
```

The selected failure is **communication degradation**, modeled by `robot-a0` reporting `rssi_dbm = -91.0` below `RSSI_PARTITION_THRESHOLD = -85.0`, at a distance of 120 m. `robot-a1` is positioned at the 60 m midpoint. The policy sets the minimum signal-relay staffing to one; the solver uses spatial fitness to select a relay role. The expected Track 3 outcome in the assignment brief is `robot-a1` becoming `signal-relay` and the standby `robot-a3` becoming `precision-mapper`.

This is a deterministic scenario injection, not a live wireless-link test: the pods do not communicate over radio, and the code does not simulate packet drops, retransmissions, or an actual network partition. In an actual omission failure, updates might stop arriving or arrive too late. A production controller should distinguish a low but fresh RSSI measurement from a missing or stale report, and should avoid repeatedly changing roles from incomplete snapshots.

**Crash-stop versus graceful reconfiguration.** In a crash-stop model, an agent or pod halts and remains unavailable; the Unit 2 reactive response described by the assignment is to detect the loss and delete or replace a pod. That removes the failed instance but does not itself choose a safe, qualified role for the remaining fleet. Unit 3 instead models a preemptive handoff: it detects degraded suitability from telemetry, computes a new feasible assignment, and updates role metadata before a pod crashes. For Track 3 this is graceful role reconfiguration, not recovery from a crashed pod. The current code does not implement crash detection or pod replacement.

### 2.3 Security model

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    SecEdge["Robot agents and wireless network"]
    SecBoundary["Untrusted network boundary"]
    SecIngress["Authenticated telemetry ingress"]
    SecValidate["Validate identity freshness and range"]
    SecState["Trusted telemetry snapshot"]
    SecPolicy["Scenario policy and GRA solver"]
    SecOrch["Orchestrator identity"]
    SecApi["Kubernetes API authorization"]
    SecPods["Pod role labels"]
    SecAttacker["Spoofing or link tampering"]
    SecUnauthorized["Unauthorized label PATCH"]

    SecEdge -->|"telemetry over protected channel"| SecBoundary
    SecBoundary -->|"verify signature and freshness"| SecIngress
    SecIngress --> SecValidate
    SecValidate -->|"accepted data"| SecState
    SecState --> SecPolicy
    SecPolicy --> SecOrch
    SecOrch -->|"TLS authenticated API request"| SecApi
    SecApi -->|"RBAC permits only required pod updates"| SecPods
    SecAttacker -.->|"falsified Q inputs or replay"| SecBoundary
    SecUnauthorized -.->|"attempted label change"| SecApi
```

**Trust boundaries and attack surface.** Field agents and wireless links are outside the control-plane trust boundary. Telemetry ingestion is a potential input attack surface because false battery, LiDAR, payload, distance, or RSSI values can distort `Q[i,j]` and produce an unsafe assignment. The orchestrator's Kubernetes credentials and its `PATCH` requests are a separate high-impact boundary: a compromised or over-privileged identity could alter pod labels or other resources. A network attacker could also attempt to read, modify, or replay telemetry in transit.

**Threats and concrete mitigations.**

| Threat | Potential effect | Mitigation |
|---|---|---|
| Spoofed or replayed telemetry | False qualification scores, incorrect relay selection, or unsafe role assignment. | Authenticate each agent; sign telemetry with per-agent keys; validate signatures, sequence numbers, timestamps/freshness, identity-to-agent mapping, and plausible metric ranges before calculating `Q`. Protect and rotate signing keys. |
| Wireless man-in-the-middle or tampering | Altered, observed, delayed, or replayed telemetry. | Use mutually authenticated encryption on agent-to-gateway links where supported; verify payload signatures end-to-end; reject stale sequence numbers and surface missing updates. |
| Unauthorized Kubernetes `PATCH` | Attacker changes role labels or other pod metadata, disrupting scheduling or control decisions. | Run the orchestrator under a dedicated ServiceAccount with least-privilege RBAC limited to the required namespace and pod read/patch operations. Keep credentials out of source control, enable audit logging, and restrict network access to the API server. |
| API credential interception or misuse | Unauthorized control-plane actions. | Use Kubernetes API HTTPS with certificate validation and short-lived ServiceAccount tokens or client certificates. Configure mutual TLS only where the client-to-API path explicitly supports and requires client certificates; do not assume the demo configures it. Rotate credentials and monitor denied and successful writes. |

These are recommended controls, not controls implemented by this repository. The demo uses the user's local Kubernetes configuration (or attempts in-cluster configuration); it defines no ServiceAccount/RBAC policy, telemetry transport, signature verification, or security tests. HTTPS protects the client-to-API channel when configured correctly, but it does not authenticate or validate telemetry that the Python process receives.
