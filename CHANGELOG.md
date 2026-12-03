# Changelog

本仓库变更记录遵循 Keep a Changelog 惯例，版本号采用语义化版本。
This changelog follows the Keep a Changelog convention; versions follow Semantic Versioning.

## 0.1.0 — 2026-12-04

### Added / 新增

- 初始化 CAR-T 嵌合抗原受体 T 细胞疗法课题仓库（生理学或医学轨道候选）。
- Initialized the repository for the CAR-T chimeric antigen receptor T-cell therapy topic (Physiology or Medicine track candidate).
- 新增中/英双语 README 摘要，章节逐条对齐。
- Added bilingual Chinese/English README abstracts aligned section by section.
- 新增 Lean 4 开放命题 stub（`Topic.lean`，`sorry` 未完成证明）。
- Added the Lean 4 open-proposition stub (`Topic.lean`, `sorry` proof not completed).
- 新增 `lakefile.toml`、`lean-toolchain`、`.gitignore` 工程骨架。
- Added the `lakefile.toml`, `lean-toolchain`, and `.gitignore` project skeleton.

### Notes / 说明

- 云端未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` does not represent a completed proof.
- “有望获奖”为选题判断，不构成获奖预测。
- “Nobel-track candidate” is a topic-selection judgment, not a prize prediction.
