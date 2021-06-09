# gitverse

**The Marvel multiverse, up to *Avengers: Doomsday*, told as a Git history.**

Prefer a map? The same story is drawn as an interactive metro map at
**[gitverse.cc](https://gitverse.cc)**, with a link back here from every stop.

This repository holds no code. **The commit history is the product.**
Each commit is one event that matters for the multiverse or for the road to
*Avengers: Doomsday* (December 18, 2026). Each event commit adds exactly one file,
`events/<branch>/<NNN>-<slug>.md`, so the diff is the description and GitHub
can be browsed file by file.

## Map of the universes

Every box is a branch (a universe) with its number of events; every arrow is
a Git operation. Generated from the same data as the history.

```mermaid
flowchart LR
  earth_616["<b>earth-616</b><br/>MCU main line<br/>72 events"]
  sylvie_asgard["<b>sylvie-asgard</b><br/>Sylvie's childhood<br/>1 event"]
  loki_classic["<b>loki-classic</b><br/>Classic Loki<br/>1 event"]
  endgame_2012["<b>endgame-2012</b><br/>Loki's 2012<br/>3 events"]
  tva["<b>tva</b><br/>Time Variance Authority<br/>12 events"]
  void["<b>void</b><br/>End of Time<br/>3 events"]
  endgame_2014["<b>endgame-2014</b><br/>Thanos's 2014<br/>4 events"]
  steve_peggy["<b>steve-peggy</b><br/>Steve's life with Peggy<br/>3 events"]
  raimi_spiderverse["<b>raimi-spiderverse</b><br/>Raimi Spider-Man<br/>5 events"]
  webb_spiderverse["<b>webb-spiderverse</b><br/>Webb Spider-Man<br/>4 events"]
  sony_venom["<b>sony-venom</b><br/>Eddie Brock's Venom<br/>4 events"]
  earth_838["<b>earth-838</b><br/>Illuminati<br/>6 events"]
  earth_10005["<b>earth-10005</b><br/>Fox X-Men, Deadpool, Logan<br/>21 events"]
  earth_828["<b>earth-828</b><br/>First Steps<br/>6 events"]
  earth_616 -->|"Loki's childhood"| sylvie_asgard
  earth_616 -->|"Loki survives Thanos"| loki_classic
  earth_616 -->|"Endgame: Loki escapes"| endgame_2012
  tva -.->|"pruned"| sylvie_asgard
  tva -.->|"pruned"| loki_classic
  endgame_2012 ==>|"Loki-2012 arrested"| tva
  tva -->|"pruned land in the Void"| void
  earth_616 -->|"Endgame: Morag heist"| endgame_2014
  endgame_2014 ==>|"Endgame: Thanos-2014 invades"| earth_616
  earth_616 -->|"Endgame: Steve stays"| steve_peggy
  raimi_spiderverse -.->|"No Way Home: borrowed"| earth_616
  webb_spiderverse -.->|"No Way Home: borrowed"| earth_616
  sony_venom -.->|"No Way Home: borrowed"| earth_616
  void ==>|"Logan variant stays"| earth_10005
  steve_peggy ==>|"Doomsday: Steve (speculative)"| earth_616
  earth_828 ==>|"Doomsday: Fantastic Four (inferred)"| earth_616
  earth_10005 ==>|"Doomsday: X-Men (speculative)"| earth_616
  tva ==>|"Doomsday: Loki (speculative)"| earth_616
  linkStyle 0 stroke:#8a8a8a,stroke-width:1px
  linkStyle 1 stroke:#8a8a8a,stroke-width:1px
  linkStyle 2 stroke:#8a8a8a,stroke-width:1px
  linkStyle 3 stroke:#d62828,stroke-width:2px
  linkStyle 4 stroke:#d62828,stroke-width:2px
  linkStyle 5 stroke:#1f6feb,stroke-width:3px
  linkStyle 6 stroke:#8a8a8a,stroke-width:1px
  linkStyle 7 stroke:#8a8a8a,stroke-width:1px
  linkStyle 8 stroke:#1f6feb,stroke-width:3px
  linkStyle 9 stroke:#8a8a8a,stroke-width:1px
  linkStyle 10 stroke:#d97706,stroke-width:2px
  linkStyle 11 stroke:#d97706,stroke-width:2px
  linkStyle 12 stroke:#d97706,stroke-width:2px
  linkStyle 13 stroke:#1f6feb,stroke-width:3px
  linkStyle 14 stroke:#1f6feb,stroke-width:3px
  linkStyle 15 stroke:#1f6feb,stroke-width:3px
  linkStyle 16 stroke:#1f6feb,stroke-width:3px
  linkStyle 17 stroke:#1f6feb,stroke-width:3px
  classDef pruned stroke-dasharray:5 5,color:#888
  class sylvie_asgard,loki_classic pruned
```

| Arrow | Git operation | Meaning |
|---|---|---|
| thin, grey | `git switch -c` | a reality forks from an event in another |
| thick, blue | `git merge` | someone enters that universe and stays |
| dotted, orange | `git cherry-pick` | someone is borrowed and sent back |
| dotted, red | `git branch -D` | the TVA prunes a branch (dashed box: deleted) |

`earth-838` has no arrow: Strange and America visit it, but nobody stays or is
borrowed, so no Git operation connects it.

## Start here on GitHub

1. **Read the main line.** Open the [`events/earth-616`](https://github.com/LorenzoLodigiani/gitverse/tree/earth-616/events/earth-616)
   folder: its files are numbered in in-universe order, from 965 to
   *Doomsday*. Each file is one commit's event, with characters and links
   to related events. The [commit list](https://github.com/LorenzoLodigiani/gitverse/commits/earth-616)
   of `earth-616` also shows the universes merged into it, sorted by
   release date; for the main line alone, run `git log --first-parent earth-616`.
2. **Browse a universe.** Use the branch selector, or jump straight to a
   universe folder: [`earth-616`](https://github.com/LorenzoLodigiani/gitverse/tree/earth-616/events/earth-616),
   [`tva`](https://github.com/LorenzoLodigiani/gitverse/tree/tva/events/tva),
   [`earth-10005`](https://github.com/LorenzoLodigiani/gitverse/tree/earth-10005/events/earth-10005),
   [`earth-828`](https://github.com/LorenzoLodigiani/gitverse/tree/earth-828/events/earth-828),
   [`earth-838`](https://github.com/LorenzoLodigiani/gitverse/tree/earth-838/events/earth-838).
   Files are numbered in in-universe order (`001-...md`, `002-...md`).
3. **Follow the crossings.** Subjects starting with `Merge:` are stable
   entries into another universe; commits ending with
   `(cherry picked from commit ...)` are characters borrowed by *No Way Home*;
   subjects starting with `Rewrite:` or `Pruned:` are in-universe rewrites
   and TVA prunings.
4. **Jump by title.** Every film and series has a tag on its last event:
   see [tags](https://github.com/LorenzoLodigiani/gitverse/tags), e.g. `film/avengers-endgame` or `series/loki-season-1`.
5. **See the shape.** The [network graph](https://github.com/LorenzoLodigiani/gitverse/network) draws all branches,
   forks and merges.

Commit dates on GitHub are **release dates**, not in-universe dates (see
*Dates* below); the in-universe date is the bracketed prefix of each subject.

## How to read it

```sh
git log --graph --all --oneline            # the whole multiverse
git log --graph --all --format='%h %d %s'  # with branch and tag names
git log --first-parent --reverse --format='%s' earth-616  # main line, 965 → Doomsday
git tag -l 'film/*' 'series/*'             # one tag per title
```

On GitHub, switch branch and open `events/<branch>/`.

## Branches

| Branch | Kind | What it is |
|---|---|---|
| `earth-616` | root | The Sacred Timeline, then the MCU's main universe |
| `tva` | orphan | The Time Variance Authority, outside time |
| `void` | from `tva` | The Void at the End of Time |
| `endgame-2012` | from 616 (2012) | The branch Loki opens by escaping with the Tesseract |
| `endgame-2014` | from 616 (2014) | The 2014 that loses Thanos, Gamora and Nebula |
| `steve-peggy` | from 616 (1945) | Where Steve Rogers stays after returning the stones |
| `earth-10005` | orphan | The Fox X-Men, Deadpool and Logan |
| `earth-828` | orphan | The Fantastic Four of *First Steps* |
| `earth-838` | orphan | The Illuminati of *Multiverse of Madness* |
| `raimi-spiderverse` | orphan | Sam Raimi's Spider-Man films |
| `webb-spiderverse` | orphan | Marc Webb's Amazing Spider-Man films |
| `sony-venom` | orphan | Eddie Brock's Venom films |

## Git operations as multiversal events

- **Orphan branch** (`git switch --orphan`): a universe that does not derive
  from 616 and has its own root.
- **Branch from a 616 commit** (`git switch -c`): a reality opened by an event
  inside 616 (the Endgame time heist, Steve's return, TVA variants).
- **Merge**: someone enters another universe and stays. Unrelated histories
  are merged with `--allow-unrelated-histories`, one branch at a time. Every
  merge commit adds its own event file.
- **Cherry-pick** (`-x`): a character is borrowed and sent back (*No Way
  Home*). The picked commit brings `events/<source-branch>/...` into 616; the
  return is a new commit on the source branch, not a revert.
- **`git branch -D`**: a TVA pruning. The branch had at least one commit; its
  deleted tip SHA is written in the next commit on `tva`. Pruned commits are
  no longer reachable, as the TVA intends. Pruned branches: `sylvie-asgard`,
  `loki-classic`.
- **Rewrite commits**: in-universe rewrites (*Days of Future Past*, Wade's
  edits in *Deadpool 2*, Strange's spell in *No Way Home*) are explicit
  commits that declare what was rewritten. No Git rebase is used, so the
  earlier history stays visible.

`endgame-2012` is reset by the TVA in-universe; the Git branch is kept on
purpose so that both Endgame forks stay visible. Its last commit records the
reset.

## Dates

Git 2.50 rejects timestamps before 1970, so author and committer dates are
both set to the **release date** of the title the event comes from. The
in-universe date appears only in the subject, in brackets. On every branch,
commits follow in-universe chronology, not release order. Exceptions are
declared in the commits themselves: on `earth-10005` the rewrite commits
and the 2029/≈2024 inversion of *Logan* and *Deadpool & Wolverine*; the
Endgame time-heist jumps sit at 2023, when the travellers leave.

Related-event links in `events/` resolve on any branch that contains the
target file: universes merged into `earth-616` can be browsed from there,
the others (`earth-838`, `webb-spiderverse`, `sony-venom`, most of
`raimi-spiderverse`) only from their own branch.

## Commit format

```
[<in-universe date or ≈year>] <event, max 60 characters>

<2-5 lines: what happens and why it matters for the multiverse or Doomsday>

Source: <title, release year>
Certainty: canonical | inferred | speculative
```

- **canonical**: shown or stated on screen, or (for *Doomsday*) officially
  announced by Marvel Studios: cast, factions, release dates.
- **inferred**: follows from what is on screen, but is not stated.
- **speculative**: not supported by released material. Everything about
  *Doomsday* beyond its official cast and factions is speculative.

## Tags

An annotated tag `film/<slug>` or `series/<slug>` marks the last commit of
each title (the last one on `earth-616` when the title touches 616).

## License

The text and the generated history are released under the [MIT License](LICENSE).
This is an unofficial fan project, not affiliated with or endorsed by Marvel
or Disney; characters, titles and other Marvel properties belong to their
owners and are not covered by this license.
