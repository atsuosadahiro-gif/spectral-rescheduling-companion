# The value of a second rescheduling opportunity in spectral testing

Atsuo Sadahiro · [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426) · [Hexagon 2612.03691v1](https://hexagonmath.org/2612.03691v1)

## What this companion checks

The paper compares one and two opportunities to revise a list of measurement times. Conditional on Lemma L, deterministic three-block tests have a cost advantage of at least 0.00024 over randomized two-block tests for every target in [0.099905, 0.100010]. The budget applies separately to every path and private seed. The result concerns a specific spectral testing problem.

## Files

- DIRAC-P5-v1-Hexagon-R2.zip is the unchanged local ZIP uploaded for Hexagon v1. It includes main.tex and the ancillary Python scripts and data. R2 denotes a file-size adjustment before submission. Hexagon records its own source-package digest.
- DIRAC-P5-v1.0.0-replay.zip contains the computational supplement, including C++ lower recurrences and the shell driver. Its README describes the different levels of verification. The two uploaded plan files are merged here, and grid.log is named grid.txt. All 1,881 plans match the uploaded data.
- SHA256SUMS lists the digests of both archives and their accompanying documentation.

## Reproduce

Verify the release files with `sha256sum -c SHA256SUMS`. Expand the replay ZIP into an empty directory. Run these commands from that directory.

1. `python3 -IB verify.py --example` checks the 10% example.
2. `sh replay.sh` checks the full target cover and projects the retained lower summaries using Python 3.12 and standard Unix utilities.
3. `JOBS=4 sh replay.sh full` also rebuilds the lower tables. Use Linux x86-64 with AVX-512F and AVX2, GNU C++17, OpenMP and at least 4 GiB of scratch space. The prior audit ran the heavy computations component by component. Reproducing their numerical outputs cannot exclude errors shared by the model and its implementation.

## Provenance and rights

OpenAI ChatGPT and Codex generated most of the manuscript and supported the computational work. The author checked and understood the objective and principal conditional conclusion. The detailed proofs and verification code have not been checked by the author. This is internal computer-assisted verification.

The source, verification code, data and documentation are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent of the author's rights. Please cite the paper and identify changes when reusing the material.
