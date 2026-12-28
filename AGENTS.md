# suncourt: for agents

This is an **ORC BLOOD** game written in **Blood 0.0.23** (browser WebGPU, single-player 3D).

Start in `game/game.blood` with `impl kit.Game for Play`, read `engine/kit/README.md`, and leave `game/web.blood` untouched.

## Commands

Run everything through `orc` — never invoke `blood` directly in parallel (two Blood runs in one folder cancel each other, `blood` is not on `PATH`, and `orc` sets the wasm32 workarounds).

```sh
orc doctor [--install]                   # check or install Blood 0.0.23, clang, wasm-ld, browser
orc check [--quick] [--json]             # full check, or --quick (types and rules in 1-2 s)
orc see [play] [--strip 12] [--at 7.6s]  # shot, strip, or --film, from that time on -> .orc/see/; --no-words, --json
orc see --from 0,20,30 --to 0,0,0        # free camera shot (never changes game numbers)
orc play win [--watch ship.x,sound.pass] # run plays/win.play, check expects, watch numbers and how often a sound began
orc play --auto [--write FILE] [--json]  # drive the game via auto(); optionally record a play
orc model FILE.glb [--json]              # is this model or figure fit: its measures, clips, joints; a sheet from eight sides and one of its clips -> .orc/see/
orc sound [hit] [--json]                 # measure the game's sounds; with a name also .png and .wav in .orc/sound/
orc open [--no-browser]                  # for a person: play it in one's own browser, Ctrl+C ends it
orc blood guide list                     # list Blood's built-in guide topics (std, language, traps, ...)
orc blood map --sig 'kit.*'              # list signatures in a package or module
orc blood show NAME                      # inspect a symbol's docs, signature, or callers
```

- Every `orc` command prints short text by default or `--json`. Exit codes: `0` pass, `1` fail, `2` not counted (bad flags, missing tool, or play with no `expect`).
- `orc check` always ends by listing what it did **not** check. Never report "done" without looking at a picture (`orc see`) and running a play (`orc play`).
- End your answer to a person with how to play, as its last line: `orc open` and this folder's full path, with `orc` called the way you call it yourself. Never put that path into a file of the game.
- Keep passing plays in `plays/*.play`: `orc check` re-runs kept plays so earlier behavior cannot regress silently.

## Folder layout

- `workspace.blood` — pinned Blood version and workspace members.
- `game/` — your game code (`package.blood`, `game.blood`, and `web.blood` — leave `web.blood` as generated).
- `engine/` — vendored engine packages (`engine/kit/README.md`) and `engine/docs/` copied by `orc new`. **Do not edit `engine/`.**
- `assets/` — files loaded by the game.
- `plays/` — deterministic `.play` scripts.

## Non-obvious rules

1. **Blood is not Rust or TypeScript.** Read `engine/docs/blood.md` and use `orc blood guide|map|show` before guessing:
   - No `use`/`import`, no `::` (use `.`), no `let mut` (`let` is mutable), no `as` casts (use `.to_f32()`, `.to_u64()`), no `usize`, no `/* */`, no `if let` (use `is` or `let ... else`), no `dyn`.
   - Every `const` needs `: Type`. Repeat `mut` at call sites (dot receiver `mut` is automatic); `move` is optional at call sites and values passed to `push`/`insert` are moved anyway.
   - Methods are `Type.name(x: Type, ...)`; traits use `impl Trait for Type`; `self` is reserved.
   - Enum values need `.Variant` or `Enum.Variant`. Derive `Eq` for `==`, derive `Copy` to copy, never derive `Clone`.
   - Return type goes before `needs` and `fails`. No `std.sys.Stdio` in game code — report values in `numbers` and inspect with `orc play --watch`.
2. **Never read a clock.** `step` runs at fixed `1/60` s (`kit.STEP`). Seed all randomness with `kit.dice(seed, "name")`. `draw` starts with an empty `kit.Picture` and must not mutate game state.
3. **Wire state, numbers, and restart cleanly.** Return `.Menu`, `.Playing`, `.Won`, or `.Lost` from `fn state`. Emit finite numbers in the same order every step via `n.number`/`n.count`/`n.place`/`n.flag`/`n.word`. Make restart an action in `about()` so plays can test win, loss, and restart.
4. **Never position HUD in pixels.** Use `p.words.text(.TopLeft, ...)` / `.box` / `.bar` (hundredths of `min(width, height)`).
5. **Diagnose black frames first.** Run `orc see --json` for shader/GPU errors, missing files, camera pose, and draw count.
6. **Check conventions before placing meshes or lights.** Read `engine/docs/first-page.md` (+Y up, -Z ahead, metres, CCW, camera-relative, reverse-Z, linear light, `kit.camera` lens in degrees).
7. **Software rendering is for looks only.** Never use headless software WebGPU for frame-time benchmarks.
