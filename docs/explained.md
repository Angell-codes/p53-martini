# What each step does (in plain language)

Think of the whole project as **making a movie of p53 moving in water**.

| Step | Movie analogy | What actually happens |
|---|---|---|
| 1. Install software | Get the camera | GROMACS (physics engine), martinize2 (makes beads), insane (makes the water box) |
| 2. AlphaFold model | Get the actor | A 3D file with the position of every atom in p53 |
| 3. Martini 3 files | Get the rulebook | How strongly each bead type attracts or repels every other type |
| 4. martinize2 | Simplify the actor | Atoms are grouped into beads; springs are added to the folded parts |
| 5. insane | Build the set | p53 is put in a box of water and salt |
| 6. Minimisation | Clean the set | Beads that overlap are pushed apart |
| 7. Equilibration | Rehearsal | Warm to 310 K and settle the pressure, with the protein held still |
| 8. Production | Filming | p53 moves freely for 100 ns |
| 9. Analysis | Watch the movie | View it in VMD; measure stability and floppiness |

---

## Step 4 in more detail: how atoms become beads

- **About 4 heavy atoms → 1 bead.** Hydrogens are ignored. The bead sits at the centre of its atoms.
- **Backbone:** each amino acid's N, CA, C and O become one bead called **BB**. So p53 is a "necklace" of 393 BB beads.
- **Side chains:** 0–5 beads, depending on size. Glycine has none; lysine has 2; phenylalanine's ring is a triangle of 3 small beads; tryptophan has 5.
- **Bead types** describe chemistry: **Q** = charged, **P** = polar (likes water), **N** = in between, **C** = oily. Oily beads stick together, just like the real hydrophobic effect.
- **DSSP** reads which parts are helix, strand or coil. This sets how stiff the backbone is in each place.
- **Elastic network (springs):** inside the folded domains, any two backbone beads closer than 0.9 nm are joined by a spring. This keeps the fold, because Martini cannot hold a fold by itself.
- **Disordered regions:** no springs. They get special IDP settings plus a small extra attraction to water ("water bias"), because plain Martini 3 makes disordered proteins too sticky and compact.

## Step 5: the box

- The box repeats forever in all directions, like tiles (this is called *periodic boundary conditions*). This avoids having "walls".
- `-d 3` keeps p53 at least 3 nm from its own copy in the next tile.
- Each water bead `W` = 4 real water molecules.
- 150 mM NaCl is like the salt level inside the body. A few extra Na⁺ ions cancel p53's small negative charge.
- `system.top` is the **ingredient list**: which molecules are in the box, how many, and which files hold their rules.

## Step 6: energy minimisation

When the box is built, some beads end up almost on top of each other. That would cause enormous forces, and the simulation would "explode". Minimisation moves beads downhill in energy until the biggest force is below 100 kJ/mol/nm. Nothing moves in time yet.

## Step 7: equilibration

- Beads get random speeds matching **310 K**.
- **Thermostat:** keeps the temperature at 310 K.
- **Barostat:** lets the box shrink or grow slightly until the pressure is 1 bar (the correct water density).
- **Position restraints:** p53's backbone is tethered to its starting position, so the water can settle around it without jolting the protein.
- It uses a small time step (10 fs) for 1 ns.

## Step 8: production

- The restraints are removed, so p53 is free.
- The time step is 20 fs (standard for Martini), for 5,000,000 steps = 100 ns.
- A frame is saved every 100 ps, giving 1,000 frames in `md.xtc`.

### What one "step" is

1. Calculate all the pushes and pulls on every bead (bonds, springs, neighbours within 1.1 nm).
2. Move every bead a tiny bit using Newton's laws.
3. Repeat millions of times. Stringing the frames together gives the movie.
