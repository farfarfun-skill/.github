# Skill 导航

按任务选择 Skill，点击名称查看规范。

### 项目治理 —— [`project-manager`](https://github.com/farfarfun-skill/project-manager)

| Skill | 适用场景 |
| --- | --- |
| [`project-manager`](https://github.com/farfarfun-skill/project-manager/blob/master/skills/project-manager/SKILL.md) | 研发全生命周期治理：立项、设计、开发、测试、发布、复盘各阶段的产物门禁、风险与角色交接 |
| [`project-structure-governance`](https://github.com/farfarfun-skill/project-manager/blob/master/skills/project-structure-governance/SKILL.md) | 仓库规范结构：新文件该放哪、产物怎么命名、目录如何初始化与重组 |
| [`github-repo-standards`](https://github.com/farfarfun-skill/project-manager/blob/master/skills/github-repo-standards/SKILL.md) | 仓库对外呈现：默认分支命名、README 结构完整性，以及 description / Topics 这些可发现性元信息 |

### 软件工程 —— [`engineering`](https://github.com/farfarfun-skill/engineering)

| Skill | 适用场景 |
| --- | --- |
| [`service-release-governance`](https://github.com/farfarfun-skill/engineering/blob/master/skills/service-release-governance/SKILL.md) | 约束 npm/Python 服务通过正式包发布、仓库安装和生产启动 |
| [`bash-service-guide`](https://github.com/farfarfun-skill/engineering/blob/master/skills/bash-service-guide/SKILL.md) | 统一 Bash 服务生命周期脚本（`scripts/setup.sh`）及开发、生产运行边界 |
| [`submodule-workspace-governance`](https://github.com/farfarfun-skill/engineering/blob/master/skills/submodule-workspace-governance/SKILL.md) | 搭建和审计以 `apps/` 下 Git 子模块聚合多个独立仓库应用的 `<product>-dev` 编排仓库 |
| [`rust-app-architecture`](https://github.com/farfarfun-skill/engineering/blob/master/skills/rust-app-architecture/SKILL.md) | 默认使用 Flutter、Rust API 与 Rust 引擎设计跨端应用，划分本地和远程宿主职责 |
| [`python-development-standards`](https://github.com/farfarfun-skill/engineering/blob/master/skills/python-development-standards/SKILL.md) | Python 代码、测试、项目配置、服务 CLI 契约及 farfarfun 工具复用规范 |
| [`java-development-standards`](https://github.com/farfarfun-skill/engineering/blob/master/skills/java-development-standards/SKILL.md) | Java 代码、测试、Maven/Gradle 项目的实现和审查 |

### Paperclip 平台治理 —— [`paperclip-governance`](https://github.com/farfarfun-skill/paperclip-governance)

| Skill | 适用场景 |
| --- | --- |
| [`isolate-paperclip-work`](https://github.com/farfarfun-skill/paperclip-governance/blob/master/skills/isolate-paperclip-work/SKILL.md) | 把 Paperclip 当执行环境而非项目的一部分：隔离本地 Git 范围、命名、交付证据与清理，排除公网/云设备/发布/部署/GitHub 类工作 |
| [`paperclip-task-coordinator`](https://github.com/farfarfun-skill/paperclip-governance/blob/master/skills/paperclip-task-coordinator/SKILL.md) | 周期性 Paperclip heartbeat：拉取未完成任务、按任务/Agent 维度生成报表、对账依赖与执行状态、唤醒可执行的 assignee |

## 安装与调用

```bash
npx skills add farfarfun-skill/engineering --skill rust-app-architecture
```

将命令中的仓库和 Skill 名称替换为上表对应项。服务工程的多个 Skill 互相引用，建议用 `--skill '*'` 整组安装。

在 Codex 中可以直接提出请求，例如“用 $rust-app-architecture 设计支持桌面离线和手机远程控制的应用”。

[发布和校验说明](../README.md) · [组织主页](https://github.com/farfarfun-skill)
