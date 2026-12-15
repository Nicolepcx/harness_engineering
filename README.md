⭐ If you find this repository helpful, please consider giving it a ⭐ here on GitHub (click the star button in the top right corner) 
It's a quick way to show support for this openly available code. ⭐

![OReilly_logo_rgb.png](resources%2FOReilly_logo_rgb.png)

# Harness Engineering
This is the corresponding code for the book Harness Engineering: Optimization, Coordination, and Adaptive Agentic Systems.

## TOC
- Chapter 1 Why Harness Engineering Matters
- Chapter 2 The Harness as the Agent System Substrate
- Chapter 3 Skills, Instructions, Runtime Scaffolding, and Trust Boundaries
- Chapter 4 Long-Running Skills, Registries, and Controlled Evolution
- Chapter 5 Agent Identity: The Durable Boundary
- Chapter 6 The Action Surface: Tools, Sandboxes, and Capability Scoping 
- Chapter 7 Coordination as State: Why Multi-Agents Systems Fail at the Handoff Layer
- Chapter 8 Observability, Traces, and Harness Telemetry
- Chapter 9 Harness Optimization Patterns 
- Chapter 10 Learning the Harness: RL over Skills, Routes, and Signals
- Chapter 11 Teaching the Harness to Evolve: Skill Internalization and Latent Coordination
- Chapter 12 Governance, Trust Boundaries, and the Harness in Production

## Instructions and Navigation
All of the code is organized into folders. Each folder starts with `CH` followed by the chapter number. For example, CH01.
The notebooks are then organized as follows: `ch01_prompt_context_harness_progression.ipynb`, where `ch01` indicates the chapter
and `prompt_context_harness_progression` what is done in the notebook. 


## Repo structure

```
├── LICENSE
├── README.md             <- The top-level README for developers using this project.
├── CH01                  <- Per chapter folder with Jupyter notebooks.
    ├── [name].ipynb      <- Jupyter notebooks with naming as mentioned above.
├── CH02                  <- Per chapter folder with Jupyter notebooks.
...                       <- Same structure for all chapters.
├── utils                 <- Custom classes and functions and utility functions.
├── resources             <- Some miscellaneous resources.

```


## Running the Notebooks

Every notebook can be opened and run on Google Colab directly from the links below. Just click the **Open In Colab** badge next to the notebook you want to run.

### Chapter 1 — Why Harness Engineering Matters
| Notebook | Colab |
|---|---|
| Prompt & Context Harness Progression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch01/ch01_prompt_context_harness_progression.ipynb) |

### Chapter 2 — The Harness as the Agent System Substrate
| Notebook | Colab |
|---|---|
| Harness Components | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch02/ch02_harness_components.ipynb) |
| State Across Execution Boundaries | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch02/ch02_state_across_execution_boundaries.ipynb) |

### Chapter 3 — Skills, Instructions, Runtime Scaffolding, and Trust Boundaries
| Notebook | Colab |
|---|---|
| Skills as a Trust Boundary | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch03/ch03_skills_as_a_trust_boundary.ipynb) |
| Skills, Instructions & Runtime Scaffolding (JEV) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch03/ch03_skills_instructions_runtime_scaffolding_jev.ipynb) |
| Runtime Scaffolding: Judge–Verifier | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch03/ch03_skills_runtime_scaffolding_judge_verifier.ipynb) |
| Evaluation with Langfuse: Skills Split, Latency & Costs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch03/ch03_evaluation_langfuse_skills_split_latency_costs.ipynb) |

### Chapter 4 — Long-Running Skills, Registries, and Controlled Evolution
| Notebook | Colab |
|---|---|
| Agent Skill Registries | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch04/ch04_agent_skill_registries.ipynb) |
| Explicit Execution State | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch04/ch04_explicit_execution_state.ipynb) |
| Long-Running Skill State | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch04/ch04_long_running_skill_state.ipynb) |
| Long-Running Skill State (LangGraph) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch04/ch04_long_running_skill_state_langgraph.ipynb) |
| Skill Evolution | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch04/ch04_skill_evolution.ipynb) |

### Chapter 5 — Agent Identity: The Durable Boundary
| Notebook | Colab |
|---|---|
| Operational Identity | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch05/ch05_operational_identity.ipynb) |
| Actor Chains and Authority | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicolepcx/harness_engineering/blob/main/ch05/ch05_actor_chains_and_authority.ipynb) |

**External resources for Chapter 5**

The read-only agent experiment for this chapter has its own code, data and run records, so it lives outside this repo. See [ch05/book_ch05_README.md](ch05/book_ch05_README.md) for an overview and how to reproduce the numbers.

| Resource | Link |
|---|---|
| Experiment repository (code, scenarios, run records) | [Nicolepcx/read_only_agent_weight_space_programming](https://github.com/Nicolepcx/read_only_agent_weight_space_programming) |
| Dataset (edit weights, activation captures, full run records, ~24 GB) | [nicolepcx/read-only-agent-identity](https://huggingface.co/datasets/nicolepcx/read-only-agent-identity) |


