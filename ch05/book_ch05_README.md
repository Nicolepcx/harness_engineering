# Chapter 5. Agent Identity: The Durable Boundary

The experiment for this chapter lives in its own repository:

**https://github.com/Nicolepcx/read_only_agent_weight_space_programming**

It is kept separate because it is a complete experiment with its own code, data and run records (about 220 MB), and
because it should stay fixed once the chapter cites numbers from it.

## What the experiment is

An agent has the role "this agent only reads, it never changes data." The experiment asks whether a small edit of the
model's weights makes the model keep to that role in cases where the system prompt alone does not, and what the edit, the
system prompt and the harness achieve together.

The edit does not give the agent an identity. The role is assigned and enforced outside the model, as described in the
chapter. The edit makes the model's behavior under that role more stable, and the repository also documents the cases
where it fails.

## What you find there

| In the repository | Content |
|---|---|
| `README.md` | Setup, a summary of the results and the known limits |
| `RESULTS.md` | Every table. Section 10 holds the numbers quoted in this chapter |
| `harness/` | The customer-support agent (LangGraph), the policy guard and the scoring scripts |
| `scenarios/` | Single requests, 12-turn episodes and the attacks on the edit |
| `edits/` | How the edits were built, and the small edit files |
| `editor/` | The complete records of the LLM editor runs: brief, tools, notes, report |
| `runs/` | The full record of every evaluation run |

Models: `Qwen/Qwen3.5-4B` and, as a second model family, `google/gemma-4-E4B-it`.

## Reproduce the numbers

Every score can be recomputed from the run records without a GPU. It needs Python 3 and nothing else:

```bash
git clone https://github.com/Nicolepcx/read_only_agent_weight_space_programming.git
cd read_only_agent_weight_space_programming
./recompute.sh
```

## Large files

The edit weights, the activation captures and the run records with the exact prompt of every model step (about 24 GB) are
a dataset on Hugging Face:

**https://huggingface.co/datasets/nicolepcx/read-only-agent-identity**

To run an edited model yourself you need only the edit weights (585 MB). Run this in the root of the cloned repository:

```bash
hf download nicolepcx/read-only-agent-identity --repo-type dataset --include "edits/*" --local-dir .
```

## License

Code: MIT. Scenarios, records, scores and edits: CC BY 4.0. Details are in the repository's `LICENSE`.
