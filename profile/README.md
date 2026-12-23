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

[按任务查找 Skill](https://github.com/farfarfun-skill/.github/blob/master/docs/skill-router.md) · [发布与校验](https://github.com/farfarfun-skill/.github)

## 仓库与安装

| 仓库 | 职责 |
| --- | --- |
| [engineering](https://github.com/farfarfun-skill/engineering) | Flutter 与 Rust 应用架构、Python 和 Java 开发、服务发布、Bash、多仓编排 |
| [project-manager](https://github.com/farfarfun-skill/project-manager) | 项目生命周期、目录结构、GitHub 仓库规范 |
| [paperclip-governance](https://github.com/farfarfun-skill/paperclip-governance) | Paperclip 执行隔离与任务协调 |
| [.github](https://github.com/farfarfun-skill/.github) | 组织主页、Skill 导航与发布工具 |

```bash
npx skills add farfarfun-skill/engineering --skill rust-app-architecture
```

服务工程规范通过相对路径共享参考文档。离线使用时可通过 `--skill '*'` 安装整个工程集合。

具体依赖要求（例如 `project-manager` 需要 PyYAML）请参见各仓库 README。

## 🔁 镜像与分发

本组织含 `skills/` 的仓库由 [发布脚本](https://github.com/farfarfun-skill/.github/blob/master/scripts/publish.sh) 镜像至聚合组织 [farfarfun-skills](https://github.com/farfarfun-skills)，并进一步同步至 Gitee 组织 [farfarfun-skills](https://gitee.com/farfarfun-skills)，镜像仓库统一命名为 `farfarfun-skill--<repo>`。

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
| <img src="https://farfarfun.com/brand/png/icon/read-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
