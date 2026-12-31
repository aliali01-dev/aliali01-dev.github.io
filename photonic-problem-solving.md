# Photonic fusion: problem-solving and mesh-efficiency notes

Ali Mohamed Ali · San José State University · 31 December 2026

## What we are after

Develop a surrogate connecting fabrication-induced geometry changes in silicon directional couplers to changes in fusion detection probabilities and conditional surviving states:

**Geometry → complex optical response → fusion probabilities and surviving states.**

This is a simulation-based study. Chip fabrication measurements and measured fabrication-distribution statistics have not been established. My contribution is to define the geometry study, review physical modes and results, choose checks with my advisor, and interpret the logic model. The portfolio's tools-and-contribution statement describes the assistance used.

## Why change the mesh policy?

Long calculations and large saved mode bases made uniformly detailed sampling expensive. I chose to keep fine sampling where the fields and material interfaces require it, then test coarser sampling farther away. This is an efficiency decision tied to the outputs we need, not a new general convergence campaign.

R27 uses two 470 nm-wide silicon rails, 220 nm height, a 200 nm gap and a 6.1 µm parallel section. The controlled pair holds the saved geometry/materials, wavelength, solver window, boundaries, grading, CVCS, physical port planes, 32 cells per S-bend and 50 calculated/retained modes fixed.

| Item | Matched reference | Candidate |
|---|---|---|
| Fine dy/dz targets near cores, interfaces, corners, gap and nearby tails | 10/10 nm | 10/10 nm |
| Background dy/dz targets | 20/20 nm | 40/40 nm |
| Fine-box x/y/z spans | 126.1/11.07/0.82 µm | Same |
| Preview transverse grid | 1429 × 379 = 541,591 cells | 1273 × 236 = 300,428 cells |
| Status recorded 31 December | Reference calculation launched | Preview prepared; comparison pending |

The candidate has **44.53% fewer preview transverse cells**. Runtime and peak-memory reductions have not yet been measured for the completed pair. Preparation, engine calculation, saving and export costs should be recorded separately.

The fine box occupies approximately **7.741% of the cross-sectional window area**. This is not its fraction of the cell count. Cartesian mesh lines extend outside the box, and grading produces intermediate spacings and rectangular cells with unequal y/z sizes. A whole-grid cell-size histogram has not yet been verified.

There was no completed R27 result with the same fine footprint, 32 bend cells and 50 calculated/retained modes available for this comparison. The 10/20 reference is a one-time qualification cost. Comparing the 10/40 result directly with the older pilot would mix several numerical changes. A suitable saved matched reference should be reused whenever available.

## What will let us reuse 10/40?

Compare the complex matrices in a common physical port frame. Keep raw powers, individual aligned phases and power-balance residuals. Do not fit away arbitrary phase changes or force power conservation.

| Output-preservation check | Agreed project screen |
|---|---|
| Each through/cross power and forward total, both inputs | Change ≤ 0.1 percentage point |
| Cross-minus-through phase after physical port alignment | Change ≤ 1° |
| Every one of the ten detection-record probabilities and total success | Change ≤ 0.01 percentage point |
| Each accepted conditional surviving state | Agreement fidelity ≥ 0.9999, including both-coupler and mixed cases |

These are project choices for preserving the required predictions, not universal tolerances or a proof of absolute accuracy. Agreement between two calculated conditional states is different from fidelity to an ideal gate.

If the pair passes, reuse the 10 nm near-guide / 40 nm distant-background policy for compatible geometries. Check the actual fine-region coverage, generated grid, physical port modes and resources for each geometry. Do not freeze the fine-box area at 7.741% or repeat both complete calculations for every small perturbation. The existing nominal R01 30-mode exception remains documented separately.

## Other decisions made during the study

- **Power balance:** A total close to 100% does not establish the splitting ratio or phase. Check individual complex coefficients and the fusion outputs they produce.
- **Physical modes:** Identify a port mode from its field pattern, polarization and localization. Numerical mode labels can change after a mesh update.
- **Phase references:** Align physical fields before complex comparisons. Preserve raw phases and check which phase combinations matter in the specified circuit; do not assume the same invariances in a different circuit.
- **Controlled comparisons:** Separate fixed-geometry numerical changes from fabrication-induced geometry changes. Keep surrogate prediction error separate from both.
- **Study priorities:** Start with nominal and representative extreme geometries. Select interior and combined-variation cases before fitting and keep them out of training for independent validation.
- **Resources and reproducibility:** Use one visible MODE workflow within the shared-server memory allocation. Preserve native inputs, full-precision matrices and linked phase references. Export small matrices before expensive field operations and state what remains unverified.

The R26 saved-port-field issue remains unresolved and was referred to Ansys support. The R27 background comparison is pending. Neither issue is presented here as solved, and the surrogate is not presented as experimentally validated.

## Scope of the evidence

The earlier pilot values and solver screenshots remain historical simulation evidence on the [photonic-fusion case study](photonic-fusion.html). They are not fabricated-chip measurements or newly completed R27 results. The present notes record the reasoning behind the next calculation and the conditions for adopting a cheaper mesh.
