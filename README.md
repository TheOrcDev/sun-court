# Sun Court

<a href="https://sun-court-366a0d0a0d.vercel.app"><img src="docs/sun-court.webp" width="838" alt="Sun Court: a fox in a blue coat jumps over a glowing beam on a tiled court by the sea at night"></a>

You are a fox in a blue coat on a court by the sea. Light the four pads in the right order and jump the beams that sweep across the floor, for four rounds from morning to night, each against the clock.

**[Play it in your browser](https://sun-court-366a0d0a0d.vercel.app)**

Sun Court is a small 3D game made with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood), an open-source game engine for coding agents ([orcblood.dev](https://www.orcblood.dev)). This is its whole source: take it apart, change it, or make another game out of it.

## Keys
| Key | What it does |
|---|---|
| W A S D or the arrow keys | run |
| Space | jump |
| Space or Enter | the same round again after a loss, a new game after a win |
| R | a new game |
| M | sound on and off |

You need a computer with a keyboard and a current Chrome, Edge or Brave. There is no version for phones yet.

## Run it from the source
You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, with Node 22 or newer and Git. First the engine's command, `orc` of ORC BLOOD 0.1.1, which also runs games with an older engine:

```sh
git clone --branch v0.1.1 https://github.com/TheOrcDev/orc-blood
cd orc-blood
npm install -g ./cli             # makes the command `orc`; keep this folder
orc doctor --install             # fetches the tools, about 470 MB (Windows: 940 MB)
cd ..
```

Then the game:

```sh
git clone https://github.com/TheOrcDev/sun-court
cd sun-court
orc open                         # play it in your browser, Ctrl+C ends it
orc check                        # checks everything a program can judge, and plays the kept games in plays/
```

If npm may not write there (EACCES), leave its line out and write `node ../orc-blood/cli/orc.mjs` wherever it says `orc` (inside `orc-blood` itself: `node cli/orc.mjs`). The [ORC BLOOD README](https://github.com/TheOrcDev/orc-blood#from-nothing-to-a-game) says more about setting it up.

## Change it with your agent
Start your coding agent in the `sun-court` folder, tell it to read `AGENTS.md` first, and say what should be different, for example:

> Add a fifth round by day, in which some of the tiles sink a moment after the fox steps on them.

The game's code is in `game/`, its models and music are in `assets/`.

## How it was made
Made by Claude, a coding agent, as one of the two starter games of ORC BLOOD, with many rounds of review; models, sounds and music are all made by code. It was not made from a single prompt.

The scripts for the models and the music are in the engine's repository: [starters/art](https://github.com/TheOrcDev/orc-blood/tree/v0.1.1/starters/art). The same game is there as the starter `arena`.

The copy of the engine in `engine/` is older than ORC BLOOD 0.1.0: it is commit [200a66a](https://github.com/TheOrcDev/orc-blood/commit/200a66ac47a50067101b6df7204aab3d73d55e29), unchanged, the one that the game online was built with. So `orc check` passes, but also says `LOOK` and names `orc upgrade`: that is meant so. A newer engine changes some things in games; upgrade only if you want to go on from here.

## Licence
Sun Court is under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like. A few parts of the engine are taken from others and keep their own licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Who made what is in [CREDITS.md](CREDITS.md).
