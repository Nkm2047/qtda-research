# qtda-research

Companion repository for my thesis / paper on **(fault-tolerant) Quantum Topological Data Analysis (FT-QTDA)**.

It collects the research trail behind the manuscript: the first iterations on IBM Quantum hardware and simulators, the code used for the experiments, results, and working notes. The manuscript itself is developed separately and will be linked here on publication.

> Status: work in progress. Code and results will be finalized and tagged with a release matching the published thesis / paper.

## Structure

| Folder | Contents |
|---|---|
| `ibm-experiments/` | First iterations on IBM Quantum (Qiskit): circuits, backends, job IDs, raw outputs |
| `notebooks/` | Exploratory Jupyter notebooks |
| `src/` | Reusable code (complex construction, boundary operators, Betti-number estimation) |
| `results/` | Processed data and figures used in the thesis / paper |
| `notes/` | Reading notes, tasks and ideas |
| `references.md` | Bibliography (links, no third-party PDFs) |

## Reproducibility

- Record the Qiskit version, backend name, shot count and date for every IBM run (see `ibm-experiments/README.md`).
- **Never commit IBM Quantum API tokens.** Load them with `QiskitRuntimeService()` from your saved account or from a local `.env` file. Both are git-ignored.

## Citation

Citation details will be added once the thesis / paper is published.
