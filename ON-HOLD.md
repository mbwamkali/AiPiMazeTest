# Project on hold

**Status (2026-12-01): on hold pending other priorities.** Nothing is broken; the work is parked and
will be picked up again later. The owner is still interested in building and training models, which
was the real point of this project (the maze is the test bench, the models are what we study).

This branch, `on-hold`, is the newest state of everything. It starts from `walls-fair` (the latest
work branch) and adds this note, a README line and `docs/decisions.md` from `claude-notes`.
`main` was not changed.

## Where things stand

- **main** has the blind arena: map keeper (`arena/`), Colosseum viewer (`arena/viewer.py`,
  `viewer/`), the house (`runner/house.py`, the player's only interface), Pi ants (`ant/`), matches
  started from the Colosseum, real-speed readout, notebook range reads. Release **v0.1.0** carries the
  Pi ant model `ant-v2-Q4_0.gguf`.
- **walls-fair / on-hold** adds, on top of main: pen and walls (hidden ink, tip wear, wall surface),
  teams of ants (same-room talk, relays, team score), bot simulation (`tools/sim.py`), the fair
  teacher (every taught move explainable from the screen, the player's memory and its own notes),
  foggy 10-room short-term memory, "Moves so far: N" step counter, notes that hold only what the
  player writes, and the learning track in `learn/`.
- **Learning track** (`learn/`): lesson 0 (game data to training rows), lesson 1 (logistic
  regression by hand in NumPy) and lesson 2 (the same in PyTorch) are done. **Lesson 3 is next:** a
  small neural network (one hidden layer) in PyTorch on the same data, aimed at "write first, then
  go"; covers hidden layers, overfitting, validation and early stopping; CPU only; scored by games
  against lesson 1 (42% of mazes escaped) and the teacher bot (100%).
- Tests: 161 passed, 1 skipped on this branch (`python3 -m pytest -q tests`).

## Open pull requests and branches

| Name | What it is |
|---|---|
| PR #5 (`walls-ant`) | Ant reads a failing pen's notes, shorter move lines, viewer shows walls and pen. Open; its work is also in `walls-fair` (rebased). |
| `walls-fair` | Latest work branch (fair teacher, memory, step counter, lessons 0-2). |
| `claude-notes` | Decision log kept for the assistant (`docs/decisions.md`); copied here. |
| `walls-pen`, `walls-sim`, `walls-team`, `walls-train`, `walls-ant` | Earlier steps of the walls/pen/teamwork work; all of it is in `walls-fair`. |
| `blind-notebook`, `colosseum-*` | Already merged into main (PRs #1-#4, #6). |

## Rules that must survive the pause

1. **The player sees only its current room.** Room name, its doors (labelled, alphabetical), wall
   material and notes, others in the room. Nothing about the maze's shape, size, walls, directions,
   coordinates, distances or "tried/untried" may appear in the player interface or its code.
2. **Human parity.** A person must be able to play with exactly the same screen. The notebook is a
   helper, and it holds only what the player chooses to write.
3. **Keep the parts separate.** Keeper, Colosseum viewer, player runner and the model are separate;
   ant machines get only the ant + runner bundle.
4. **Scope:** 2D mazes and stacked 2D floors only. Anything with more dimensions goes in a separate
   branch or project.
5. No host names, addresses, keys or personal details in this public repository.

## How to resume

1. Check out `on-hold` (or `walls-fair`) and run the tests.
2. Read `docs/decisions.md` for every decision and the reasons behind it.
3. Install and run parts with `scripts/hm` (see `docs/setup.md`); real settings live outside the repo
   in `config/*.toml` copied from the `*.example.toml` files.
4. Pick up lesson 3 in `learn/` (see `learn/README.md`).
5. Decide what to do with PR #5 and with merging `walls-fair` into main; merges need the owner's go.
