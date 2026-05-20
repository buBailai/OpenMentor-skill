# 数据采集页 / 大屏 风格目录

做 QuickForm 数据采集页或数据大屏时，先让用户选风格（可多选、可自描述），再按风格做 HTML。

## 6 种常用风格

1. **🎨 简洁现代风** — 卡片布局、清爽留白、Tailwind 灰色系。适合大多数场景。
2. **🌈 渐变炫彩风** — 鲜艳渐变、动态背景、glow 阴影。适合活跃课堂 / 投票打卡。
3. **🌙 深色暗黑风** — 深底荧光色、终端字体。适合编程 / 科技课、晚间投影。
4. **🎠 儿童友好风** — 圆润、明亮卡通、大字号。适合小学低年级。
5. **📊 学术严肃风** — 黑白灰、衬线标题、网格对齐。适合高中 / 大学、教研展示。
6. **🏛️ 演武小学风（OpenMentor 本身）** — `#F7F4EC` 米色背景 + `#141413` 黑字 + `#2D2A24` 深棕 + `#B8463E` 暖红强调。保持与 OpenMentor 站内 UI 一致。

## 必问的辅助信息

- **适用年龄 / 年级**：决定字体大小、复杂度（小学要更大字号、更少专业术语）
- **学科 / 主题**：决定配色（语文偏暖、数学偏冷、艺术大胆）
- **使用场景**：手机端 / 投影大屏 / 老师手持 iPad（影响断点和触控目标尺寸）
- **是否需要附件**：触发"带附件版"提示词路径，必须 multipart
- **是否需要即时反馈**：答对答错提示、得分、解析

## 国内可访问的 CDN

```html
<!-- Tailwind CSS -->
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>

<!-- Alpine.js（轻交互） -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3/dist/cdn.min.js"></script>

<!-- ECharts（大屏图表） -->
<script src="https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js"></script>

<!-- Font Awesome（图标） -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6/css/all.min.css">

<!-- KaTeX（数学公式，OpenMentor 站内默认带） -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16/dist/katex.min.js"></script>
```

## 大屏（投影展示）设计要点

- **比例**：默认 16:9，必要时 4:3；移动端单独做 break point
- **顶部摘要卡**：4-6 个核心指标（参与人数、总条数、平均分、满意度等），字号 ≥ 48px
- **图表区域**：2×2 或 3×2 网格；ECharts 配色用 OpenMentor 学情大屏同款（参考 `templates/analytics.html`）
- **附件预览**：列表行加 📎 / 📁 按钮；本机环境给「打开服务器文件夹」按钮
- **自动刷新**：`setInterval(refresh, 10000)`，刷新时无 spinner（用 ECharts setOption 平滑替换）
- **页脚**：小字显示数据接口 URL（方便老师二次开发）

## 采集页（学生端）设计要点

- **入口字段**：班级 + 姓名放在最显眼位置，回车跳到下一步
- **提交按钮**：单一主按钮，提交后即时反馈（弹窗 / Toast / 跳转感谢页）
- **错误处理**：网络失败时显式重试按钮，不要把表单内容清空
- **附件预览**：选完文件立即缩略图预览，让学生确认
- **触控目标**：≥ 44×44 px，重要按钮 ≥ 56×56 px

## 提交后的反馈页设计选项

- **简短致谢**：「感谢提交！老师会在下次课讲解共性问题」
- **得分卡**：考试 / 测验类适用，立即给出得分 + 排名前 N 占比
- **数据展示**：投票 / 调查类适用，提交完即看到当前班级聚合结果

---

## 文件命名约定

| 文件类型 | 命名 |
|---|---|
| 数据采集页 | `<任务名>_采集页.html` |
| 数据大屏 | `<任务名>_大屏.html` |
| 反馈页 | `<任务名>_反馈页.html`（如需独立） |
| 教师后台辅助页 | `<任务名>_后台.html` |

中文名 + 下划线；同一任务的几个文件保持前缀一致，方便归档。
