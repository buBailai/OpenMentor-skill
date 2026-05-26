# OpenMentor-skill

![version](https://img.shields.io/badge/skill-v1.4.0-B8463E?style=flat-square) ![openmentor](https://img.shields.io/badge/OpenMentor-V1.4.0-3FA9F5?style=flat-square) ![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[OpenMentor](https://github.com/buBailai/OpenMentor) 的 Claude Code 管家 Skill —— 让老师在聊天里就能驱动 OpenMentor 的所有功能。

> **Skill 版本：v1.4.0** · 对齐 OpenMentor 主项目 **V1.4.0（2026-05-25）**，支持个人版（community）与校园版（campus）两种形态。Skill 版本号始终跟 OpenMentor 主项目同步——主项目升 minor，skill 跟着升 minor。

> 适用于 [Claude Code](https://claude.com/claude-code) 及兼容 Anthropic Skill 规范的 Agent 客户端（Cherry Studio / Trae / OpenClaw 等）。

## 它能做什么

启动时先**探活 + 识别形态**（community / campus），再让你按形态选模块：

### 📚 A. AI 导师模块
- 创建 / 编辑 / 查看 / 克隆 / 删除 AI 导师（含黑名单四类 / 多模态开关 / 链接续期）
- 让 AI 帮你写 system prompt、优化已有 prompt
- 班级花名册（导入 / 添加 / 班级选项）
- 学情大屏（拉数据生成摘要）
- 对话审计 + 单生 / 班级 AI 学情报告（V1.4 支持勾选学生 + 自定义 prompt）
- 导师广场分享 / 克隆（含 V1.4 公共广场同步刷新）
- 紧急熔断、链接续期、KaTeX 数学/化学公式自动渲染

### 📥📊 B. QuickForm 模块
- 新建 / 编辑 / 查看 / 导出数据任务
- **一句话生成"带 QuickForm 数据采集"的 HTML 页面**（采集页内置 3 段提示词：基础提交 / 带附件 / AI 导师悬浮球）
- **生成 ECharts 数据可视化大屏**（含「基础数据大屏」+「📁 打开服务器本地文件夹」按钮支持）
- **V1.4 在线编辑已有 HTML 文件**（含"一键修复旧链接"）
- **V1.4 数据使用矩阵手动同步**
- 自动提交 3 条测试数据
- 调用 OpenMentor 智能分析报告
- 从 quickform.cn 导入任务（含 V1.4 `test_connection` / `qf/list` 路径）

### 📱 C. 移动控制台（V1.3 新增）
- 课堂应急一键熔断 / 启用
- 课堂常用开关（图片输入 / 文件上传 / AI 生图 / 每日上限）
- 重置学生链接有效期
- 黑名单分类与关键词维护
- 黑名单命中告警（轮询）
- 按姓名跨设备封禁学生

### 🏫 D. 校园管理（V1.3 起，仅 campus 形态 + admin）
- 教师账号增 / 改 / 启停 / 重置密码（Excel 批量导入）
- 学校级使用大屏（按时间 + 教师筛选）
- 校内导师广场审核（admin 切换可见性）

## 安装

把这个仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/buBailai/openMentor-skill.git ~/.claude/skills/OpenMentor-skill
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
- `做一个数据采集页` / `做一个数据大屏` / `数据任务` / `HTML 在线编辑`
- `给这个页面嵌一个 AI 导师悬浮球`
- `课堂里学生在乱问` / `紧急熔断` / `移动控制台`
- `学校` / `教师账号` / `批量导入老师` / `校园管理`（仅校园版可见）
- 或者直接说需求："给三年级数学做一个 AI 导师"、"做一个班级投票页 + 大屏"、"我的 AI 导师被滥用了，给我熔断"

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
  "lan_ip": "192.168.1.10",
  "edition": "community"
}
```

- `edition` 由 skill 启动时探测（看导航栏有没有「校园管理」），探完写回，下次免再探。
- skill 不会硬编码任何账号 / IP / API Key —— 改这个文件就能换实例。

## 前置依赖

- 已部署的 [OpenMentor](https://github.com/buBailai/OpenMentor) 本地服务（默认 `:5001` 端口）
- Python 3（用 urllib 维持 session cookie，标准库即可，无第三方依赖）
- 可选：`curl`（用于探活和 API 测试）

> macOS / Linux：在 OpenMentor 目录运行 `./start.sh`
> Windows 免安装包：双击 `OpenMentor启动器.bat`
> 校园版部署：`.env` 加 `OPENMENTOR_EDITION=campus`，首次启动自动迁移 user 表 schema（旧个人版数据保留，最早的用户自动升级为 admin）

## 与同类 skill 的关系

- [`quickform-teaching-tool`](https://github.com/wstlab/quickform) — QuickForm 官网版 + 本地版通用教学工具 skill
- **`OpenMentor-skill`（本仓库）** — OpenMentor 专用，覆盖 AI 导师 + QuickForm + 移动控制台 + 校园管理全部功能，提示词与路由都对齐 OpenMentor **V1.4.0+**

## 安全设计

- 删除导师 / 删除任务 / 清空花名册 / 紧急熔断 / 发布到公开广场 / 校园版禁用教师 / 校园版重置密码 —— 都会二次确认
- 学生扫码 URL 强制用 LAN IP（不能用 `localhost`，否则学生设备访问不到）
- 嵌入 AI 导师悬浮球的 iframe 需要同局域网域名访问（OpenMentor 没特别放行 CORS / CSP）
- 校园版禁止从聊天里调 `/api/system/init`（后端会返回 403，避免误初始化覆盖数据）
- 凭据文件本地存储，不上传任何外部服务

## 参考资料

- [`SKILL.md`](./SKILL.md) — 主流程（探活 → 形态识别 → 模块选择 → 子菜单 → 小结）
- [`references/api-routes.md`](./references/api-routes.md) — V1.4.0 完整路由全表（含校园版 / 移动控制台 / HTML 在线编辑 / 矩阵同步）
- [`references/prompt-templates.md`](./references/prompt-templates.md) — 5 段内置参考提示词 + 生成/优化 prompt 模板 + 学情报告 prompt 结构
- [`references/page-styles.md`](./references/page-styles.md) — 风格目录 + CDN + 设计要点

## 反馈与贡献

- Issues / PR：欢迎提 [github.com/buBailai/OpenMentor-skill](https://github.com/buBailai/OpenMentor-skill)
- OpenMentor 主项目：[github.com/buBailai/OpenMentor](https://github.com/buBailai/OpenMentor)

## 开源协议

[MIT License](./LICENSE) · Copyright © 2026 厦门市演武小学 信息中心
