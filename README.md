# Reversible Quantum Circuits for Single-Deletion Verification

Code and data for the paper **"Resource-Efficient Reversible Quantum Circuits for Single-Deletion Verification via Tree Reduction"** by Sajad Fathi Hafshejan (University of Lethbridge).

The circuits decide the single-deletion predicate F(c, x): whether a received word `x` of length n−1 can be obtained from a candidate codeword `c` of length n by deleting exactly one symbol. The decision is written into one output qubit, and every ancilla is returned to |0⟩, so the verifier can run coherently inside a larger quantum algorithm such as Grover search over candidates.

## Architectures

| Name in code | Paper | Idea |
|---|---|---|
| `direct` | Direct baseline | One flag per deletion hypothesis, then an OR tree |
| `sequential` | Sequential scan | Linear prefix/suffix scan |
| `balanced` | Balanced scan | Out-of-place reversible Blelloch scan |
| `block` | Block scan | Blocks of size B, about √n optimal |
| `hier` | Hierarchical scan | Two-level block scan |
| `tree` (`tree_verifier.py`) | Tree reduction | Interval summaries (A, B, F) merged as upper-triangular Boolean matrices |

Each one uses compute, copy, and uncompute (Bennett), so all work qubits return to zero.

## Repository layout

```
src/
  benchmark.py              scan-based architectures and all scan experiments
  benchmark_default_svd.py  first-pass version, identical except MPS uses the default SVD (no mps_lapack)
  tree_verifier.py          tree-reduction circuit builder
  tree_experiments.py       tree experiments (validate, phase, resources, route, noise)
  check_tree_results.py     completeness check for tree result CSVs
  resume_noise.py           resumes interrupted n=128 noise runs (seeds 4, 6, 13)
  nearmiss.py               near-miss false-acceptance study (one flipped received bit)
  run.slurm, submit_all.sh            Compute Canada jobs, scan experiments
  run_tree.slurm, submit_tree.sh      Compute Canada jobs, tree experiments
  resume_noise.slurm                  resume job for the noise runs
analysis/
  make_figures.py           regenerates every figure in the paper from data/
data/
  scan/       CSV results of the scan-based experiments (the paper's results)
  tree/       CSV results of the tree experiments
  nearmiss/   near-miss false-acceptance results (n = 32, p = 1e-3)
  environment/pip_freeze.txt   exact package environment of the runs
  environment/tree_code.sha256 hashes of the code files used for the tree runs
```

## Requirements

Python 3.11, Qiskit 2.5.0, and Qiskit Aer 0.17.2. Results were produced with these exact versions, and `run_tree.slurm` checks for them.

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Reproducing the figures from the archived data

This needs only matplotlib and takes a few seconds:

```bash
python analysis/make_figures.py data/scan data/tree figures/
```

## Re-running the experiments

All Python scripts are run from `src/` and write to `src/results/`.

Quick local checks:

```bash
cd src
python benchmark.py validate  --n 3 --output results/validate_3_0.csv
python benchmark.py resources --n 8 --output results/resources_8_0.csv
python tree_experiments.py validate --n 5 --output results/tree_validate_5_0.csv
python nearmiss.py tree results/nearmiss_tree.csv
```

Tasks in `benchmark.py`: `validate`, `resources`, `route`, `noise`, `dna`, `grover`, `phase`.
Tasks in `tree_experiments.py`: `validate`, `phase`, `resources`, `route`, `noise`.
Common options: `--n`, `--seed`, `--shots`, `--output`.

Full campaign on a SLURM cluster (Compute Canada / Digital Research Alliance). Set `QISKIT_ENV` to your virtual environment, and add `#SBATCH --account=...` if your cluster requires it:

```bash
cd src
bash submit_all.sh               # scan experiments (validation first, then the rest)
bash submit_tree.sh --with-noise # tree experiments
python check_tree_results.py --results results --with-noise
```

### Experiment sizes

- **Validation:** exhaustive over all candidate and received pairs. Covers n = 2, 3, 4, 5, 8 for the scans and n = 2 to 9 for the tree, with both initial output values, and checks that the candidate is preserved and every work qubit is clean.
- **Resources:** n = 8 to 8192 (powers of two). Exact gate and qubit counts are checked against the closed-form formulas.
- **Routing:** heavy-hex coupling graph, n = 64 to 512, 20 transpiler seeds per configuration.
- **Noise:** n = 32, 64, 128, with 20 paired instance seeds, positive and negative cases, six two-qubit error rates, and 1024 shots each. Uses the matrix-product-state simulator with `mps_lapack=True`.

## Note on the first-pass noise runs

The first pass of the scan noise study used Aer's default SVD (`benchmark_default_svd.py`). The resubmitted runs and all tree runs used `mps_lapack=True` (`benchmark.py`). This is the only difference between the two files.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`).

## License

MIT; see `LICENSE`.
