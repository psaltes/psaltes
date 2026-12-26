<p align="center">
  <img src="assets/banner.svg" alt="psaltes — 诗篇吟唱者 · 古卷与代码" width="780" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/psaltes-%CF%88%CE%AC%CE%BB%CF%84%CE%B7%CF%82-C9A254?style=for-the-badge" alt="psaltes" />
  <img src="https://img.shields.io/badge/Workspace-Orca%20%E5%A4%9A%E6%99%BA%E8%83%BD%E4%BD%93-1F2937?style=for-the-badge" alt="Orca 多智能体" />
  <img src="https://img.shields.io/badge/Agents-Antigravity%20%C2%B7%20Claude%20%C2%B7%20Codex-3B5998?style=for-the-badge" alt="Agents" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2E7D32?style=for-the-badge" alt="MIT License" /></a>
</p>

---

> *「**psaltes**」（古希腊语：**ψάλτης**）—— 拨弦吟唱诗篇之人。*
> *在这里，古老的诗意美学与现代多智能体工程交汇。*

## 关于这卷古抄本

欢迎来到 **`psaltes`** 的 GitHub 主页。这个仓库既是我的 GitHub 个人封面，也是连接本地 **Orca 多智能体工作室** 与 GitHub 的第一个起点仓库。

- **身份标识**：`psaltes` —— 探索 AI 工具、视听创作工作流与多智能体协同开发。
- **协作架构**：由 **Orca** 驱动，以 **Vega（Antigravity）** 为总控，编排 **Claude** 与 **Codex** 协同交付。
- **创作理念**：把每一个代码仓库都当作一卷精心装帧的手抄本——结构清晰、节奏克制、经得起时间检验。

---

## 多智能体协作架构

```mermaid
flowchart LR
    Owner["主理人 (psaltes)"] <--> Vega["Vega · 总控协调者 (Antigravity)"]
    Vega --> Claude["Claude · 规划师与审查员"]
    Vega --> Codex["Codex · 隔离 Worktree 执行师"]
    Claude -. "方案指导与代码审查" .-> Codex
    Codex --> Repo["本地 Git Worktree (Orca)"]
    Repo --> GitHub["GitHub (psaltes/* · PR 与 CI)"]
```

---

## 常用速查（Git + GitHub CLI + Orca）

<details>
<summary>点我展开日常高频命令</summary>

```powershell
# 查看 GitHub CLI 登录与权限状态
gh auth status

# 一键把本地新项目推成新的 GitHub 仓库
gh repo create <仓库名> --public --source=. --remote=origin --push

# 查看 Orca 中已接入的仓库列表
orca repo list

# 在 Orca 里为新需求开一个隔离 Worktree
orca worktree create --name <任务名>
```

</details>

<details>
<summary>这套中英双语主页是怎么实现的？</summary>

1. 仓库名与用户名同名（`psaltes/psaltes`），GitHub 会自动把根目录下的 `README.md` 展示在个人主页顶部。
2. `README.md` 为英文主说明，`README.zh-CN.md` 为简体中文版，顶部链接实现一键切换。
3. 顶部封面图使用仓库内自带的 `assets/banner.svg`，深浅色模式下都清晰稳定，不依赖外部图床。
4. 徽章由 Shields.io 自动生成，架构图由 GitHub 原生 Mermaid 语法实时渲染。

</details>

---

<p align="center">
  <em>Selah · 以 Orca 与 GitHub 织就</em>
</p>
