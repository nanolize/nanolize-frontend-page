# nanolize-frontend-page

The pages of nanolize's frontend, with recorded runs played on them.

**Live page:** https://nanolize.github.io/nanolize-frontend-page/tmp-project-page/

The pages are the frontend itself, not pictures: their own scripts and styles, fed what a run page's
server answered during a run. Nothing is running behind them, so a Submit starts nothing and the
agent answers no message.

## What is here

| Path | What it holds |
| --- | --- |
| `tmp-project-page/index.html` | The overview page (the simple one), replaying: a detectron2 run and an accelerate run of 2026-12-02, both of the whole repository and unattended (detectron2 with all its checks on CPU nodes, accelerate with GPUs for the checks that need one); a detectron2 run and a tqdm run of 2026-12-01, both attended (their owner chose the scope on the page, with the review's agent, and kept code as the original's); and five dry runs of a small demo project (timelines written by hand, one for each setting of pair and parallel). |
| `tmp-project-page/detectron2-cpu-detail.html`, `accelerate-gpu-detail.html` | The detailed run page for the two runs of 2026-12-02. |
| `tmp-project-page/detectron2-attended-detail.html`, `tqdm-attended-detail.html` | The detailed run page for the two runs of 2026-12-01. |
| `tmp-project-page/detectron2-cpu-report/`, `detectron2-attended-report/`, `tqdm-attended-report/` | The report page of three of the runs: the report site the run's job generated when it delivered, which a live run page serves at `/report/`. `index.html` is the page; `data.json`, `evidence.json` and `metrics.csv` are the site's own files, as the job wrote them. The accelerate run has no report page: its job could not generate its report site and recorded why, so its run page offered no report. |
| `tmp-project-page/detectron2-cpu-trajectory.html`, `accelerate-gpu-trajectory.html`, `detectron2-attended-trajectory.html`, `tqdm-attended-trajectory.html` | The trajectory page of the four runs: what the run did, step by step, on a timeline that can be played. |
| `tmp-project-page/cases.html` | The detailed run page for the dry runs. |
| `tmp-project-page/select.html`, `select-tqdm.html` | The detailed selection page of the two attended runs, as static copies. |
| `frontend/` | The frontend's own files (HTML, CSS, JavaScript) that the pages are made of, as of commit `d2f53ef3` of the branch `main`. `report.js` and `report.css` make the report page of `viewer.html`; `trajectory.html`, `trajectory.js` and `trajectory.css` are the trajectory page. |
| `recordings/` | What the four runs recorded. `<project>-<date>.json`: the run page's answers every two minutes, the function graphs and the plan; for an attended run also the selection the owner submitted and what the review's agent advised; for an unattended run every plan the server answered, each with the frame from which it was the answer (`plans`). `<project>-<date>-trajectory.json`: the run's trajectory, the file `nanolize trajectory record` wrote while it followed the run. Names of machines, accounts and paths are replaced, and so are the scheduler's job ids and the address of the run's own page. |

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
- **The two runs of 2026-12-02** were not attended: the host submitted the whole repository itself,
  so no frame of them waits on the selection tree, and none was added. Both ended "Completed with
  gaps", and the pages say so with the gaps the job named. While such a job runs it may find a
  capability it cannot verify on its machine and keep it as the original's from then on: the replay
  answers the page the plan the server answered at the frame shown, so that capability turns blue
  in the frame in which it did.
- **The report page.** In a run's last frame the overview page and the detailed page link "Open the
  report", as they do in a live run once the job has generated its report site; the link opens that
  run's report page here. "Report" in the replay's bar opens it from any frame. The page is read
  only: over the capability tree, how much smaller the rewritten part is and what was kept as the
  original's; for each capability the checks that speak for it (Verification) and the files it had
  and has, with their sizes (Code).
- **The trajectory page.** "Trajectory replay" in the replay's bar. A live run page has no link to
  it: `nanolize trajectory record --site` writes it beside the run. Its timeline has a line for the
  moment shown; Play moves it through the run, and the steps, the model sessions and the function
  graph under it are those of that moment. The trajectories were recorded with owner detail, as
  the runs wrote them: they hold what the agents wrote (a round's reason, an author call's
  instructions) and the names of files and checks.
- The report pages and the trajectory pages have one line above them that the frontend does not
  have: the run's name and links to its other pages.

The tqdm run was started with the Chinese page, so it wrote its capabilities' names and its notes in
Chinese; on the English page they are shown in English, translated afterwards for this replay. Its
report page and its trajectory page show them as the run wrote them, in Chinese.
