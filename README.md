# farfarfun-skill

[组织主页](profile/README.md) · [Skill 导航](docs/skill-router.md) · [发布脚本](scripts/publish.sh)

## 维护与发布

在所属仓库的 `skills/<name>/SKILL.md` 维护规范，在导航中维护对应的链接和适用场景。项目管理、软件工程和 Paperclip 各自独立发布。导航检查会比对实际安装清单，发现遗漏或重名时失败。

使用 Bash、Git 和已登录的 GitHub CLI 运行以下命令。

```bash
git clone https://github.com/farfarfun-skill/.github.git farfarfun-skill-infra
cd farfarfun-skill-infra
./scripts/publish.sh --workspaces-dir "$(mktemp -d)"
```

脚本校验公开、未归档的源仓库并输出安装命令。默认工作区为当前仓库的父目录。已有检出会直接复用，如需核对远端请使用空目录。

- `--org` 指定源组织，默认为 farfarfun-skill。
- `--register` 会在本机运行 npx skills add 并产生安装遥测。
- `--mirror-to farfarfun-skills` 会创建或同步 GitHub fork，镜像使用 `组织--仓库` 命名。

## 迁移

service-governance 已更名为 engineering，接收 lang-spec-hub 和 rust-app-architecture 的 Skill。架构规范现用名为 [app-architecture](https://github.com/farfarfun-skill/engineering/tree/master/skills/app-architecture)。原 skill-router 与 publish-skill 的入口已移至本仓库，旧仓库已删除，请更新安装命令和书签。
