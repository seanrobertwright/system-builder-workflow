# System builder workflow

How a non-coding [Archon](https://archon.diy/) workflow went from an idea to a tested build, and the
animated explainers that present it.

The example is an EHS (environmental, health and safety) document consolidation workflow. It takes
12,000 to 15,000 scattered documents, stages one hash-verified copy of each by program, screens for
missing documentation and hands the owner a candidate to accept. It runs unattended and never promotes
anything on its own.

## Watch the animations

**[Open the interactive explainer](https://seanrobertwright.github.io/system-builder-workflow/)**:
the live show in your browser. Click any part of the map to open its animation, press Space to play
each step, and press M to come back to the map. The [presenter view](https://seanrobertwright.github.io/system-builder-workflow/presenter.html)
drives it from a second window.

[![All five animations, played in order and looping: the map, many copies become one, the AI only judges, gaps, and the acceptance gate](hackathon-show/out/reel.gif)](hackathon-show/out/reel.mp4)

The reel above plays all five animations in order. Click it for the full-quality MP4
([reel.mp4](hackathon-show/out/reel.mp4)); on GitHub, download it from the file page to watch it.
Each animation is also its own video:

| Animation | What it shows |
|---|---|
| [The map](hackathon-show/out/01-map.mp4) | The whole workflow: your folders, the unattended run, the optional AI judge, the candidate and the separate owner gate to Master |
| [Many copies become one](hackathon-show/out/02-one-copy.mp4) | The same file in four places becomes one verified copy, with every source path kept, filed by program and linked to its records and a finding |
| [The AI only judges](hackathon-show/out/03-ai-loop.mp4) | A script opens a batch, a model with no tools judges it, a script stores an unapproved suggestion; restricted items never leave the queue |
| [Gaps: coverage, not compliance](hackathon-show/out/04-gap-screen.mp4) | An expected document gets one of seven statuses; a missing one gets a landing folder, an unknown site fact becomes a question |
| [You accept, separately](hackathon-show/out/05-accept-gate.mp4) | The run ends on its own; you accept a run ID and digest, every file is re-verified, and Master is swapped with a backup |

The videos are backups of an interactive show. To present it live, see [Present the show](#present-the-show).

## How the workflow was built

1. **Idea.** A conversation about good non-coding Archon workflows narrowed to one that builds a
   knowledge base from a folder and runs a gap analysis against requirements:
   [Archon Non-Coding Workflows.pdf](Archon%20Non-Coding%20Workflows.pdf).
2. **Specification.** [EHS-Workflow-Spec.md](EHS-Workflow-Spec.md) states what a reviewer must be
   able to do, the storage and acceptance rules, and the measurable release checks.
3. **Builder prompt.** [EHS-Builder-Prompt.md](EHS-Builder-Prompt.md) tells a coding agent exactly
   what to implement and how to prove it, on synthetic data only.
4. **Run brief.** [EHS-Run-Brief.md](EHS-Run-Brief.md) is the site intake for running the finished
   workflow, plus a read-only review prompt.
5. **Autonomous build.** [prompt.txt](prompt.txt) hands the three documents to Claude Code, which
   built, tested and documented the workflow.

The result lives in the [archon-ehs-document-consolidation](archon-ehs-document-consolidation)
submodule, with its own operator guide and validation results. Clone with `--recurse-submodules` to
get it, or run `git submodule update --init` in an existing clone.

## Present the show

The show in [hackathon-show](hackathon-show) has a clickable map as its home screen and a presenter
view for a second screen. It was built with the `explainer-animations` Claude Code skill.

You need Python 3 and a Chromium-based browser.

1. Run `hackathon-show/present/START-PRESENTING.bat` on Windows, or
   `hackathon-show/present/start-presenting.sh` elsewhere. It serves the pages on
   `http://127.0.0.1:8917` and opens the home page and the presenter view.
2. Put the home page on the shared screen in full screen (F11) and the presenter view on your own.
3. Click a part of the map to open its animation.

| Key | Action |
|---|---|
| Space | Play the next step |
| N / P | Next or previous animation |
| M or Esc | Back to the map |
| G | Every animation as a grid |

The speaker notes in the presenter view come from
[hackathon-show/outline.md](hackathon-show/outline.md).

## Change the animations

Each animation is one Python file in [hackathon-show/src](hackathon-show/src), such as
`a02_one_copy.py`. Rebuilding also needs Node 18 or later, Pillow, and Playwright with Chromium
for the checks. From `hackathon-show/src`:

```sh
python a02_one_copy.py --audit --snap beats   # rebuild the page, check the layout, save a frame per stop
node deepcheck.mjs 02-one-copy                 # check drawn text, lines and padding
python build_show.py                           # rebuild the map, grid and presenter view
python a02_one_copy.py --render                # re-render the MP4 backup into out/
python ../make_reel.py                         # rebuild out/reel.mp4 and the README's reel.gif (needs ffmpeg)
```

On Windows, set `PYTHONIOENCODING=utf-8` first. The presenting order is in
[hackathon-show/ORDER.txt](hackathon-show/ORDER.txt) and the map's clickable parts are in
[hackathon-show/show.json](hackathon-show/show.json).
