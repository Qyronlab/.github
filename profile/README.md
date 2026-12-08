# Qyronlab — sealed quantum runs and re-checkable records

The research repository presents a sealed plan, a measurement, a recomputation, or a disagreement about one of those. What a result
does not certify is written next to it.

## Sealed runs on public quantum processors

Explore published sealed plans, measurements and reveals in `sealed-runs/`; individual folders document their evidence and limits.
The results board lists runs and verdicts.

Start at the [research repository](https://github.com/Qyronlab/qyronlab) (`sealed-runs/`, `data/results.json`).

## Seat verification records

A permanent, citable record that the second signature of a seal — its *qubit seat* — was checked: which bytes, with which keys,
what each check returned, and what the record does **not** prove. Anyone can re-run every check offline.
Labelled *dual-signature ready / seat verified*, never "quantum-safe".

Read [`verification/`](https://github.com/Qyronlab/qyronlab/tree/main/verification) for the record format and the offline checks.

## Random-number reference module

A reference module for quantum random numbers with an independent checker for the buyer and a break test of planted faults.
See [`tools/qrng/`](https://github.com/Qyronlab/qyronlab/tree/main/tools/qrng).

## Research room

File a claim, an objection or a blind recheck as an issue; a recheck that fails to reproduce a number counts.
See [`CONTRIBUTING.md`](https://github.com/Qyronlab/qyronlab/blob/main/CONTRIBUTING.md).

## Recompute anything

Re-checking requires the published inputs and the dependencies specified by each tool. The QRNG checker requires the `cryptography` package; see its README for full and partial signature-checking modes. Each GitHub release is archived on Zenodo with a DOI.

Zynko, the deterministic computation line, is part of Qyronlab: [github.com/Zynkoworld](https://github.com/Zynkoworld).

[qyronlab.com](https://qyronlab.com) · contact@qyronlab.com
