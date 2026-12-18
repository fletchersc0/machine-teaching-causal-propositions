# Divergent Teaching Optima and Near-Optimal Compromises for Causal Structures and Propositions

**Fletcher Scott, Danula Hettiachchi, Damiano Spina and Lauren Saling**  
RMIT University

[Download the code and simulation data](https://github.com/fletchersc0/machine-teaching-causal-propositions/raw/refs/heads/main/Machine_Teaching_Research_Materials.zip) · [ADM+S poster](https://adms-symposium.com/wp-content/uploads/2026/11/Machine-Teaching.pdf) · [Poster references](References.txt) · [Citation](CITATION.cff)

## Can one lesson teach both a causal graph and its consequences?

A learner who knows the causal graph can answer all 24 questions in this study. Conversely, the answers to just six direct-cause questions specify the graph. Do the same observations best prepare a learner for either task?

Consider a teacher choosing eight observations from a pool of 32. For each of 19,935 causal systems, we compared the lessons that minimise graph half-Brier loss with those that minimise average Brier loss across all 24 questions. A strict conflict means the two sets of optimal lessons have no lesson in common. A compromise allows the loss on each task to exceed its own minimum by at most .005.

| Simulated learner | No common optimum | One lesson within .005 of both optima |
|---|---:|---:|
| Exact Bayes | 9,630 (48.31%) | 17,943 (90.01%) |
| Soft MDL | 3,366 (16.88%) | 19,299 (96.81%) |

The last column includes exact matches. For Exact Bayes, 7,638 of the 9,630 systems with a strict conflict still admit a compromise at this tolerance.

## Reproduce the results

Download the [research materials ZIP](Machine_Teaching_Research_Materials.zip) and extract it. Open a terminal in the extracted directory containing `reproduce.py`. In a fresh Python 3.12 environment, run

```sh
python -m pip install -r requirements.txt
python reproduce.py --out build/quick
```

The quick check rebuilds 18 CSV files, a worked example and all nine figures as SVGs. Open `build/quick/report.json` to see which checks ran. Use a new output directory for each run. The optional comparisons with the unpublished Word documents are skipped.

| In the extracted folder | What to look for |
|---|---|
| `docs/Reproduction.md` | Instructions for the quick check, simulations, optimisation, artwork and Lean proofs |
| `docs/Results.md` | Source calculations for individual figures, tables and claims |
| `docs/Verification.md` | Checks performed, numerical tolerances and limits |
| `src/` and `experiments/` | Learners, teaching algorithms and experimental implementations |
| `verification/data/` and `verification/outputs/` | Compact simulation data and expected results |
| `verification/data/formal/` | Lean 4.34.1 project and theorem inventory |
| `data/README.md` | Provenance and additional inputs needed for extended checks |

The compact data support reconstruction of the model catalogue, the historical selection and ordering experiments, and the cumulative optimisation through eight observations. Some extended checks use the original research archives, which are separate from this download.

## From the poster to the paper

The original [ADM+S poster](https://adms-symposium.com/wp-content/uploads/2026/11/Machine-Teaching.pdf) compared greedy teaching procedures. The paper distinguishes a conflict between objectives from the cost of a greedy search and the choice between equally good lessons. It also examines evidence supply, memory constraints and the teacher’s knowledge of stochastic learner updates.

The four learners on the poster correspond to Exact Bayes (II), Soft MDL (SE), Window 4 (R4) and Neurath’s Ship (RG). The [numbered reference list](References.txt) covers poster citations 1–13.

## Citation and permissions

Please cite the paper and identify the version of the research materials used. This repository grants no additional reuse licence. See [permissions](PERMISSIONS.md) or contact [Fletcher Scott](mailto:fletcher.scott@student.rmit.edu.au).
