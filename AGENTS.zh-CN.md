# 仓库指南

## 项目结构与模块组织

本仓库是一个用于研究与分析的 TypeScript 源码快照。主要代码位于 `src/`，其中 `src/main.tsx` 是 CLI 入口，`src/commands/` 存放命令实现，`src/tools/` 存放 Agent 工具模块，`src/components/` 存放 Ink/React 终端 UI 组件，`src/hooks/` 存放 React Hooks，`src/services/` 存放 API 与集成逻辑，`src/utils/` 存放共享工具函数。辅助图片位于 `assets/`，当前主要在 `assets/omx/` 下。仓库根目录的 Markdown 文件用于说明归档背景和相关分析。

## 构建、测试与开发命令

当前检出内容不包含 `package.json`、锁文件或构建配置，因此无法从仓库根目录稳定复现 `bun install`、`npm test` 或 `tsc` 等标准命令。开发和分析时优先使用代码检索命令：

- `rg "pattern" src/` 快速搜索源码内容。
- `rg --files src/tools` 列出工具模块文件。
- `Get-Content README.md -TotalCount 120` 在 Windows PowerShell 中查看项目背景。

如果后续恢复了 package manifest，请先在本文档中补充准确的安装、构建、Lint 和测试命令，再将其作为标准流程使用。

## 编码风格与命名约定

源码使用 TypeScript 和 TSX。遵循现有模块风格：函数与变量使用 camelCase，React 组件与类使用 PascalCase，目录按功能分组，例如 `commands`、`tools`、`services`、`utils`。优先保持模块小而聚焦，并将相关 UI、prompt、常量或 schema 文件就近放置，可参考 `src/tools/*/` 的组织方式。编辑归档源码时，应保留既有 import 风格和格式习惯。

## 测试指南

当前快照中没有测试文件，也没有配置测试运行器。新增测试时，应将测试文件放在被测代码附近，并使用 `*.test.ts` 或 `*.test.tsx` 命名，同时在本文档中记录对应运行命令。手动验证时，可使用 `rg` 检查相关调用路径，审阅 TypeScript 类型，并明确记录因缺少构建元数据而无法执行的行为。

## 提交与 Pull Request 指南

当前检出目录不是 Git 仓库，因此无法读取本地提交历史。提交信息建议使用简短的祈使句，例如 `Document archive contributor workflow` 或 `Clarify tool module structure`。Pull Request 应说明修改动机、涉及的文件或区域、已执行的验证步骤；如果修改 Markdown 图片或终端 UI 文档，应附带截图。

## 安全与研究范围

请将本仓库视为教育用途的归档资料，而非官方上游或生产包。不要提交密钥、凭证或可能促进滥用的操作说明。除非维护者明确要求代码重建，否则变更应聚焦于文档、分析和清晰标注的研究笔记。
