# Product Refinement Skill

AI 原生产品设计与精修技能 · AI-native product design and refinement for coding agents.

适用于 Web、App、SaaS 和桌面产品，覆盖全局体检、设计减法、竞品研究、视觉重构、像素级精修、中文排版、空状态、微交互和实际验收。

## 安装 / Installation

需要 Node.js、npm 和访问目标仓库的权限。

```bash
npx skills add nebulahu/product-refinement-skill --skill product-refinement
```

全局安装到 Claude Code 和 Codex / Global installation for Claude Code and Codex:

```bash
npx skills add nebulahu/product-refinement-skill --skill product-refinement -a claude-code codex -g -y
```

安装器 / Installer: [vercel-labs/skills](https://github.com/vercel-labs/skills).

## 使用 / Usage

Claude Code: `/product-refinement`；Codex: `$product-refinement`。也可以用自然语言描述目标。

| 模式 / Mode | 用途 / Purpose |
| --- | --- |
| audit | 只读体检 / Read-only audit |
| refine | 有范围的持续精修 / Scoped refinement |
| redesign | 设计重构 / Redesign |
| verify | 质量验收 / Verification |

示例 / Examples:

- 全面走查项目，不修改代码，按优先级输出问题与证据。
- 使用 refine 模式优化首页，修复共性问题并验证核心路径。
- Audit the current product and prioritize actionable UX issues without editing files.
- Refine the current interface, preserve existing behavior, and report verification results.

## 文件 / Files

- [SKILL.md](skills/product-refinement/SKILL.md): 核心工作规范 / Core instructions
- [Quality checklist](skills/product-refinement/references/quality-checklist.md)
- [Delivery template](skills/product-refinement/references/delivery-template.md)
- [Evaluation cases](skills/product-refinement/references/evaluation-cases.md)

## 版本 / Version

Initial release candidate: v1.0.0. The skill is framework-independent; it does not bundle runtime code or require an npm package of its own. Verification in a live coding agent is required before claiming end-to-end compatibility.

## License

[MIT](LICENSE).
