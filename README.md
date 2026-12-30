# Benny Builds

[![ci](https://github.com/darthrootbeer/benny-builds/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/darthrootbeer/benny-builds/actions/workflows/ci.yml)

Skills, pipelines, and technique write-ups for building AI-agent systems that stay correct as they grow. I built them by using Claude Code every day, not by reading about it.

*Context engineering* means giving an AI coding agent the right instructions, memory and rules so it does a job correctly and keeps doing it correctly. That is what everything here is about.

**The 60-second tour.**

- **What this is:** working examples of directing an AI coding agent and then checking what it built, with tests and written grades. Not a claim to machine-learning engineering.
- **See it work:** the job assessment system runs from a clean clone with no model and no API key. Start with the [five-minute quickstart](pipelines/job-assessment/README.md#quickstart-five-minutes-from-a-clean-clone).
- **The one file to read first:** [`plugins/docs-pipeline/README.md`](plugins/docs-pipeline/README.md), the documentation pipeline.

## Start here: the best things to look at

**1. [`plugins/docs-pipeline`](plugins/docs-pipeline/)** is the strongest piece in this repo, and a generic export of the version I used. It is a chain of Claude Code skills that takes a documentation change from the first request through structure review, voice, grammar, links, visuals, expert review, and publishing, with a checkpoint between every stage where you decide to continue, skip, stop, or redo it. I used a version of it every working day on real documentation. If you only open one thing, open this, and start with its [README](plugins/docs-pipeline/README.md) and [ARCHITECTURE](plugins/docs-pipeline/ARCHITECTURE.md).

**2. [`pipelines/job-assessment`](pipelines/job-assessment/)** scores a job posting against your own written criteria and gives a plain verdict: Apply, Apply with reservations, or Skip. A model reads the posting and quotes it for every finding, then ordinary code checks the quotes, does the scoring and picks the verdict, so the same findings always give the same answer. It runs offline from a clean clone with no model and no API key, 542 tests (at last count) pin its scores, verdicts and output files, and CI re-runs them in a fresh clone on every change; its README has the five-minute quickstart, the saved live runs (including one that got a verdict wrong), and what it does not show.

**3. [`patterns/block-and-tell-hooks.md`](patterns/block-and-tell-hooks.md)** explains how to make an AI agent follow a rule every time instead of hoping it remembers. A hook is a small script that runs before the agent acts; this kind blocks the action and tells the agent how to fix it. It is the idea behind most of the guards in my own setup.

**4. [`patterns/typed-memory-system.md`](patterns/typed-memory-system.md) and [`patterns/rules-index-architecture.md`](patterns/rules-index-architecture.md)** cover how to keep an agent's memory and standing rules organized as they grow.

## Why this exists

Every piece in here started as a real problem: a rule that kept getting skipped, an instruction file that got too big to scan, an agent's memory that would eventually stop fitting in one read. None of it was written as a demo. It's the actual tooling built to solve those problems while working, then cleaned up and made generic enough to be useful outside the project it came from.

**What this is not:** a claim to production ML engineering or RAG-pipeline experience. What it shows is direction and evaluation: designing a system, working with an AI coding agent to build it, then checking that the output does what it should.

## What's inside

**`plugins/`**: the shelf. Each tool is a Claude Code plugin in its own folder, and `.claude-plugin/marketplace.json` lists them. Right now there are three. `docs-readability-check` is a readability pass on documentation. `plan-this` captures an in-progress plan so it survives a context reset. `docs-pipeline` is a set of 16 skills that takes a documentation change from first request to publish. Each has a README.

**`pipelines/`**: multi-stage systems, not single tasks. The documentation pipeline, the anchor piece, now lives on the shelf in `plugins/docs-pipeline/` because it installs as a plugin. It is a documentation-engineering pipeline: a chain of skills that takes a raw content change through structure review, voice/style checks, grammar, link and visual verification, and a subject-matter-expert review gate before anything publishes. See its own README for current state. The second pipeline, still in this folder, is [`pipelines/job-assessment/`](pipelines/job-assessment/), which scores a job posting against written criteria.

**`patterns/`**: written technique docs for ideas that are more valuable described in prose than shipped as literal runnable code, either because the real implementation is too specific to one project to be useful as-is, or because the idea itself is the point. Covers: how to make an "always do X first" instruction actually reliable instead of hoped-for (block-and-tell hooks), how to keep an agent's standing instructions from becoming an unmaintainable single file as they grow (rules-index architecture), and how to give an agent memory that survives months of use without turning into an unreadable dump (typed, size-bounded memory).

**Prompt blocks.** The READMEs and guides of the two pipelines, the `docs-readability-check` README and the three pattern docs end with a "Prompt for your AI model" block. Each of those prompts has a written "A good answer ..." sentence. Records of runs on Claude Sonnet and Claude Haiku are saved in `pipelines/job-assessment/tests/prompt-runs/`, `plugins/docs-pipeline/tests/prompt-runs/` (which also covers the readability README) and `patterns/tests/prompt-runs/`. A Claude model graded each answer against its sentence, and I have not re-read every answer. The prompts in the docs-pipeline ARCHITECTURE guide and style guides were checked without keeping the answers. This README, `ROADMAP.md` and `plan-this` have no prompt block.

## How the pieces relate

A skill is one task. A pipeline is several skills chained with a checkpoint between them, where a person decides whether the work moves on. A pattern is the idea behind a mechanism, written down so it can be rebuilt in a different codebase without copying code that won't fit.

## A note on how this was built

Everything here was built using Claude Code, directed by a human and checked with tests, not hand-typed line by line. I decided what each piece should do, how it should be checked, and when it was good enough. Claude Code wrote most of the code and first drafts. The tests and saved runs are how I checked its work, and they are in the repo for anyone to rerun.

## What's next

See `ROADMAP.md` for what is done and what is planned next: more genericized utility scripts, a fourth pattern doc, and a handful of additional skills that need a lighter cleanup pass before they are ready to publish.
