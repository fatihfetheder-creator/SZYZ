# SZYZ
### Independent, hardware-agnostic robotic intelligence — research & development

SZYZ is the working name of an independent AI research and engineering project based in Türkiye. Our long-term objective is to build a licensable intelligence platform that can support robots from different manufacturers, with hardware-independent perception, reasoning, planning, and control.

SZYZ is **not a general-purpose chatbot**. Language capabilities are intended to support engineering communication, research coordination, task understanding, and capability development within a broader robotic intelligence system.

## Mission

- Develop an independent neural model, learning infrastructure, and model weights from scratch, without a dependency on third-party pretrained models or proprietary AI APIs as the core of the system.
- Enable a single robotic intelligence platform to adapt to different hardware and practical tasks.
- Improve learning and decision-making through measured experiments, simulation, and controlled validation.
- Keep physical robot operation subject to independent safety mechanisms.

## Current research prototype

The project is at an early research stage. A GPU-based foundational training prototype has been deployed on Modal. The following describes the experimental configuration reported on 17 December 2026; it is not a claim of a production-ready robot controller.

| Component | Experimental configuration |
| --- | --- |
| Working model | SZYZ-GPU-008 |
| Trainable parameters | 108,943,104 |
| Architecture | 14-layer Transformer |
| Tokenizer vocabulary | 16,384 |
| Collected source corpus | Approximately 2 GB, before final training-data accounting |
| Training environment | Cloud GPU infrastructure on Modal |
| Training monitoring | Throughput, progress and checkpoints |
| Observed throughput | Approximately 9,000 tokens/s during reported runs; not a verified sustained benchmark |

The team is evaluating foundational learning before making claims about generalization, language competence, or autonomous capabilities. Evaluation results will guide the next training stages, model capacity, and data requirements.

## Research architecture

```mermaid
flowchart TD
    D["Curated training corpus"] --> C["Central training coordination"]
    C --> G1["GPU worker A"]
    C --> G2["GPU worker B"]
    C --> G3["Additional GPU workers"]
    G1 --> A["Controlled model update aggregation"]
    G2 --> A
    G3 --> A
    A --> V["Evaluation and checkpointing"]
    V --> M["Integrated SZYZ model"]
    M --> S["Robotic simulation and task evaluation"]
    V --> C
```

*This diagram represents the planned distributed architecture, not an already operational multi-provider system.*

We plan to investigate low-communication distributed optimization inspired by [DiLoCo](https://arxiv.org/abs/2311.08105), with Modal as the central training and coordination environment. The objective is to test whether independently scheduled GPU workers can contribute to a shared model efficiently while preserving training quality.

## Development roadmap

| Research milestone | Status |
| --- | --- |
| Independent foundational model and initial GPU training infrastructure | Prototype deployed |
| Foundational training, held-out evaluation and language capability tests | In progress |
| Distributed GPU training pilot and comparison against single-GPU baselines | Planned |
| Progressive model and corpus scaling based on measured performance | Planned |
| Robotic perception, sensor fusion, task planning and simulation | Planned |
| Controlled capability improvement with independent validation | Research objective |
| Hardware adapters and independent safety controls | Planned |
| Cross-manufacturer deployment and licensing | Long-term objective |

Parameter growth will be guided by training outcomes, held-out evaluations, and the trade-off between quality, latency and computational cost. We do not assume that a larger model alone will solve the problem.

## Potential applications

Our initial application areas include autonomous window cleaning, automated vehicle washing, industrial cleaning, and factory operations. These are target use cases, not claims of deployed products or demonstrated physical robot performance.

## Infrastructure and research collaboration

Modal is currently the primary cloud computing environment for our training research. We welcome opportunities for technical collaboration and compute support to accelerate reproducible experiments, GPU scaling, and robotic simulation.

This public repository documents the project vision and selected development milestones. Proprietary source code, model weights, training data, credentials, and internal infrastructure are not published here. No open-source license is granted for the project implementation.

---
**Project status:** Early-stage independent R&D · Working name: SZYZ
