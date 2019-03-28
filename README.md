# nexus-flow

A complex architecture for orchestrating autonomous agents, managing dynamic workflows, and handling hardware-level control and strategy modeling.

`nexus-flow` is a comprehensive framework designed to provide a robust and sophisticated structure for developing highly autonomous, reactive systems. It provides the necessary layers for managing AI-driven reasoning, decentralized workflow orchestration, state persistence (memoir), communication interfaces (network), and abstraction of physical constraints (hardware).

## 🚀 Features

*   **Autonomous Agent Orchestration:** Manages the lifecycle, observations, decision-making (`ai_models`), and reasoning paths of distributed agents.
*   **Dynamic Workflow Management:** Defines and executes complex, dynamic workflows using detailed metadata and structured routing logic to sequence operations effectively.
*   **Hardware Abstraction Layer (HAL):** Provides an abstract interface (`hardware_abstraction_layer.py`, `hadamards_utils.py`) for interacting with physical systems, enabling strategy modeling based on real-world context.
*   **Strategy and Governance Modeling:** Implements core frameworks for defining operational strategies (`strategy_models`), adhering to operational rules, and enforcing safety constraints (`governance`, `safety_pipeline`).
*   **Agent and State Management:** Supports the definition and control of specific agent SDKs (`friday_agent_sdk`), observes agent states, and provides mechanisms for state persistence (`memoir_example`, `save_memory_tool`).
*   **Secure and Observable Networking:** Handles distributed communication, build-time integration tests, and integration points with external systems via network utilities and middleware protocols.
*   **Modular Architecture:** Built around a distinct architecture (`smolvm_architecture`), ensuring strict separation between the core logic, networking, hardware interaction, and operational policies.

## 🧠 Architecture Overview

The Nexus Flow architecture is divided into interconnected modules ensuring flow coherence and physical awareness.

**Core Execution Layer (`src/core/`):**
This layer defines the intelligence and control flow. It contains the foundational elements for agent operation, including:
*   **AI and Reasoning:** Mathematical models for agent learning and observation.
*   **Workflow Management:** The logic for directing the state transitions and task sequencing.
*   **Decision Systems:** Models for complex strategies and goal achievement.
*   **Safety and Governance:** Mechanisms to ensure agents operate within defined operational bounds.

**Hardware Interaction and Abstraction (`src/`):**
This layer bridges the logical control systems to the physical environment.
*   **Hardware Abstraction Layer (HAL):** Shields the core logic from direct hardware specifics.
*   **Networking Tools:** Interfaces for communication and external service integration, including building RPC bridges and managing asynchronous pipes.

**Data and Context Management (`src/db/`, `src/utils/`):**
Managing persistent state and system context.
*   **Context Models:** Structures for defining organizational data, user groups, and state snapshots.
*   **System Utilities:** Tools for loading configuration (`template_loader`), managing external parameters (`ollama_params_manager`), and handling in-memory saving of state (`save_memory_tool`).

## 🛠 Setup Instructions

This project is designed to be run within a containerized environment.

### Prerequisites

*   Docker (for container operations)
*   Python 3.x

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/abdul54621/nexus-flow.git
    cd nexus-flow
    ```

2.  Build and run the environment using the provided Dockerfile:
    ```bash
    docker build .
    docker run <image_name>
    ```

For more detailed contributions guidelines and setup steps related to extending agent functionality, please consult `src/contributing_guide.py`.