# Electro-Optic Mach-Zehnder Modulator in PhotonForge: the Precision with Light version

**Precision with Light, PhotonForge Series, Episode 4 (companion notebook)**

Based on the PhotonForge documentation example *Electro-Optic Mach-Zehnder Modulator* (Flexcompute), which designs a thin-film lithium niobate (TFLN) modulator on the open-source LNOI400 PDK from Luxtelligence. The example follows the work of Ying Li *et al.*, ACS Omega 2023, 8, 9644, but on a different technology, so exact agreement is not expected.

**What this version adds.** (1) A **prediction before simulation**: the Vπ·L that perfect field overlap would give, so you can see what the simulated number means. (2) The **overlap factor** that links the two. (3) The **arm length** needed for a target drive voltage. (4) A **velocity-matching** estimate of the bandwidth limit from the solver data. (5) A switch that keeps the two expensive FDTD cells **off by default**.

**Cloud cost, cell by cell.** Cells tagged `cloud` use Tidy3D credits; everything else runs locally.

| Step | Cloud jobs | Default |
|---|---|---|
| Optical waveguide mode solve | 1 | on |
| RF transmission-line mode solve (with impedance) | 1 | on |
| Combined MZM cross-section mode solve | 1 | on |
| Perturbed optical mode solves for Vπ·L | 2 (5 with `FULL_SWEEP = True`) | 2 |
| Taper FDTD | 1 | **off** (`RUN_FDTD`) |
| Y-splitter FDTD | 1 | **off** (`RUN_FDTD`) |

The documentation runs five perturbed solves but only the two end points enter the result; the other three only draw the linearity plot. Set `FULL_SWEEP = True` to reproduce that plot.

**Requirements.** A Flexcompute/Tidy3D account and API key, and a Colab or local Jupyter session.

*Status of this notebook:* the structure, the layout, the export, the mesh-override and perturbed-medium calls and the NumPy cells were checked offline against the installed packages. The cloud cells follow the documentation example's calls but were not executed in preparing this notebook.
