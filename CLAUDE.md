# Perfect Bead

A welding contest game. One file, `index.html`, no build step. The shared Top 10 has a small backend.

- Pass and play, 1 to 5 people plus an optional robot (Rusty). Three rounds: flat plate, over the hump, stick rod.
- `step()` is the welding, `grade()` turns a bead into pounds held, `ROUNDS` holds the joints. Ideal speed is 100 units/s and ideal distance is 20 units.
- Strength = 65% average bead quality + 35% weakest half inch, out of 60,000 lb.
- The torch moves by how far the pointer drags, so a finger never covers it.
- Preview: `perfect-bead` in `~/Projects/.claude/launch.json`, port 8773.
- Public on GitHub Pages: https://badideamaria.github.io/perfect-bead/. A push to `main` goes live, so ask the owner before pushing.

Top 10 notes:
- `scores-backend/` holds the Lambda, `deploy.sh` (safe to run again) and `scores_admin.py` (`list`, `delete ABC`, `delete ABC 98000`, `reset-limits`; `--test` for the test list).
- It runs in the owner's family AWS account (`family-maria` profile, us-east-2, tagged `project=perfect-bead`). Never the business account.
- Scores are contest totals. `localhost:8773` can only use the test list, and the public site only the real one.
- Keep only 3 letters, the total and the date: the players are kids.
- The game runs on the player's device, so a determined person can fake a score. Fix it with `delete`.
- The Claude artifact copy can't reach the list and says so.
