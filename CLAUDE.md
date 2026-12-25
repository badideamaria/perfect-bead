# Perfect Bead

A welding contest game. One file, `index.html`, no build step and no backend.

- Pass and play, 1 to 5 people plus an optional robot (Rusty). Three rounds: flat plate, over the hump, stick rod.
- `step()` is the welding, `grade()` turns a bead into pounds held, `ROUNDS` holds the joints. Ideal speed is 100 units/s and ideal distance is 20 units.
- Strength = 65% average bead quality + 35% weakest half inch, out of 60,000 lb.
- The torch moves by how far the pointer drags, so a finger never covers it.
- Preview: `perfect-bead` in `~/Projects/.claude/launch.json`, port 8773.
- Uses no AWS. Public on GitHub Pages: a push to `main` goes live, so ask the owner before pushing.
