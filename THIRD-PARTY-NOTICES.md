# Third-party notices

What this repository has from others lies in `engine/`, the copy of ORC BLOOD that the game is built with. These parts keep the licence of the original; the game's own "MIT or Apache 2.0" doesn't cover them.

| Taken over from | Where | Licence |
|---|---|---|
| Godot 4.7.2: clip import, sampling, mixing, cross-fades and key thinning | `engine/model/clips.blood`, `engine/model/pose.blood`, `engine/model/player.blood`, `engine/model/math.blood` | MIT |
| FreeBSD msun, arccosine (Sun Microsystems) | `engine/model/math.blood` | Sun's permissive notice |
| Blood 0.0.23 (`blood guide effects`) | `engine/docs/blood.md` | MIT |

The notices themselves, word for word, are in [engine/THIRD-PARTY-NOTICES.md](engine/THIRD-PARTY-NOTICES.md). That file speaks of the engine's own repository: what it calls `packages/model`, `kit/plain` and `docs` is `engine/model`, `engine/plain` and `engine/docs` here, and some of what it lists isn't in this repository.

Not in this repository, but inside the finished game: Blood's standard library and its package `image` (MIT, Anomaly), which the compiler brings, and the font Barlow Semi Condensed (SIL Open Font License 1.1), which `orc` puts beside the game. `orc publish` writes all their notices into `licences.html`.

The game's own code, models, sounds and music have nothing by others in them.
