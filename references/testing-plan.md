# Vibe Coding Web 前端自动化测试方案

本方案以 Playwright + Vitest 为核心测试体系，将 Playwright AI 工具体系 作为可选增强能力，适用于 Vue、React、TypeScript、Vite 等主流 Web 前端技术栈，重点面向 Codex、Cursor、Claude Code 等 AI 编程模式。

## 一、最终技术选型

**核心必选方案**

**Playwright**

# E2E

端到端自动化测试

**Vitest**

# Unit

单元测试

**可选增强：Playwright AI 工具体系**

按需启用

- Playwright Test Agents
- Playwright CLI
- Playwright MCP

| 工具 | 核心职责 | 选型 |
| --- | --- | --- |
| Playwright | 页面、交互、业务流程、浏览器测试 | 必选 |
| Vitest | 函数、业务逻辑、状态管理测试 | 必选 |
| Playwright Test Agents | AI 规划、生成、修复测试 | 可选 |
| Playwright CLI | AI Agent 浏览器操作 | 可选 |
| Playwright MCP | 通过 MCP 提供浏览器操作能力 | 可选 |

选型原则：

1. Playwright 负责真实浏览器中的自动化测试。
2. Vitest 负责代码逻辑层面的单元测试。
3. Playwright AI 工具体系负责增强 AI 的测试规划、生成、执行和浏览器操作能力。
4. AI 增强工具不替代核心测试框架。

## 二、Playwright：端到端自动化测试

**核心必选**

官网： Playwright 官方文档

### 主要能力

| 测试能力 | 具体内容 |
| --- | --- |
| 页面测试 | 页面加载、路由跳转、页面内容 |
| 交互测试 | 点击、输入、选择、拖拽、提交 |
| 表单测试 | 表单校验、错误提示、数据提交 |
| 业务流程测试 | 登录、注册、搜索、订单等 |
| 网络测试 | API 请求、响应、异常、超时 |
| 浏览器测试 | Chromium、Firefox、WebKit |
| 视觉测试 | 页面截图、截图差异对比 |
| 调试能力 | 截图、视频、Trace、执行日志 |
| 并行执行 | 多测试用例并行运行 |

### 适用测试场景

1. 登录、注册、退出。
2. 菜单导航、页面跳转。
3. 表格、分页、筛选、搜索。
4. 表单输入、提交、校验。
5. 弹窗、下拉框、Tab 切换。
6. 权限控制及不同用户角色。
7. API 请求失败、异常提示。
8. 核心业务完整流程。
9. 页面布局和视觉回归。

## 三、Vitest：单元自动化测试

**核心必选**

官网： Vitest 官方文档

### 主要能力

| 测试能力 | 具体内容 |
| --- | --- |
| 函数测试 | 工具函数、数据转换 |
| 业务逻辑测试 | 计算规则、业务判断 |
| 状态管理测试 | Pinia、Redux 等状态逻辑 |
| 组件逻辑测试 | 组件属性、事件、内部逻辑 |
| Mock 测试 | 模拟函数、模块、接口依赖 |
| 异常测试 | 异常输入、错误处理 |
| 覆盖率 | 统计代码测试覆盖情况 |

### 适用测试场景

1. 数据格式转换。
2. 金额计算、日期计算。
3. 表单校验规则。
4. 权限判断逻辑。
5. 状态管理及状态变化。
6. API 数据处理。
7. 工具函数和公共方法。
8. 组件内部业务逻辑。

## 四、Playwright AI 工具体系（可选增强）

**可选，不属于基础测试依赖**

这部分专门用于增强 Vibe Coding 的 AI 自动化测试能力。

Playwright 提供了三类值得关注的 AI 工具：

1. **Playwright Test Agents**

**优先推荐**

AI 测试规划、生成和修复。

- Planner：探索应用，生成测试计划。
- Generator：根据测试计划生成 Playwright 测试代码。
- Healer：执行测试，分析失败并尝试修复测试。

官方文档

2. **Playwright CLI**

**Codex 优先考虑**

为 Coding Agent 提供浏览器操作能力。

- 浏览网页、点击、输入、导航。
- 获取页面结构和交互信息。
- 辅助 AI 探索页面和验证功能。
- 适合编码过程中的快速浏览器检查。

官方文档

3. **Playwright MCP**

通过 MCP 协议让 AI Agent 调用浏览器操作能力。

- 浏览器导航。
- 页面元素识别。
- 点击、输入、选择。
- 页面状态检查。
- 辅助探索性测试。

官方文档

### 三种工具的职责划分

| 工具 | 主要定位 | 推荐使用场景 |
| --- | --- | --- |
| Test Agents | 测试生成和维护 | 自动生成测试用例 |
| CLI | Agent 浏览器操作 | Codex 自主操作浏览器 |
| MCP | Agent 工具调用 | 支持 MCP 的 AI 编程环境 |

注意：

- Test Agents 生成的测试代码仍然由 Playwright Test 执行。
- Healer 可能修复的是测试脚本，不代表业务代码缺陷已经修复。
- CLI 和 MCP 能力存在一定重叠，不建议一开始同时配置。
- AI 探索结果不能代替确定性测试和正式验收。

### 推荐启用策略

| 使用环境 | 推荐配置 |
| --- | --- |
| Codex | Playwright CLI + Test Agents |
| Cursor | Playwright MCP + Test Agents |
| Claude Code | Playwright CLI 或 MCP + Test Agents |
| 暂不使用 AI 浏览器操作 | 只使用 Playwright Test |

以上是建议配置，并不意味着所有 AI 编程工具都必须同时安装三种工具。

## 五、两种核心测试工具的职责划分

| 测试对象 | Vitest | Playwright |
| --- | --- | --- |
| 工具函数 | 主要 | — |
| 业务计算逻辑 | 主要 | — |
| 状态管理 | 主要 | 辅助验证 |
| 组件内部逻辑 | 主要 | — |
| 组件实际交互 | — | 主要 |
| 页面展示 | — | 主要 |
| 页面跳转 | — | 主要 |
| 表单完整流程 | — | 主要 |
| 完整业务流程 | — | 主要 |
| 浏览器兼容性 | — | 主要 |

基本原则：

- 独立逻辑优先使用 Vitest。
- 涉及真实浏览器行为使用 Playwright。
- 不要用 Playwright 测试所有函数。
- 不要用 Vitest 替代完整业务流程测试。

## 六、推荐项目目录结构

以 Vue 3 + TypeScript + Vite 项目为例：

```text
project/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── stores/
│   └── utils/
│
├── tests/
│   ├── unit/
│   │   ├── utils/
│   │   ├── stores/
│   │   └── services/
│   │
│   └── e2e/
│       ├── auth/
│       ├── user/
│       ├── business/
│       └── regression/
│
├── vitest.config.ts
├── playwright.config.ts
└── package.json
```

AI 增强工具配置可以放在项目级 Agent 配置或开发环境配置中，不需要改变核心测试目录。

## 七、环境安装与配置

### 1. 安装核心依赖

```bash
# Vitest
npm install -D vitest @vitest/coverage-v8

# Playwright
npm install -D @playwright/test

# 安装 Chromium
npx playwright install chromium
```

### 2. package.json 配置

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:report": "playwright show-report",
    "test:all": "npm run test && npm run test:e2e"
  }
}
```

### 3. Vitest 配置示例

```typescript
// vitest.config.ts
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

### 4. Playwright 配置示例

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  retries: 1,

  reporter: [
    ['list'],
    ['html', { open: 'never' }]
  ],

  use: {
    baseURL: 'http://localhost:5173',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure'
  },

  projects: [
    {
      name: 'chromium',
      use: {
        browserName: 'chromium'
      }
    }
  ],

  webServer: {
    command: 'npm run dev -- --host 127.0.0.1',
    url: 'http://127.0.0.1:5173',
    reuseExistingServer: !process.env.CI
  }
})
```

## 八、Vibe Coding 自动化测试执行流程

## AI 开发与测试闭环

1. **需求分析**

   AI 分析需求，识别正常场景、异常场景和边界条件，制定测试计划。
2. **代码开发**

   AI 编写业务代码，同时编写 Vitest 单元测试。
3. **单元测试**

   执行 Vitest，检查函数、状态和业务逻辑。
4. **端到端测试**

   执行 Playwright，模拟真实用户操作，验证页面及业务流程。
5. **AI 辅助探索（可选）**

   使用 CLI / MCP 操作浏览器，或者使用 Test Agents 生成测试用例。
6. **问题修复**

   AI 分析失败日志、截图和 Trace，定位问题并修复。
7. **回归测试**

   重新执行相关测试，确认修复没有引入新的问题。
8. **任务验收**

   生成测试报告，满足验收条件后才允许完成开发任务。

## 九、最终选型与实施建议

# 最终技术方案

**基础必选**

**Playwright + Vitest**

负责全部正式自动化测试。

**可选增强**

**Playwright AI 工具体系**

- Test Agents：AI 测试规划、生成、修复。
- CLI：Coding Agent 浏览器操作。
- MCP：MCP 环境下的浏览器操作。

**推荐实施顺序**

1. 先配置 Playwright + Vitest。
2. 建立测试目录、测试策略和执行命令。
3. 将测试纳入 AI 编程流程。
4. 再按实际需要引入 Test Agents。
5. 根据 AI 编程工具的能力选择 CLI 或 MCP。

最终原则：核心测试体系保持简单、稳定、可重复；AI 增强能力按需启用。 这样既能控制个人项目的维护成本，也能逐步构建适用于多个 Web 项目的统一 Vibe Coding 测试体系。
