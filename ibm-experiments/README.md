# IBM Quantum experiments

First iterations of the QTDA pipeline on IBM Quantum.

Suggested layout, one folder per iteration:

```
ibm-experiments/
  2026-xx-xx_iter01_<short-description>/
    circuit.py | notebook.ipynb
    run.md        # backend, qiskit version, shots, job IDs, date, observations
    raw/          # downloaded counts / results (JSON)
```

Do not commit API tokens. Job IDs are fine to publish.
