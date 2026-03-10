# Sat-Ark: Autonomous Agentic Defense for Constrained OT/ICS Environments

> **Moving beyond thin-wrapper AI to deploy state-aware, kinetic threat mitigation at the infrastructure layer (L1/L2).**

---

## The Core Problem: Why App-Layer AI Fails in ICS
The cybersecurity industry is currently focused on standard Agentic workflows and LLMs designed for IT environments. However, deploying autonomous agents directly in Operational Technology (OT/ICS) introduces a catastrophic risk: **Physical State-Desync**.

Standard AI agents operate on cloud latency and lack deterministic physical context. If an AI agent attempts to autonomously block a kinetic threat with even a 500ms latency, it risks tripping secondary safety PLCs. This latency can cause a "Fail-Open" cascade, leading to physical infrastructure damage (Authorized Betrayal). 

## The Sat-Ark Architecture
Sat-Ark is a deterministic, edge-native autonomous defense framework specifically engineered for L1 (Controllers) and L2 (SCADA) environments. 

```mermaid
graph TD
    %% Styling
    classDef physical fill:#2d3436,stroke:#b2bec3,stroke-width:2px,color:#fff
    classDef ingestion fill:#0984e3,stroke:#74b9ff,stroke-width:2px,color:#fff
    classDef brain fill:#6c5ce7,stroke:#a29bfe,stroke-width:2px,color:#fff
    classDef sandbox fill:#d63031,stroke:#ff7675,stroke-width:2px,color:#fff
    classDef safe fill:#00b894,stroke:#55efc4,stroke-width:2px,color:#fff

    %% Nodes
    A[L1/L2 ICS Environment <br/> PLCs, RTUs, Modbus]:::physical
    B[Zeek Network Monitor <br/> Deep Packet Inspection]:::ingestion
    C[(Elastic Backend <br/> Telemetry Storage)]:::ingestion
    D[LangGraph Agentic Logic <br/> Local SLM Inference]:::brain
    E{OpenPLC Digital Twin <br/> State-Desync Check}:::sandbox
    F[Deploy Mitigation <br/> Safe State]:::safe
    G[Block Action & Alert SOC <br/> Fail-Safe Triggered]:::sandbox

    %% Connections
    A -->|Raw Telemetry| B
    B -->|Logs & Indexing| C
    B -->|Parsed Anomalies| D
    D -->|Test Playbook| E
    
    E -->|No Desync Detected| F
    E -->|Desync/Latency High| G
```

### Core Modules:
1. **Telemetry Ingestion Engine:** Parses raw deterministic protocols (Modbus, DNP3, PROFINET) via Zeek, rather than relying solely on standard IT logs. This avoids bandwidth choke at the critical edge.
2. **Digital Twin Sandbox:** Before any autonomous mitigation is executed on the physical PLC, the Agentic workflow tests the command against a real-time simulated state-machine (OpenPLC). 
3. **State-Aware Guardrails (Fail-Safe Execution):** Enforces strict physical boundary parameters. If the Agent's confidence score drops, or if network latency spikes, the system defaults to a "Fail-Safe" physical state rather than executing a blind mitigation.

---

## Technical Blueprint & Stack

To ensure zero-latency execution and absolute data privacy in air-gapped SCADA environments, Sat-Ark relies entirely on local, edge-deployable infrastructure.

* **Execution Environment:** Zero-Latency Edge Nodes (Decoupled from cloud compute).
* **Ingestion Layer:** Zeek (with ICS protocol parsers) + Elastic Security backend.
* **Intelligence Layer:** LangGraph state-machine workflows orchestrating Quantized SLMs (Mistral/Llama-3 via Ollama) for sub-100ms local inference.
* **Safety Sandbox:** OpenPLC / MiniCPS Framework for real-time state-desync validation.
