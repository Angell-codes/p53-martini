# Problems I ran into (and the fixes)

### 1. Windows paths don't work in Ubuntu
`cp "C:\Users\angel\Downloads\file.pdb"` fails. In WSL Ubuntu, the C: drive is at `/mnt/c/`, with forward slashes:
```bash
cp /mnt/c/Users/<name>/Downloads/AF-P04637-F1-model_v6.pdb ~/p53/p53_af.pdb
```

### 2. I downloaded the wrong p53 (an isoform)
`AF-P04637-9-F1...` is **isoform 9**, a shorter version. The canonical full-length protein is `AF-P04637-F1` (no `-9`). Check with:
```bash
grep " CA " p53_af.pdb | wc -l     # must be 393
```

### 3. `unzip` asks "replace ...?" for every file
The zip had already been extracted once. Type `A` (yes to all). Delete the useless `__MACOSX` folder afterwards.

### 4. `insane` crashes: `No module named 'pkg_resources'`
New versions of `setuptools` (81+) removed `pkg_resources`, which insane still uses. Fix:
```bash
pip install "setuptools<81"
```

### 5. martinize2 writes `p53_0.itp`, not `p53.itp`
With `-name p53`, martinize2 adds `_0` to the molecule name. Use `p53_0` in `system.top`.

### 6. Ion names don't match
insane names ions `NA+` and `CL-`; the Martini 3 ion file uses `NA` and `CL`. Fix the coordinate file:
```bash
sed -i 's/NA+/NA /g; s/CL-/CL /g' system.gro
```

### 7. Pasting a long block into the terminal got cut off
Part of a long `cat > file << 'EOF' ... EOF` paste was lost, and one `.mdp` file ended up containing another. If the prompt shows `>`, press **Ctrl+C**. Paste one file at a time, and check with `tail` and `wc -l`.

### 8. The run stopped (window closed, laptop slept)
Nothing is lost. GROMACS saves a checkpoint every 15 minutes:
```bash
gmx mdrun -deffnm md -v -cpi md.cpt
```

### 9. Files sent from the chat never reached my Downloads folder
I created the scripts directly in the terminal instead, with `cat > file << 'EOF' ... EOF`, pasting long files in 2–3 parts and checking the result with `wc -l` and `python -m py_compile file.py`.

### 10. PyMOL: the molecule disappears when zooming
The scroll wheel moves the **clipping plane**, not the zoom. Zoom with right-drag, and fix with `clip slab, 300`. To fit all frames: `zoom all, 20, state=0`.

### 11. PyMOL: `replace S,4,2  Error: you must first pick an atom`
Keys typed while the mouse is over the picture are treated as **builder shortcuts**. Click the `PyMOL>` command box before typing. If the Builder panel opens, click "Builder" again and run `mouse three_button_viewing`.

### 12. PyMOL: `invalid literal for int() ... '1.000000000000000000e+00'`
An older version of `analyze.py` saved residue numbers as decimals. Use `int(float(...))` when reading them, or re-run the fixed `analyze.py`.

### 13. Running two commands at once
PyMOL takes over the terminal it was started from. Open a second Ubuntu tab (the **+** button in Windows Terminal) for other commands.

### 14. Stopping and restarting a background run
`kill -INT <process number>` stops GROMACS cleanly (like Ctrl+C) and writes a checkpoint. Restart with `nohup gmx mdrun -deffnm md -cpi md.cpt > md_run.out 2>&1 &`.

### 15. A big difference between two single runs
My first WT vs K120R comparison looked like a large mutation effect. Repeat runs (with new random starting velocities) and a WT vs WT comparison showed it was chance. **Always run repeats before trusting a difference.**

### 16. Long straight lines across the movie (PyMOL)
Thick straight lines shooting across the picture, mostly in the stretched-out runs. Cause: PyMOL's `smooth` command handles periodic boundaries by itself, and because the stretched protein (~15 nm) is almost as long as the box (16 nm), it wrongly shifted some tail beads by a whole box length (160 Å). Fix: no smoothing in the movie script (`smooth p53_protein, 5, pbc=0` in PyMOL by hand). Checked on the real K120R trajectory: the largest gap between neighbouring backbone beads was 4.2 Å in the data, 160 Å after the default `smooth`, and 4.2 Å with `pbc=0`. Before finding this, I wrongly suspected the water-bias virtual sites and PyMOL's perspective view; removing the virtual sites and using an orthographic view are harmless, but they were not the cause. The trajectories and the analysis were never affected.
