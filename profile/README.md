<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/skill-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/skill-256.png"
         height="80" alt="farfarfun-skill">
  </picture>
</p>

## 🧠 farfarfun-skill

[farfarfun](https://github.com/farfarfun) 的 **AI Agent Skill 产品线**子组织，也是全部自研 Skill 的**唯一权威源头**。各仓库分别聚焦一个治理域，将项目规范、发布流程与执行边界等原本依赖人工评审的规则，转化为编码 Agent 可直接调用的确定性检查器与工作流。

Issue、PR 与规范变更均应提交至本组织。如需批量安装 Skill（含社区项目）或通过 Gitee 访问，请前往聚合镜像组织 [farfarfun-skills](https://github.com/farfarfun-skills)。

> 🧭 **不确定该选哪个 Skill？** 请先查阅 [`skill-router`](https://github.com/farfarfun-skill/skill-router)：该路由表汇总了全组织 10 个 Skill 的归属仓库、适用场景与调用方式。

---

## 📦 仓库总览

### 含 Skill 的仓库

| 仓库 | 定位 | 包含的 Skill | 适用场景 |
| --- | --- | --- | --- |
| [`project-manager`](https://github.com/farfarfun-skill/project-manager) | 项目全生命周期治理 | `project-manager`、`project-structure-governance`、`github-repo-standards` | 检查 PRD、设计、技术方案、测试、发布与复盘产物；审计仓库目录结构与命名；审计默认分支、README 与 GitHub 元信息 |
| [`service-governance`](https://github.com/farfarfun-skill/service-governance) | 服务工程规范 | `service-release-governance`、`bash-service-guide`、`submodule-workspace-governance`（另同步 `lang-spec-hub` 语言规范） | 约束服务通过正式包发布与启动；统一 Bash 生命周期脚本；编排 `apps/` 下的多仓库子模块 |
| [`lang-spec-hub`](https://github.com/farfarfun-skill/lang-spec-hub) | 多语言开发规范 | `python-development-standards`、`java-development-standards` | Python 与 Java 的代码实现与审查，优先遵循项目既有版本与工具链 |
| [`paperclip-governance`](https://github.com/farfarfun-skill/paperclip-governance) | Paperclip 平台治理 | `isolate-paperclip-work`、`paperclip-task-coordinator` | 隔离 Paperclip 执行边界；按任务与 Agent 维度生成未完成工作报表 |

### 导航、发布与组织配置

| 仓库 | 作用 |
| --- | --- |
| [`skill-router`](https://github.com/farfarfun-skill/skill-router) | 全组织 Skill 路由表，选择 Skill 的统一入口 |
| [`publish-skill`](https://github.com/farfarfun-skill/publish-skill) | 发布工具：校验各仓库 `SKILL.md`、生成 `npx skills add` 安装清单，并按需镜像至 `farfarfun-skills` |
| [`.github`](https://github.com/farfarfun-skill/.github) | 本组织主页（`profile/README.md`）与公共配置（不含可安装 Skill） |

> `service-governance` 中的 `python-development-standards` 与 `java-development-standards` 是由 `lang-spec-hub` 同步而来的副本，便于服务类 Skill 就近引用；权威版本位于 `lang-spec-hub`，规范变更请在该仓库提交。

---

## 🧭 如何选择仓库

- 建立**项目管理与交付质量**门禁：从 [`project-manager`](https://github.com/farfarfun-skill/project-manager) 入手，它是其余仓库相互引用的基线。
- 处理**服务发布、启动脚本或多仓库编排**：使用 [`service-governance`](https://github.com/farfarfun-skill/service-governance)。
- 编写或审查 **Python / Java 代码**：使用 [`lang-spec-hub`](https://github.com/farfarfun-skill/lang-spec-hub)。
- 在 **Paperclip 平台**执行任务：先安装 [`paperclip-governance`](https://github.com/farfarfun-skill/paperclip-governance) 建立执行边界，再按需配合 `project-manager`。

多个仓库可同时安装，各 Skill 之间仅通过文档相互引用，不存在路径耦合。

## 📐 通用约定与安装

- 全部 Skill 面向 Codex / Claude Code 等编码 Agent 设计，统一以软链接方式安装至 `${CODEX_HOME:-$HOME/.codex}/skills/`。
- 检查器统一输出 `allow`、`revise`、`block` 三种状态，用于判定结构化产物是否满足门禁要求，不替代人工业务决策。
- 各仓库的 `skills/<name>/SKILL.md` 为对应 Skill 的唯一权威说明，README 仅承担导航作用。

```bash
git clone https://github.com/farfarfun-skill/<repo>.git
cd <repo>

mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
for skill in skills/*; do
  ln -s "$(pwd)/$skill" "${CODEX_HOME:-$HOME/.codex}/skills/$(basename "$skill")"
done
```

具体依赖要求（例如 `project-manager` 需要 PyYAML）请参见各仓库 README。

## 🔁 镜像与分发

本组织含 `skills/` 的仓库由 [`publish-skill`](https://github.com/farfarfun-skill/publish-skill) 镜像至聚合组织 [farfarfun-skills](https://github.com/farfarfun-skills)，并进一步同步至 Gitee 组织 [farfarfun-skills](https://gitee.com/farfarfun-skills)，镜像仓库统一命名为 `farfarfun-skill--<repo>`。

| 使用场景 | 对应位置 |
| --- | --- |
| 提交 Issue / PR、变更规范 | **本组织**（源头仓库，镜像组织不接受 PR） |
| 批量安装 Skill（含社区项目） | <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) |
| 国内网络环境下访问 | [gitee.com/farfarfun-skills](https://gitee.com/farfarfun-skills) |

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘与云存储：`fundrive` 统一接口框架、5 个独立网盘驱动与蓝奏云客户端 |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
