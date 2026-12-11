---
name: frontend-testing
metadata:
  author: ChengZheng
description: 为 Vue、React、TypeScript、Vite 等 Web 前端项目检测测试环境，按当前 Node 和 Vite 等版本推荐合适的 Playwright 与 Vitest 版本，经用户确认后再安装和配置，并在使用时让用户选择工具和测试范围，在合适时机提示是否安装 Playwright Test Agents、CLI 或 MCP。在用户要求搭建前端自动化测试、补充测试、运行测试，或按 Vibe Coding 方式开发并验收前端改动时使用。
---

# Vibe Coding Web 前端自动化测试

作者：ChengZheng

核心必选：Playwright（端到端）+ Vitest（单元）。
可选增强：Playwright Test Agents、Playwright CLI、Playwright MCP。可选工具不替代核心测试框架，首次配置时不要安装。

详细选型、目录和配置示例见 [references/testing-plan.md](references/testing-plan.md)。本文件与方案冲突时，以本文件的执行顺序为准。

## 1. 检测当前项目是否适合安装

先只读检查，不要先安装。

确认这些事实：

1. 是否存在 `package.json`。没有则停止，说明这不是可安装的前端项目。
2. 是否为 Web 前端：依赖或配置中出现 Vue、React、Vite、Next、Nuxt、TypeScript 之一即可视为候选。纯后端、脚本或非 Node 项目停止，并说明原因。
3. 包管理器：有 `pnpm-lock.yaml` 用 pnpm，有 `yarn.lock` 用 yarn，有 `bun.lock` 或 `bun.lockb` 用 bun，否则用 npm。
4. Node 是否可用，以及具体版本：运行 `node -v`。不可用则停止。可用时记下完整版本号，后面用来推荐工具版本。
5. 是否已有测试工具：`vitest`、`@playwright/test`、`jest`、`cypress`、`mocha`，以及 `vitest.config.*`、`playwright.config.*`、`jest.config.*`。
6. 开发服务器命令和端口：看 `package.json` scripts 和 Vite/框架配置。方案示例是 `npm run dev` 和 `http://localhost:5173`，实际项目不一致时按项目改，不要硬套 5173。
7. 是否已有 `tests/unit`、`tests/e2e`。
8. 项目实际使用的 Vite 版本：看 `package.json` 和锁文件，并用 `npm ls vite` 或对应包管理器的查看命令确认已安装版本。没有 Vite 时记为无。
9. 操作系统，以及已安装的 Vitest、`@vitest/coverage-v8`、`@playwright/test` 的版本。
10. `package.json` 里的 `engines`，以及 `.nvmrc`、`.node-version` 这类版本约束。

判断：

- 适合：Web 前端，且 Node 与包管理器可用。
- 可以继续但要先说明：已经装了 Jest、Cypress 或其他测试框架。不要删除或替换它们。告诉用户现状，询问是否在旁边增加 Vitest 和 Playwright。用户同意前不要安装。
- 不适合：没有 `package.json`、不是 Web 前端、或 Node 不可用。停止并说明缺什么。

把检测结果用几句话告诉用户：框架、包管理器、Node 版本、Vite 版本、已有测试工具、是否适合安装。适合时进入版本推荐，不要直接安装。

## 2. 按当前环境推荐版本，确认后再安装必选工具

只处理必选：Vitest、`@vitest/coverage-v8`、`@playwright/test`，以及 Chromium。不要在这一步安装 Test Agents、CLI 或 MCP。

推荐前先查当前 registry，不要沿用记忆里的版本号：

```bash
npm view vitest version engines peerDependencies dependencies --json
npm view @vitest/coverage-v8 version peerDependencies --json
npm view @playwright/test version engines --json
```

如果最新版不兼容，再查仍受支持的较低主版本，例如 `npm view vitest@4 version engines peerDependencies --json`，选出与当前 Node、Vite 都兼容的最新稳定版。

推荐规则：

- 以项目当前 Node 版本、已安装的 Vite 版本为准。不要为了安装最新测试工具而升级 Node、Vite 或框架。
- Vitest 必须同时满足它声明的 Node 范围，以及它对 Vite 的要求。`@vitest/coverage-v8` 的版本与推荐的 Vitest 保持一致。
- Playwright 必须满足它声明的 Node 范围。优先推荐兼容的最新稳定版。
- 项目已经安装且版本兼容时，推荐保留现有版本，不主动升级。
- 已安装但版本不兼容时，推荐一个兼容版本，并说明现有版本为什么不合适。未经确认不要降级或升级。
- 没有任何兼容版本时，停止安装，说明卡在 Node 还是 Vite，以及需要什么版本。不要改装不兼容的最新版。
- 参考：2026-12 时，Vitest 5 要求 Node `^22.12.0 || ^24.0.0 || >=26.0.0`，且 Vite `^6.4.0 || ^7.0.0 || ^8.0.0`。Vitest 4 可覆盖 Node 20，Vitest 3 可覆盖 Node 18 和 Vite 5。这些只作核对线索，实际推荐以当场查到的 `engines` 和 Vite 依赖为准。

向用户列出推荐结果，至少包括：

1. 当前 Node 版本、Vite 版本、包管理器。
2. 推荐的 Vitest、`@vitest/coverage-v8`、`@playwright/test` 版本，以及选择这些版本的原因。
3. 如果保留、升级或更换了已有版本，单独说明。
4. 将要执行的安装命令，命令里写明确切版本号。

然后询问用户是否按这个推荐安装。用户确认前不要安装，也不要改配置。用户改了版本时，先核对该版本是否兼容；不兼容就说明原因，不要照装。

用户确认后，按检测到的包管理器安装已确认的版本。npm 示例：

```bash
npm install -D vitest@<确认的版本> @vitest/coverage-v8@<确认的版本> @playwright/test@<确认的版本>
npx playwright install chromium
```

pnpm、yarn、bun 换成对应的添加开发依赖命令，浏览器用该包管理器执行 `playwright install chromium`。

已经安装的包不要重复安装。已经下载的 Chromium 不要重复下载，除非命令失败。

配置规则：

- 已有配置文件时，只补缺失项，不覆盖用户已有的脚本、目录或浏览器设置。改之前说明将改哪些字段。
- 没有配置时，按方案创建。
- 不改业务代码。

如果项目有 `.gitignore`，确认其中已忽略测试生成的目录。缺少时再补上，不要删除用户已有的忽略规则：

```text
coverage/
playwright-report/
test-results/
```

没有 `.gitignore` 时，先询问是否创建，不要擅自新建。

创建目录（已存在则跳过）：

```text
tests/unit/utils
tests/unit/stores
tests/unit/services
tests/e2e/auth
tests/e2e/user
tests/e2e/business
tests/e2e/regression
```

`package.json` 中缺少时再补这些脚本，已有同名脚本则保留原命令并告知用户：

```json
{
  "test": "vitest run",
  "test:watch": "vitest",
  "test:coverage": "vitest run --coverage",
  "test:e2e": "playwright test",
  "test:e2e:ui": "playwright test --ui",
  "test:e2e:report": "playwright show-report",
  "test:all": "npm run test && npm run test:e2e"
}
```

非 npm 项目把 `test:all` 里的 `npm run` 换成对应命令。

`vitest.config.ts` 不存在时创建：

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    include: ['tests/unit/**/*.test.ts'],
    environment: 'node',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html']
    }
  }
})
```

如果项目要测组件渲染，而 `node` 环境不够，先说明，再询问是否改用 `jsdom` 或 `happy-dom`。不要擅自改环境。安装 `jsdom` 或 `happy-dom` 前，也按当前 Node 版本确认兼容版本，并等用户确认。

Vue 或 React 项目要测组件文件时，单独的 `vitest.config.ts` 不会自动带上 `vite.config.ts` 里的框架插件。导入 `.vue` 会报需要 `@vitejs/plugin-vue`；导入 `.jsx` 或 `.tsx` 组件时，React 项目同理需要 `@vitejs/plugin-react`。需要测组件时，先说明这一点，经用户确认后再在 `vitest.config.ts` 中加入项目已经在用的对应插件。不要为此新装一个项目里没有的框架插件，除非用户同意。

Vue 项目需要测组件时，`vitest.config.ts` 示例：

```typescript
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [vue()],
  test: {
    include: ['tests/unit/**/*.test.ts'],
    environment: 'node',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html']
    }
  }
})
```

如果 `vite.config.ts` 配置了路径别名，例如 `@` 指向 `src`，在 `vitest.config.ts` 中配置同样的 `resolve.alias`。否则测试里的别名导入会找不到文件。已有别名配置时不要覆盖。

`playwright.config.ts` 不存在时，按方案创建，但 `baseURL`、`webServer.command` 和 `webServer.url` 必须改成第 1 步检测到的开发服务器。默认只启用 Chromium。

安装后做一次最小验证：

- `npx vitest run`。如果失败信息是 `No test files found`，这只表示还没有单元测试文件，不代表配置错误。可以再运行 `npx vitest run --passWithNoTests` 确认配置能正常结束。其他失败才按配置错误处理。
- `npx playwright test --list`，确认配置能被读取。

然后告诉用户：必选工具已就绪，可选工具尚未安装。

## 3. 使用时提示用户选择工具和测试范围

用户要求写测试、补测试、跑测试或验收改动时，先根据改动内容给出推荐，再请用户确认。用户已经明确指定工具和范围时，按用户的指定执行，只在明显不合适时提醒一次。

用户不必自己写 Vitest 或 Playwright 代码。用户直接说要测试某个功能时，例如“测试登录功能”，按下面做：

1. 找到这个功能相关的代码、页面和已有测试。
2. 用白话列出准备覆盖的正常情况、异常情况和边界情况，并标明每项建议用 Vitest 还是 Playwright。
3. 请用户确认工具和这些情况。确认前不要写测试，也不要运行。
4. 确认后由你编写或补充测试并运行。不要要求用户手写测试代码。
5. 用白话回报：通过了几条、失败了哪条、失败原因是什么，以及哪些情况没有覆盖。附上实际运行结果，不要只说“已经测过”。

推荐规则：

| 测试对象 | 推荐 |
| --- | --- |
| 工具函数、业务计算、状态管理、组件内部逻辑、Mock、异常输入 | Vitest |
| 页面展示、跳转、表单完整流程、登录注册、真实交互、浏览器兼容、视觉回归 | Playwright |
| 状态变化同时影响页面结果 | 以 Vitest 为主，必要时补 Playwright |

同时说明不要用 Playwright 测所有函数，也不要用 Vitest 代替完整业务流程。

向用户确认两件事：

1. 用 Vitest、Playwright，还是两者都用。
2. 测试范围：哪些文件、函数、页面或业务流程；只跑相关测试，还是跑全部。

用户确认前，不要扩大范围，也不要默认跑全量端到端测试。

执行顺序沿用方案：

1. 分析需求，识别正常、异常和边界条件。
2. 改业务代码时，同步编写或更新 Vitest 单元测试。
3. 执行 Vitest。
4. 涉及页面和流程时，执行 Playwright。
5. 失败时根据日志、截图和 Trace 定位。先判断是业务代码的问题，还是测试本身写错，例如定位器、断言、导入路径或测试数据不对。把判断和依据告诉用户。
6. 测试写错时，可以修正测试后重跑。业务代码有问题时，先说明准备改哪里，等用户同意后再改。不要为了让测试通过而放宽断言，也不要在用户同意前修改业务代码。
7. 重新执行相关测试。
8. 给出测试报告。未满足已确认的验收范围时，不要把任务说成已完成。

## 4. 在合适时机提示安装可选工具

可选工具只提示，用户同意后才安装。用户拒绝后，同一轮对话里不要反复追问。
同意安装可选工具时，也先按当前 Node 和已安装的 Playwright 版本推荐具体版本，再次确认后再安装。

先判断当前正在使用的 Agent，再推荐可选工具。可以从产品名称、可用命令和项目里的配置目录判断，例如 `.cursor/`、`.codex/`、`.claude/`、`.github/`。判断不了时，直接问用户当前用的是哪个 Agent。不要默认当成 Cursor。

按当前 Agent 推荐：

| 当前 Agent | 推荐的可选增强 |
| --- | --- |
| Cursor | Playwright MCP + Test Agents |
| Codex | Playwright CLI + Test Agents |
| Claude Code | Playwright CLI 或 MCP + Test Agents，二者先选一个 |
| GitHub Copilot、VS Code、Gemini CLI 或其他支持 MCP 的 Agent | 需要浏览器操作时优先 MCP，并加上 Test Agents |
| 当前 Agent 不支持 MCP | 改推荐 CLI，并说明原因 |
| 暂不需要 AI 操作浏览器 | 只使用 Playwright Test，可按需再加 Test Agents |

共同规则：

- Test Agents 用于 AI 规划、生成和修复测试，各 Agent 都可以推荐。
- CLI 和 MCP 都能让 Agent 操作浏览器，能力有重叠。一开始不要同时配置这两个。
- 用户明确指定了 CLI 或 MCP 时，按用户的指定，只在它与当前 Agent 明显不匹配时提醒一次。

适合提示的时机：

1. 必选工具刚配置完成，且用户接下来要让 AI 批量生成测试用例时，提示 Test Agents。
2. 测试用例较多、需要探索应用并生成测试计划，或失败后需要分析并修复测试脚本时，提示 Test Agents。同时说明：Healer 修的可能是测试脚本，不代表业务缺陷已经修好；生成的测试仍由 Playwright Test 执行。
3. 需要在真实页面上点击、输入、查看页面结构，而正式 Playwright 用例还不足以完成探索时，按上表推荐 MCP 或 CLI。
4. 当前是 Codex，或当前 Agent 不能使用 MCP 时，提示 CLI。
5. 用户只是运行已有的单元测试或端到端测试时，不要提示安装可选工具。

提示时写清楚：工具名、为什么现在适合、它不会替代 Playwright 和 Vitest、安装后会增加什么配置。等用户同意。

不要把 AI 探索结果当成正式验收。正式结论仍以 Vitest 和 Playwright 的执行结果为准。

## 完成时的说明

每次结束时简短说明：

- 环境是否适合，依据是什么。
- 推荐了哪些工具版本，用户是否确认，必选工具是新安装、原本已有，还是因为冲突或版本不兼容而没有安装。
- 用户选择的工具和测试范围。
- 是否提示了可选工具，用户是否同意安装。
- 测试是否通过，以及未覆盖的范围。
