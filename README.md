# frontend-testing

作者：ChengZheng

为 Web 前端项目配置 Playwright 和 Vitest 自动化测试。它会先检查环境、推荐兼容版本，经你确认后再安装。

## 安装

可以把下面这段发给 Agent，让它直接执行安装：

```text
请从 GitHub 安装 frontend-testing Skill，仓库是 https://github.com/ViciCz/frontend-testing 。安装到当前项目。按你当前所在的工具选择目录：Cursor 放到 .cursor/skills/frontend-testing，Codex 放到 .agents/skills/frontend-testing，Claude Code 放到 .claude/skills/frontend-testing，GitHub Copilot / VS Code 放到 .github/skills/frontend-testing，Gemini CLI 放到 .gemini/skills/frontend-testing。可以使用 npx skills add ViciCz/frontend-testing，也可以 git clone。安装后确认 SKILL.md 直接位于 frontend-testing 文件夹内，并告诉我安装位置。不要改动项目的业务代码。
```

也可以从 GitHub 安装。在要使用这个 Skill 的项目目录中执行：

```bash
npx skills add ViciCz/frontend-testing
```

只安装给某一个工具时，加上 `-a`，例如 `-a cursor`、`-a codex` 或 `-a claude-code`。安装到个人目录、让这台电脑上的所有项目都能使用时，加上 `-g`。

也可以直接克隆到对应的 Skill 目录。以 Cursor 的当前项目为例：

```bash
git clone https://github.com/ViciCz/frontend-testing.git .cursor/skills/frontend-testing
```

手动克隆时，确认 `SKILL.md` 直接在 `frontend-testing` 文件夹内。各工具的安装目录已经写在上面的提示词里。

项目目录只对当前项目生效。个人目录对这台电脑上的所有项目生效。

Cursor 项目中的目录示例：

```text
your-project/
└── .cursor/
    └── skills/
        └── frontend-testing/
            ├── SKILL.md
            ├── README.md
            └── references/
                └── testing-plan.md
```

安装后重新打开 Agent，或新开一个对话。

## 使用

在 Agent 聊天中输入 `/`，选择 `frontend-testing`。也可以直接说：

```text
请使用 frontend-testing，检查当前项目是否适合配置自动化测试。
```

之后按它的提问回复即可。常见说法：

```text
确认，按推荐版本安装。
```

```text
请测试登录功能，先用白话告诉我准备测哪些情况。
```

## 它会做什么

1. 检查项目是否适合安装，并查看 Node、Vite 和已有测试工具。
2. 推荐兼容的 Vitest 和 Playwright 版本，等你确认后再安装和配置。
3. 你可以直接说要测试哪个功能。它会用白话列出准备测的情况，请你确认使用 Vitest、Playwright 或两者，以及测试范围，然后由它写测试并运行。
4. 需要时再提示可选工具，并按当前 Agent 推荐：Cursor 优先 MCP，Codex 优先 CLI，Claude Code 在两者中先选一个。可选工具同样要你确认后才安装。
5. 测试失败时，先判断是业务代码的问题，还是测试本身写错。改业务代码前会先问你。

## 前提

- 项目是 Vue、React、Vite 等 Web 前端项目，并且有 `package.json`。
- 已安装 Node.js。可用 `node -v` 查看。
- Agent 能运行终端命令，并会在你确认前停下。

## 注意

- 不会在你确认前安装，也不会为了装最新测试工具去升级 Node 或 Vite。
- 项目里已有 Jest、Cypress 时，不会删除它们，会先询问是否另外添加。
- 正式测试结果以 Vitest 和 Playwright 的执行为准。
