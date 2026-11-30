# Viewing the simulation in PyMOL

Install (once): `conda install -c conda-forge pymol-open-source -y`

### 1. A "steady camera" movie (aligned on the DNA-binding domain)
In Ubuntu:
```bash
printf "r 94-292 & a BB\nq\n" | gmx make_ndx -f p53_protein.gro -o dbd.ndx
printf "r_94-292_&_BB\nSystem\n" | gmx trjconv -s p53_protein.gro -f p53_protein.xtc -n dbd.ndx -fit rot+trans -o p53_movie.xtc
pymol p53_protein.gro
```

### 2. Load the trajectory and colour by domain
Type in the `PyMOL>` box (click it first, or PyMOL treats key presses as builder shortcuts):
```
load_traj p53_movie.xtc, p53_protein
hide everything
remove name CA
alter all, vdw=2.4
alter name BB, name="CA"
set ribbon_trace_atoms, 1
set ribbon_width, 5
show ribbon, name CA
show spheres, name CA
set sphere_scale, 0.5
color orange, name CA
color blue, name CA and resi 94-292
color green, name CA and resi 325-356
smooth p53_protein, 5, pbc=0
set orthoscopic, 1
zoom all, 20, state=0
clip slab, 300
```
- Orange = disordered regions, blue = DNA-binding domain, green = tetramerization domain.
- `remove name CA` deletes the invisible water-bias virtual sites, which are also called `CA`. They are not bonded to anything, so `trjconv -pbc mol` can leave them in the next periodic box, and the tube then shoots across the screen. Do this **before** the rename.
- `alter name BB, name="CA"` renames the Martini backbone beads so PyMOL can draw a tube through them.

### 3. Labels
```
set label_size, 16
set label_color, white
set float_labels, on
set label_position, (0, 3, 15)
label name CA and resi 1, "N-terminus"
label name CA and resi 393, "C-terminus"
label name CA and resi 190, "DNA-binding domain"
label name CA and resi 330, "Tetramerization"
label name CA and resi 30, "TAD"
label name CA and resi 370, "CTD"
color red, name CA and resi 120
set sphere_scale, 1.5, name CA and resi 120
label name CA and resi 120, "K120"
```

### 4. Colour by flexibility (RMSF from analyze.py)
One line at a time (`/` runs a line as Python):
```
/import csv
/d = {int(float(r["resid"])): float(r["rmsf_nm"]) for r in csv.DictReader(open("/home/<user>/p53/results_WT/rmsf.csv"))}
/cmd.alter("p53_protein", "b = d.get(int(resi), 0)", space={"d": d})
spectrum b, blue_white_red, p53_protein, minimum=0, maximum=2
```

### 5. Charged beads
```
show spheres, (resn LYS+ARG and name SC2) or (resn ASP+GLU and name SC1)
color blue, resn LYS+ARG and name SC2
color red, resn ASP+GLU and name SC1
```

### 6. Play, save, export
```
mplay                       # play (mstop to stop)
set movie_fps, 10           # slower playback
view myview, store          # remember the camera (view myview, recall)
set ray_opaque_background, 1
png p53_flexibility.png, width=1600, height=1200, dpi=300, ray=1
save p53_view.pse           # reopen later with: pymol p53_view.pse
```

### Mouse
- Left drag: rotate. Right drag: zoom. Middle drag: move.
- The **scroll wheel moves the clipping plane** (it hides parts of the molecule), not the zoom. If things disappear: `clip slab, 300`.
