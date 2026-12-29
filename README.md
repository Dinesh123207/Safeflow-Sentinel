<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Safeflow-Sentinel — Project Banner" />
</p>

# SafeFlow Sentinel

## Detailed Summary

Dual-node embedded C++ safety monitoring prototype consisting of dedicated **supervisor** (`supervisor device.cpp`) and **worker** (`worker device.cpp`) firmware sketches.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  W["Worker Node Firmware (worker device.cpp)"] -->|"Telemetry / Alert Signal"| S["Supervisor Node Firmware (supervisor device.cpp)"]
  S --> ACT["Local Monitoring / Alert Action"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. Worker device monitors status/conditions"] --> B["2. Transmits signal to supervisor node"]
  B --> C["3. Supervisor evaluates & raises alert if triggered"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Firmware** | C++ (embedded dual-device sketches) |
