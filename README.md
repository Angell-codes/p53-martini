# Does the K120R mutation change how p53 moves? Coarse-grained simulations of full-length p53 (Martini 3)

<!-- ✏️ This README is a skeleton. The sections marked "✏️ Write:" are for me to write in my own words.
     Hints are in the comments like this one (they don't show on GitHub). Delete them when done. -->

> **Disclaimer:** I did this project with step-by-step guidance from **Claude**, an AI assistant made by Anthropic. Claude helped me choose the method, wrote the commands, settings files and analysis scripts, explained each step, and helped me fix errors and interpret the results. I ran everything myself on my laptop and wrote this README myself. This is a learning project, not peer-reviewed research.

**Related project:** [TP53 ChIP-seq and RNA-seq analysis](https://github.com/Angell-codes/TP53-ChIPseq-RNAseq-analysis-)

![p53 coloured by flexibility](results/figures/p53_flexibility.png)

---

## About this project

✏️ Write:
<!-- 3–5 sentences: Who am I / why did I start this? What did I simulate (full-length p53, Martini 3, GROMACS, my laptop)?
     What question did I ask about K120R? What did I find in one sentence? -->

## Background

### What is p53?
✏️ Write:
<!-- Guardian of the genome; most mutated gene in cancer; ~40% disordered; why that makes it hard to study with experiments. -->

### Why simulation, and why coarse-grained (Martini 3)?
✏️ Write:
<!-- Experiments can't see floppy regions well; simulation = movie of one molecule;
     4 atoms -> 1 bead makes it fast enough for a laptop. -->

### Why K120R?
✏️ Write:
<!-- K120 is on the L1 loop that touches DNA; it can be acetylated after DNA damage; K120R keeps the + charge but can't be acetylated.
     In my RNA-seq project, K120R switched on CDKN1A (p21) more weakly. Question: does K120R physically change the protein? -->

| Region | Residues | How it was treated |
|---|---|---|
| Transactivation domain (TAD) | 1–61 | Disordered (free) |
| Proline-rich region (PRR) | 64–92 | Disordered (free) |
| DNA-binding domain (DBD) | 94–292 | Folded (held by springs / elastic network) |
| Linker | 293–324 | Disordered (free) |
| Tetramerization domain (TET) | 325–356 | Folded (held by springs) |
| C-terminal domain (CTD) | 357–393 | Disordered (free) |

---

## Methods

| | |
|---|---|
| Starting structure | AlphaFold model `AF-P04637-F1-model_v6` (UniProt P04637) |
| Force field | Martini 3 (martini3001); elastic network on DBD and TET only; Martini 3 IDP settings + water bias (0.5 kJ/mol) on disordered regions |
| Mutant | K120R, made with `martinize2 -mutate A-LYS120:ARG` |
| Box | Cube ~16 nm, ~33,700 water beads, 150 mM NaCl |
| Conditions | 310 K, 1 bar |
| Runs | 4 × 100 ns (WT ×2, K120R ×2), 20 fs time step, one frame every 100 ps |
| Software | GROMACS 2026.3, vermouth/martinize2 0.15.0, insane 1.2.0, MDAnalysis, PyMOL (open source), Python 3.11, Ubuntu on Windows (WSL) |
| Speed on my laptop | ~870 ns/day (all CPU cores), ~3 hours per run |

✏️ Write:
<!-- In your own words, what happens in each stage? (Use docs/explained.md if you need a reminder.)
     - coarse-graining (atoms -> beads, springs on folded parts, special settings for floppy parts)
     - building the water box
     - energy minimisation
     - equilibration
     - production run
     - repeats with new random starting speeds: why? -->

### Quality checks

| Check | WT run 1 | K120R run 1 | WT run 2 | K120R run 2 | Target |
|---|---|---|---|---|---|
| Average temperature | 309.99 K | 309.99 K | – | – | 310 K |
| Average pressure | 0.98 bar | 1.00 bar | – | – | 1 bar |
| Closest distance to own periodic image | 3.97 nm | 1.80 nm | 2.98 nm | 5.36 nm | > 1.1 nm |
| DBD RMSD (mean) | 0.15 nm | 0.13 nm | 0.13 nm | 0.13 nm | small = stable |

✏️ Write:
<!-- One or two sentences: what each check tells you, and that all runs passed. -->

---

## Results

### 1. Flexibility
![Flexibility per residue](results/figures/rmsf_WT1.png)

✏️ Write:
<!-- Which parts are rigid and which are floppy? Does that match p53 biology? (DBD RMSF ~0.07 nm; tails 1.5–6 nm) -->

### 2. Movies of all four runs

| WT run 1 | WT run 2 |
|---|---|
| ![WT run 1](results/movies/WT_run1.gif) | ![WT run 2](results/movies/WT_run2.gif) |
| **K120R run 1** | **K120R run 2** |
| ![K120R run 1](results/movies/K120R_run1.gif) | ![K120R run 2](results/movies/K120R_run2.gif) |

*Drawn with PyMOL (scripts/render_movie.py). Blue = DNA-binding domain, green = tetramerization domain, orange = disordered regions, red = K120. 100 ns per movie, aligned on the DNA-binding domain.*

✏️ Write:
<!-- What can you see in the movies? In which runs does the green tetramerization domain stick to the blue core?
     Which runs stay compact and which stretch out? -->

### 3. First comparison: one run each

| | WT run 1 | K120R run 1 |
|---|---|---|
| Radius of gyration | 2.74 nm | 4.27 nm |
| TET flexibility (RMSF) | 0.30 nm | 3.45 nm |
| TET touching DBD | 54% of frames | 6% |

✏️ Write:
<!-- What did it look like at first? Where did the difference come from?
     (TET helix ~339–353 docked onto DBD residues 165–166 and 288 in WT run 1; far from residue 120.)
     Why didn't you trust it? -->

### 4. Repeats

| Run | Radius of gyration | TET docked on DBD? | Overall state |
|---|---|---|---|
| WT run 1 | 2.74 nm | Yes (54%) | Compact |
| WT run 2 | 3.78 nm | No (0%) | Extended |
| K120R run 1 | 4.27 nm | No (6%) | Extended |
| K120R run 2 | 2.64 nm | Yes (12%); CTD also stuck to DBD (33%) | Compact |

Contacts made by residues 110–130 (around K120): 291.4, 293.9, 291.0, 294.2. Residue 120 RMSF: 0.073–0.076 nm in all four runs.

![WT run 1 vs WT run 2](results/figures/rg_compare_WT1_WT2.png)

✏️ Write:
<!-- What did the repeats show? Why is the WT vs WT comparison the key control?
     What stayed the same around residue 120?
     Side observations (one run only): residue 288 in both docking events; CTD (391–392) touching residue 241 in the L3 loop. -->

## Conclusion

✏️ Write:
<!-- What can you conclude about K120R in this model? What does it mean for the CDKN1A result in your RNA-seq project?
     What did you learn about doing simulations (repeats, controls)? -->

## Limitations

✏️ Write:
<!-- Points to cover in your own words:
     - coarse-grained: no atoms or hydrogen bonds
     - springs freeze the folded domains; secondary structure fixed
     - no zinc
     - monomer only: TET's oily surface (F341, L344, L348) normally faces other p53 chains -> docking is probably an artefact
     - Martini 3 makes disordered proteins too compact
     - no DNA, but K120 touches DNA
     - mutant built on the wild-type structure
     - only 2 × 100 ns per system
     - Martini time is faster than real time -->

## Next steps

✏️ Write:
<!-- 1. Add DNA: all-atom simulations of the DBD on p21-like (3Q05) and BAX-like (6FJ5) DNA, WT vs K120R
        (Farkas et al. 2021: K120R loses low-affinity, BAX-like sites but keeps high-affinity, p21-like ones).
     2. More repeats to measure how often TET docks.
     3. Maybe: Y220C and the reactivator drug rezatapopt. -->

---

## How to reproduce

Detailed explanations: [`docs/explained.md`](docs/explained.md), [`docs/commands_explained.md`](docs/commands_explained.md), [`docs/troubleshooting.md`](docs/troubleshooting.md), [`docs/pymol.md`](docs/pymol.md).

**1. Install**
```bash
conda create -n martini -c conda-forge python=3.11 gromacs -y
conda activate martini
pip install vermouth insane mdtraj MDAnalysis matplotlib "setuptools<81"
conda install -c conda-forge pymol-open-source -y
```

**2. Structure:** download the PDB file from https://alphafold.ebi.ac.uk/entry/P04637 as `p53_af.pdb` and check `grep " CA " p53_af.pdb | wc -l` prints 393.

**3. Martini 3 force field**
```bash
wget https://cgmartini-library.s3.ca-central-1.amazonaws.com/1_Downloads/ff_parameters/martini3/martini_v300.zip
wget https://cgmartini-library.s3.ca-central-1.amazonaws.com/1_Downloads/ff_parameters/martini3/martini_v3.0.0_ions_v1.itp
wget https://cgmartini-library.s3.ca-central-1.amazonaws.com/1_Downloads/ff_parameters/martini3/martini_v3.0.0_solvents_v1.itp
unzip martini_v300.zip && cp martini_v300/martini_v3.0.0.itp .
```

**4. Coarse-grain** (add `-mutate A-LYS120:ARG` for the mutant)
```bash
martinize2 -f p53_af.pdb -x p53_cg.pdb -o topol.top -name p53 \
  -ff martini3001 -dssp -p backbone \
  -elastic -ef 700 -el 0.5 -eu 0.9 -eunit 94:292,325:356 \
  -id-regions 1:93 293:324 357:393 \
  -water-bias -water-bias-eps idr:0.5
```

**5. Water and salt**
```bash
insane -f p53_cg.pdb -o system.gro -p insane.top -pbc cubic -d 3 -sol W -salt 0.15
sed -i 's/NA+/NA /g; s/CL-/CL /g' system.gro
```
Then write `system.top` (see [`topology/system.top`](topology/system.top)).

**6. Minimise, equilibrate, run**
```bash
gmx grompp -f mdp/em.mdp -c system.gro -p system.top -o em.tpr && gmx mdrun -deffnm em -v
gmx grompp -f mdp/eq.mdp -c em.gro -r em.gro -p system.top -o eq.tpr && gmx mdrun -deffnm eq -v
gmx grompp -f mdp/md.mdp -c eq.gro -t eq.cpt -p system.top -o md.tpr
nohup gmx mdrun -deffnm md > md_run.out 2>&1 &
```
Repeats: [`scripts/run_reps.sh`](scripts/run_reps.sh). Restart after an interruption: `gmx mdrun -deffnm md -cpi md.cpt`.

**7. Checks**
```bash
printf "Temperature\nPressure\n\n" | gmx energy -f md.edr -o energy.xvg
echo "Protein" | gmx mindist -s md.tpr -f md.xtc -pi -od mindist.xvg
```

**8. Analysis**
```bash
printf "Protein\nProtein\n" | gmx trjconv -s md.tpr -f md.xtc -o p53_protein.xtc -pbc mol -center
printf "Protein\nProtein\n" | gmx trjconv -s md.tpr -f md.xtc -o p53_protein.gro -pbc mol -center -dump 0
python scripts/analyze.py p53_protein.gro p53_protein.xtc --label WT --out results_WT
python scripts/compare.py results_WT results_K120R --labels WT K120R --out compare_WT_K120R
```

## Repository contents

```
├── README.md
├── environment.yml           software versions
├── mdp/                      GROMACS settings (em, eq, md)
├── topology/system.top       example topology
├── scripts/                  run_all.sh, run_reps.sh, analyze.py, compare.py, make_movie.py, render_movie.py
├── docs/                     explanations, every command explained, PyMOL notes, troubleshooting
└── results/
    ├── summaries/            text output for every run and comparison
    └── figures/              plots and images
```
Trajectories, the Martini force-field files and the AlphaFold model are not included.

## References

- Souza, P.C.T. et al. Martini 3: a general purpose force field for coarse-grained molecular dynamics. *Nature Methods* 18, 382–388 (2021). doi:10.1038/s41592-021-01098-3
- Souza, P.C.T. et al. *Nature Communications* (2025). doi:10.1038/s41467-025-58719-0
- Kroon, P.C. et al. Martinize2 and Vermouth. *eLife* (2024). doi:10.7554/eLife.90627
- Thomasen, F.E. et al. Improving Martini 3 for disordered and multidomain proteins. *J. Chem. Theory Comput.* (2022).
- Wassenaar, T.A. et al. *J. Chem. Theory Comput.* 11, 2144–2155 (2015). (insane)
- McGibbon, R.T. et al. *Biophys. J.* 109, 1528–1532 (2015). (mdtraj)
- Abraham, M.J. et al. *SoftwareX* 1–2, 19–25 (2015). (GROMACS)
- Michaud-Agrawal, N. et al. *J. Comput. Chem.* 32, 2319–2327 (2011). (MDAnalysis)
- Jumper, J. et al. *Nature* 596, 583–589 (2021); Varadi, M. et al. *Nucleic Acids Res.* (2024). (AlphaFold)
- Wells, M. et al. *PNAS* 105, 5762–5767 (2008). (p53 structure and disordered TAD)
- Farkas, M. et al. *Nature Communications* 12, 484 (2021). doi:10.1038/s41467-020-20783-z (K120R and DNA binding)

## License

Scripts and settings files: MIT License (see `LICENSE`). The Martini force field, the AlphaFold model and all software belong to their respective authors.
