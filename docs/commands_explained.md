# Every command, explained piece by piece

A few basics first:
- A **command** is a program name followed by **options** (also called flags), which start with `-`.
- Many options take a **value**: `-f p53_af.pdb` means "the input file (`-f`) is `p53_af.pdb`".
- A `\` at the end of a line means "the command continues on the next line". It is only there to make long commands readable.
- `|` (pipe) sends the output of one command into the next one.
- `>` writes output into a file (replacing it); `>>` adds to the end of a file.

---

## Setup commands

```bash
conda create -n martini -c conda-forge python=3.11 gromacs -y
```
| Part | Meaning |
|---|---|
| `conda create` | Make a new, separate software environment (a clean "box" of programs) |
| `-n martini` | Call it `martini` |
| `-c conda-forge` | Download from the conda-forge channel (a community software store) |
| `python=3.11` | Install Python version 3.11 |
| `gromacs` | Install GROMACS, the simulation engine |
| `-y` | Answer "yes" automatically to the confirmation question |

```bash
conda activate martini
```
Switch into that environment. You must do this every time you open a new terminal; `(martini)` then appears at the start of the prompt.

```bash
pip install vermouth insane mdtraj "setuptools<81"
```
`pip` installs Python packages: **vermouth** (provides `martinize2`), **insane** (builds water boxes), **mdtraj** (calculates secondary structure), and an older **setuptools** that insane still needs.

---

## Getting the files

```bash
mkdir ~/p53 && cd ~/p53
```
`mkdir` makes a folder; `~` means your home folder; `&&` means "if that worked, then also..."; `cd` moves into the folder.

```bash
cp /mnt/c/Users/angel/Downloads/AF-P04637-F1-model_v6.pdb ~/p53/p53_af.pdb
```
`cp` = copy. First the source (the Windows Downloads folder, seen from Ubuntu at `/mnt/c/...`), then the destination with a new, shorter name.

```bash
grep " CA " p53_af.pdb | wc -l
```
| Part | Meaning |
|---|---|
| `grep " CA "` | Print only lines containing ` CA ` (the alpha-carbon atom; there is exactly one per amino acid) |
| `p53_af.pdb` | Search in this file |
| `\| wc -l` | Count the lines → number of amino acids (393) |

```bash
wget <URL>
```
Download a file from the internet into the current folder.

```bash
unzip martini_v300.zip
cp martini_v300/martini_v3.0.0.itp .
```
Unpack the zip, then copy the main force-field file into the current folder (`.` means "here").

---

## Step 4: martinize2 (atoms → beads)

```bash
martinize2 -f p53_af.pdb -x p53_cg.pdb -o topol.top -name p53 \
  -ff martini3001 -dssp -p backbone \
  -elastic -ef 700 -el 0.5 -eu 0.9 -eunit 94:292,325:356 \
  -id-regions 1:93 293:324 357:393 \
  -water-bias -water-bias-eps idr:0.5
```

**Input and output**

| Part | Meaning |
|---|---|
| `-f p53_af.pdb` | **Input**: the all-atom AlphaFold structure |
| `-x p53_cg.pdb` | **Output structure**: the coordinates of the beads |
| `-o topol.top` | **Output topology**: a small summary file. The real bead description is written to `p53_0.itp` |
| `-name p53` | Name the molecule `p53`. martinize2 adds `_0`, so it becomes `p53_0` |

**Force field and shape**

| Part | Meaning |
|---|---|
| `-ff martini3001` | Use Martini 3 (version 3.0.0.1) recipes to turn each amino acid into beads |
| `-dssp` | Work out which residues are helix, strand or coil (using mdtraj). This sets how stiff the backbone angles are in each region |
| `-p backbone` | Write **position restraints** for the backbone (BB) beads. They are only switched on when an `.mdp` file says `define = -DPOSRES` (our equilibration). The default strength is 1000 kJ/mol/nm² |

**Elastic network (springs that keep the folded domains folded)**

| Part | Meaning |
|---|---|
| `-elastic` | Turn the springs on |
| `-ef 700` | Spring strength: 700 kJ/mol/nm² (the standard Martini 3 value) |
| `-eu 0.9` | Upper cutoff: two backbone beads closer than **0.9 nm** in the starting structure get a spring; further apart, no spring |
| `-el 0.5` | Lower cutoff: only matters if you make springs weaker with distance (the `-ea`/`-ep` options, which we don't use). Here, pairs closer than 0.5 nm simply get the full-strength spring. It is the standard Martini 3 value, so we leave it |
| `-eunit 94:292,325:356` | Only make springs *within* residues 94–292 (DNA-binding domain) and *within* 325–356 (tetramerization domain). No springs in the tails, and none between the two domains, so they can move relative to each other |

martinize2 also skips springs between beads that are very close neighbours along the chain, because those are already joined by normal bonds.

**Disordered regions**

| Part | Meaning |
|---|---|
| `-id-regions 1:93 293:324 357:393` | Mark these residues as **intrinsically disordered**: the N-terminal region, the linker, and the C-terminal tail. martinize2 then gives them special Martini 3 settings for disordered proteins |
| `-water-bias` | Add a small extra attraction between the protein backbone and water. It does this by placing an invisible "virtual site" on each backbone bead. That is what the two `virtual_sites_*.itp` files are |
| `-water-bias-eps idr:0.5` | Strength of that extra attraction: 0.5 kJ/mol, and only for the disordered (`idr`) regions. Without it, plain Martini 3 makes disordered tails too sticky, and they collapse into a ball |

---

## Step 5: insane (the water box)

```bash
insane -f p53_cg.pdb -o system.gro -p insane.top -pbc cubic -d 3 -sol W -salt 0.15
```
| Part | Meaning |
|---|---|
| `-f p53_cg.pdb` | The bead model of p53 to put in the box |
| `-o system.gro` | Output: coordinates of everything (p53 + water + ions) |
| `-p insane.top` | Output: a basic list of how many of each molecule were added |
| `-pbc cubic` | Box shape: a cube. The box repeats forever in every direction ("periodic boundary conditions"), so there are no walls |
| `-d 3` | Keep p53 at least 3 nm away from its own copy in the neighbouring box |
| `-sol W` | Fill the space with Martini water beads (`W` = 4 water molecules) |
| `-salt 0.15` | Add 0.15 M (150 mM) NaCl. insane also adds extra ions automatically so the total charge is zero |

```bash
sed -i 's/NA+/NA /g; s/CL-/CL /g' system.gro
```
| Part | Meaning |
|---|---|
| `sed` | A find-and-replace tool |
| `-i` | Edit the file in place (save the changes into the same file) |
| `s/NA+/NA /g` | **s**ubstitute `NA+` with `NA ` (with a space, to keep the column widths), **g**lobally (every occurrence) |
| `;` | Then do a second replacement |
| `s/CL-/CL /g` | Same for chloride |

Why: insane calls the ions `NA+`/`CL-`, but the Martini 3 ion file calls them `NA`/`CL`. The names must match.

```bash
cat > system.top << 'EOF'
...lines...
EOF
```
"Write everything between the two `EOF` markers into the file `system.top`." (`cat` prints text; `>` sends it into a file; `<< 'EOF'` means "the text comes next, until a line saying `EOF`".)

```bash
grep -E "^(W|NA\+|CL-) " insane.top | sed 's/NA+/NA /; s/CL-/CL /' >> system.top
```
| Part | Meaning |
|---|---|
| `grep -E` | Search using a pattern |
| `"^(W\|NA\+\|CL-) "` | Lines that **start** (`^`) with `W`, `NA+` or `CL-` followed by a space: the water and ion counts |
| `\| sed ...` | Rename the ions as above |
| `>> system.top` | **Add** these lines to the end of `system.top` |

**What's inside `system.top`:**
- `#include "file.itp"`: "read the rules from this file". The order matters: the bead-type definitions (`martini_v3.0.0.itp`, then the virtual-site files) must come before any molecule that uses them.
- `[ system ]`: just a title.
- `[ molecules ]`: what is in the box and how many, **in the same order as in `system.gro`**.

---

## Steps 6–8: GROMACS

GROMACS commands always start with `gmx`, then a sub-program.

### `gmx grompp` (prepare)
```bash
gmx grompp -f em.mdp -c system.gro -p system.top -o em.tpr
```
| Part | Meaning |
|---|---|
| `grompp` | "GROMACS pre-processor": checks everything fits together and packs it into one run file |
| `-f em.mdp` | The **settings** (what kind of run, how long, temperature...) |
| `-c system.gro` | The **coordinates** to start from |
| `-p system.top` | The **topology** (ingredient list and rules) |
| `-o em.tpr` | Output: the packed **run input file** |

Extra options used in later steps:
| Part | Meaning |
|---|---|
| `-r em.gro` | (Step 7) The **reference positions** that the restrained backbone beads are tethered to |
| `-t eq.cpt` | (Step 8) Start from the **checkpoint** of equilibration, which includes the bead speeds, so the run continues smoothly |

### `gmx mdrun` (run)
```bash
gmx mdrun -deffnm md -v -nt 4
```
| Part | Meaning |
|---|---|
| `mdrun` | Run the simulation |
| `-deffnm md` | "Default file name": read `md.tpr` and write `md.gro`, `md.xtc`, `md.log`, `md.edr`, `md.cpt` |
| `-v` | Verbose: show progress and the expected finish time on screen |
| `-nt 4` | Use 4 CPU threads (cores), so the laptop stays usable |
| `-cpi md.cpt` | (Only when restarting) continue from the checkpoint file |

**Output files**
| File | What it is |
|---|---|
| `.gro` | Final coordinates (the last frame) |
| `.xtc` | Trajectory: the "movie", saved frames |
| `.trr` | Full-precision trajectory (only written by minimisation here) |
| `.edr` | Energies, temperature and pressure over time |
| `.log` | Run report, including the performance in ns/day |
| `.cpt` | Checkpoint, used to restart if interrupted |

### `gmx trjconv` (fix the movie for viewing)
```bash
gmx trjconv -s md.tpr -f md.xtc -o md_view.xtc -pbc mol -center
```
| Part | Meaning |
|---|---|
| `-s md.tpr` | Structure/topology information (so it knows which beads belong to p53) |
| `-f md.xtc` | Input trajectory |
| `-o md_view.xtc` | Output trajectory |
| `-pbc mol` | Put whole molecules back together if they were split across the box edge |
| `-center` | Keep the protein in the middle of the box |

---

## The `.mdp` settings files, line by line

### Shared by all three files (Martini 3 standard settings)
| Setting | Meaning |
|---|---|
| `cutoff-scheme = Verlet` | The modern, fast way GROMACS finds neighbouring beads |
| `nstlist = 20` | Update the list of neighbours every 20 steps |
| `coulombtype = reaction-field` | How charges interact (the standard for Martini) |
| `rcoulomb = 1.1` | Charges only "see" each other within 1.1 nm |
| `epsilon_r = 15` | Electrostatics are weakened (screened) by a factor of 15. This is Martini's way of accounting for the water's effect on charges |
| `epsilon_rf = 0` | Beyond the cutoff, treat the surroundings as a perfect conductor (standard for Martini) |
| `vdw_type = cutoff` | Attraction/repulsion between beads (van der Waals) is simply cut off at a distance... |
| `vdw-modifier = Potential-shift-verlet` | ...and shifted smoothly to zero at that distance, so there is no sudden jump |
| `rvdw = 1.1` | ...which is 1.1 nm |

### `em.mdp` (minimisation)
| Setting | Meaning |
|---|---|
| `integrator = steep` | "Steepest descent": move every bead downhill in energy. There is no time here, just tidying |
| `nsteps = 5000` | Do at most 5000 tidying steps |
| `emtol = 100` | Stop when the largest force on any bead is below 100 kJ/mol/nm |

### `eq.mdp` (equilibration)
| Setting | Meaning |
|---|---|
| `define = -DPOSRES` | Switch ON the backbone position restraints written by `-p backbone` |
| `integrator = md` | Real molecular dynamics (Newton's laws) |
| `dt = 0.01` | Time step of 0.01 ps = 10 fs (small, gentle start) |
| `nsteps = 100000` | 100,000 × 10 fs = 1 ns |
| `nstxout-compressed = 5000` | Save a frame to `.xtc` every 5000 steps |
| `nstenergy = 1000`, `nstlog = 1000` | Save energies / write to the log every 1000 steps |
| `tcoupl = v-rescale` | Thermostat type: keeps the temperature steady |
| `tc-grps = System` | Apply it to everything in the box together |
| `tau_t = 1.0` | How quickly the thermostat corrects the temperature (1 ps) |
| `ref_t = 310` | Target temperature: 310 K = 37 °C |
| `pcoupl = c-rescale` | Barostat type: adjusts the box size to reach the target pressure. Stable for starting runs |
| `pcoupltype = isotropic` | Scale the box equally in x, y and z |
| `tau_p = 4.0` | How quickly the pressure is corrected (4 ps) |
| `compressibility = 3e-4` | How "squashable" the system is (the standard Martini value, in bar⁻¹) |
| `ref_p = 1.0` | Target pressure: 1 bar (about 1 atmosphere) |
| `refcoord-scaling = all` | When the box changes size, move the restraint reference positions with it |
| `gen_vel = yes`, `gen_temp = 310` | Give every bead a random starting speed matching 310 K |

### `md.mdp` (production): only the differences from `eq.mdp`
| Setting | Meaning |
|---|---|
| (no `define`) | Restraints OFF, so p53 is free |
| `dt = 0.02` | 20 fs time step (the standard for Martini) |
| `nsteps = 5000000` | 5,000,000 × 20 fs = 100 ns |
| `nstxout-compressed = 5000` | A frame every 100 ps → 1000 frames |
| `pcoupl = parrinello-rahman` | A more accurate barostat for the real run |
| `tau_p = 12.0` | Pressure correction time used with Parrinello-Rahman in Martini |
| `gen_vel = no` | Do not make new random speeds; keep the ones from equilibration |
| `continuation = yes` | Tell GROMACS this run continues from a previous one |
