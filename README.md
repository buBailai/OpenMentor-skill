# OpenMentor-skill

[OpenMentor](https://github.com/buBailai/OpenMentor) 的 Claude Code 管家 Skill —— 让老师在聊天里就能驱动 OpenMentor 的所有功能。

> 适用于 [Claude Code](https://claude.com/claude-code) 及兼容 Anthropic Skill 规范的 Agent 客户端（Cherry Studio / Trae / OpenClaw 等）。

## 它能做什么

启动时先**探活**（检查本地 OpenMentor 服务是否在跑），再让你**二选一**：

### 📚 AI 导师模块
- 创建 / 编辑 / 查看 / 克隆 / 删除 AI 导师
- 让 AI 帮你写 system prompt、优化已有 prompt
- 班级花名册（导入 / 添加 / 班级选项）
- 学情大屏（拉数据生成摘要）
- 对话审计 + 单生 / 班级 AI 学情报告
- 导师广场分享 / 克隆
- 紧急熔断、链接续期

### 📥📊 QuickForm 模块
- 新建 / 编辑 / 查看 / 导出数据任务
- **一句话生成"带 QuickForm 数据采集"的 HTML 页面**（采集页内置 3 段提示词：基础提交 / 带附件 / AI 导师悬浮球）
- **生成 ECharts 数据可视化大屏**（含「📁 打开服务器本地文件夹」按钮支持）
- 自动提交 3 条测试数据
- 调用 OpenMentor 智能分析报告
- 从 quickform.cn 导入任务

## 安装

把这个仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/buBailai/OpenMentor-skill.git ~/.claude/skills/OpenMentor-skill
```

或者直接下载 zip 解压到 `~/.claude/skills/` 下，结构应该是：

```
~/.claude/skills/OpenMentor-skill/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── api-routes.md
    ├── prompt-templates.md
    └── page-styles.md
```

## 触发

在 Claude Code 对话里直接说，关键词会自动触发本 skill：

- `OpenMentor` / `打开 OpenMentor` / `OpenMentor 怎么用`
- `AI 导师` / `学情大屏` / `班级花名册` / `对话审计` / `学情报告` / `导师广场`
- `做一个数据采集页` / `做一个数据大屏` / `数据任务`
- `给这个页面嵌一个 AI 导师悬浮球`
- 或者直接说需求："给三年级数学做一个 AI 导师"、"做一个班级投票页 + 大屏"

## 凭据

首次运行 skill 会在以下路径建凭据缓存：

```
~/.claude/openmentor_credentials.json
```

```json
{
  "base_url": "http://192.168.1.10:5001",
  "username": "admin",
  "password": "openmentor",
  "lan_ip": "192.168.1.10"
}
```

skill 不会硬编码任何账号 / IP / API Key —— 改这个文件就能换实例。

## 前置依赖

- 已部署的 [OpenMentor](https://github.com/buBailai/OpenMentor) 本地服务（默认 `:5001` 端口）
- Python 3（用 urllib 维持 session cookie，标准库即可，无第三方依赖）
- 可选：`curl`（用于探活和 API 测试）

> macOS / Linux：在 OpenMentor 目录运行 `./start.sh`
> Windows 免安装包：双击 `OpenMentor启动器.bat`

## 与同类 skill 的关系

- [`quickform-teaching-tool`](https://github.com/wstlab/quickform) — QuickForm 官网版 + 本地版通用教学工具 skill
- **`OpenMentor-skill`（本仓库）** — OpenMentor 专用，覆盖 AI 导师 + QuickForm 全部功能，提示词与路由都对齐 OpenMentor v1.2.2+

## 安全设计

- 删除导师 / 删除任务 / 清空花名册 / 紧急熔断 / 发布到广场 —— 都会二次确认
- 学生扫码 URL 强制用 LAN IP（不能用 `localhost`，否则学生设备访问不到）
- 嵌入 AI 导师悬浮球的 iframe 需要同局域网域名访问（OpenMentor 没特别放行 CORS / CSP）
- 凭据文件本地存储，不上传任何外部服务

## 参考资料

- [`SKILL.md`](./SKILL.md) — 主流程（探活 → 模块二选一 → 子菜单 → 小结）
- [`references/api-routes.md`](./references/api-routes.md) — OpenMentor 路由全表
- [`references/prompt-templates.md`](./references/prompt-templates.md) — 4 段内置参考提示词 + 报告 prompt 结构
- [`references/page-styles.md`](./references/page-styles.md) — 风格目录 + CDN + 设计要点

## 反馈与贡献

- Issues / PR：欢迎提 [github.com/buBailai/OpenMentor-skill](https://github.com/buBailai/OpenMentor-skill)
- OpenMentor 主项目：[github.com/buBailai/OpenMentor](https://github.com/buBailai/OpenMentor)

## 开源协议

[MIT License](./LICENSE) · Copyright © 2026 厦门市演武小学 信息中心
