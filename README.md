<p align="center">
  <img src="assets/banner.svg" alt="psaltes — Singer of Psalms · Codex &amp; Verse" width="780" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/psaltes-%CF%88%CE%AC%CE%BB%CF%84%CE%B7%CF%82-C9A254?style=for-the-badge" alt="psaltes" />
  <img src="https://img.shields.io/badge/Workspace-Orca%20Multi--Agent-1F2937?style=for-the-badge" alt="Orca Multi-Agent" />
  <img src="https://img.shields.io/badge/Agents-Antigravity%20%C2%B7%20Claude%20%C2%B7%20Codex-3B5998?style=for-the-badge" alt="Agents" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2E7D32?style=for-the-badge" alt="MIT License" /></a>
</p>

---

> *“**psaltes**” (Ancient Greek: **ψάλτης**) — one who plucks the strings and chants psalms.*
> *Here, ancient poetic craft meets modern autonomous multi-agent engineering.*

## About This Codex

Welcome to **`psaltes`**. This repository serves as both my GitHub profile scroll and the foundational workspace connecting my local **Orca Multi-Agent Studio** with GitHub.

- **Identity**: `psaltes` — building creative tools, video craft pipelines, and AI-orchestrated software.
- **Workflow**: Orchestrated multi-agent development powered by **Orca**, **Antigravity (Vega)**, **Claude**, and **Codex**.
- **Philosophy**: Treat every repository like an illuminated manuscript — clear structure, deliberate rhythm, and enduring craft.

---

## Multi-Agent Studio Architecture

```mermaid
flowchart LR
    Owner["Owner (psaltes)"] <--> Vega["Vega · Coordinator (Antigravity)"]
    Vega --> Claude["Claude · Planner & Reviewer"]
    Vega --> Codex["Codex · Isolated Worktree Executor"]
    Claude -. "Review & Guidance" .-> Codex
    Codex --> Repo["Local Git Worktrees (Orca)"]
    Repo --> GitHub["GitHub (psaltes/* · PRs & CI)"]
```

---

## Quick Reference (Git + GitHub CLI + Orca)

<details>
<summary>Click to expand everyday commands</summary>

```powershell
# Check GitHub CLI authentication and scopes
gh auth status

# Create a new repository and push the current folder
gh repo create <repo-name> --public --source=. --remote=origin --push

# Inspect repos registered in Orca
orca repo list

# Launch a new Orca worktree for a feature or experiment
orca worktree create --name <task-name>
```

</details>

<details>
<summary>How this bilingual README works</summary>

1. `README.md` is the default English landing page rendered automatically by GitHub.
2. `README.zh-CN.md` holds the Simplified Chinese edition.
3. The language switcher at the top simply links between the two Markdown files.
4. `assets/banner.svg` is stored directly inside the repository so it loads cleanly in both Light and Dark themes.

</details>

---

<p align="center">
  <em>Selah · Crafted with Orca &amp; GitHub</em>
</p>
