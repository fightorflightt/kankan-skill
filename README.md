# /kankan

产品经理视角的 GitHub 项目解读器。给一个 GitHub 链接，自动生成一份深度分析报告：项目本质、README 逐句翻译、痛点、创新点、产品灵感、可行性、竞品格局、下一步行动。

## 安装

### Claude Code（推荐）

```bash
npx skills add fightorflightt/kankan-skill -g -a claude-code
```

### 其他支持 Agent Skills 的工具

```bash
npx skills add fightorflightt/kankan-skill -g
```

支持 Codex、Cursor、Copilot、Gemini CLI 等 50+ 平台。

## 使用

```
/kankan github.com/<owner>/<repo>
```

自动生成 HTML 报告并部署到 [kankan-reports](https://fightorflightt.github.io/kankan-reports/)。

## 报告内容

8 个模块：总览 → 痛点 → README 翻译 → 创新点 → 灵感卡片 → 产品化可行性 → 竞品格局 → 下一步行动

## 设计

黑白灰极简 + 红色强调。单文件 HTML，支持桌面端和移动端。
