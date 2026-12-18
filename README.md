# System builder workflow

How a non-coding [Archon](https://archon.diy/) workflow went from an idea to a tested build.

The example is an EHS (environmental, health and safety) document consolidation workflow. It takes
12,000 to 15,000 scattered documents, stages one hash-verified copy of each by program, screens for
missing documentation and hands the owner a candidate to accept. It runs unattended and never promotes
anything on its own.

## Watch the animations

The explainer animations live with the workflow they explain, in the
[archon-ehs-document-consolidation](archon-ehs-document-consolidation) submodule's
`hackathon-show` folder. That repository's README plays a looping preview, and its About panel links
the live interactive show. This repository's **Website** link in the About panel opens the same
show.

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
