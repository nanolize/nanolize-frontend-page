# nanolize-frontend-page

The pages of nanolize's frontend, with recorded runs played on them.

**Live page:** https://nanolize.github.io/nanolize-frontend-page/tmp-project-page/

The pages are the frontend itself, not pictures: their own scripts and styles, fed what a run page's
server answered during a run. Nothing is running behind them, so a Submit starts nothing and the
agent answers no message.

## What is here

| Path | What it holds |
| --- | --- |
| `tmp-project-page/index.html` | The overview page (the simple one), replaying: a detectron2 run and a tqdm run of 2026-12-01, both attended (their owner chose the scope on the page, with the review's agent, and kept code as the original's), and five dry runs of a small demo project (timelines written by hand, one for each setting of pair and parallel). |
| `tmp-project-page/detectron2-attended-detail.html`, `tqdm-attended-detail.html` | The detailed run page for the two runs. |
| `tmp-project-page/cases.html` | The detailed run page for the dry runs. |
| `tmp-project-page/select.html`, `select-tqdm.html` | The detailed selection page of the two runs, as static copies. |
| `frontend/` | The frontend's own files (HTML, CSS, JavaScript) that the pages are made of, as of commit `ede1230d` of the branch `claude/parallel-absorb-frontend`. |
| `recordings/` | What the two runs recorded: the run page's answers every two minutes, the function graphs, the review's plan, the selection the owner submitted and what the review's agent advised. Names of machines, accounts and paths are replaced. |

## What to look at

- **Kept code (the whitelist).** On the selection tree a row has a small mark at its end; a click on
  it, or K on the row, keeps that capability's code as the original's, and nobody rewrites it. Kept
  code is blue everywhere, rewritten code green.
- **The agent.** "Agent" in the bar over the tree: a switch asks the review's agent for a few ways
  to choose, each for a use; a click on one fills the tree. In the replays the ways are the ones the
  agent really gave in that run.
- **3D | 2D.** At the sky's corner of the overview page during a run: the button lays the run's tree
  flat, as the selection's tree with nothing to tick, every capability in the color of how far it
  is and with what is done on it right now, and takes it back to space. The sky turns round the
  middle of its light, so the body of the tree stands at the middle of the stage.
- **A capability's state** is one word on every page: Dropped, To rewrite, Frozen, Rewritten,
  Verified, Failed, Kept.
- **The name.** "nanolize" is written in lowercase: in italics wherever a page shows it as a word in a text, upright beside the mark (as on the project page).

The tqdm run was started with the Chinese page, so it wrote its capabilities' names and its notes in
Chinese; on the English page they are shown in English, translated afterwards for this replay.
