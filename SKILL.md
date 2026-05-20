---
name: OpenMentor-skill
description: OpenMentor 本地服务的统一管家。启动时先探活，再引导用户在「AI 导师模块」（AI 导师 / 班级花名册 / 学情大屏 / 对话审计 / 学情报告）与「QuickForm 模块」（数据任务 / 数据采集页 / 数据大屏 / 智能分析）之间选择，然后引导完成新建、编辑、查看、导入导出、制作交互页面与可视化大屏等所有操作。当用户提到「OpenMentor」、「AI 导师」、「学情大屏」、「花名册」、「数据任务」、「QuickForm 大屏」、「OpenMentor 怎么用」、「帮我用 OpenMentor 做 X」等场景时触发。
---

# OpenMentor 全功能管家 Skill

OpenMentor 是基于 QuickForm 2.0 二次开发的开源 AI 助教平台（厦门市演武小学 信息中心 · 白鹭辉老师 · MIT），开源仓库 https://github.com/buBailai/OpenMentor 。本 skill 让你用聊天方式驱动 OpenMentor 的所有功能。

## 核心理念

- **永远先探活**：本 skill 启动的第一件事就是检查 OpenMentor 服务是否在跑，没跑就引导启动。
- **模块二选一**：探活通过后让用户选模块——AI 导师模块还是 QuickForm 模块——再进入对应子菜单。
- **能用 API 就用 API**：所有操作优先用 HTTP API（先登录拿 cookie，再调路由），不能用 API 的（纯前端可视化、二维码扫描等）就用 `open` 命令开浏览器，给用户清晰的下一步指引。
- **数据采集页 / 大屏 = 当下产出**：当用户需要做"带 QuickForm 数据采集功能的页面"或"数据大屏"，直接复用 OpenMentor 内置的 3 段参考提示词（见 `references/prompt-templates.md`），生成单文件 HTML 并保存到当前工作目录。

---

## 步骤 0：探活

每次启动 skill 都做这一步。

### 0.1 读取 / 探测 base URL

凭据缓存文件路径：`~/.claude/openmentor_credentials.json`，结构：
```json
{
  "base_url": "http://192.168.1.x:5001",
  "username": "admin",
  "password": "openmentor"
}
```

按以下顺序确定 `base_url`：

1. **优先读缓存**
   ```bash
   cat ~/.claude/openmentor_credentials.json 2>/dev/null
   ```
   若 `base_url` 存在直接进入 0.2 探测。

2. **自动检测本机局域网 IP + 5001**
   ```python
   import socket
   s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
   s.connect(("8.8.8.8", 80))
   ip = s.getsockname()[0]
   s.close()
   print(ip)
   ```
   拼成 `http://<ip>:5001` 后做 0.2 探测。
   同时也尝试 `http://localhost:5001` 作为兜底。

3. **询问用户**：自动检测失败再让用户手动输入。

### 0.2 探测端口

```bash
curl -s -o /dev/null -w "%{http_code}" <BASE_URL>/login
```

- 返回 `200`：服务在跑，进入步骤 0.3 登录。
- 连接失败 / 超时：告诉用户"OpenMentor 服务未启动"，给出启动指引：
  - macOS / Linux：在 OpenMentor 目录运行 `./start.sh` 或 `python app.py`
  - Windows 免安装包：双击 `OpenMentor启动器.bat`
  - 询问是否要自动尝试启动（只在用户明确同意时执行，且要提示对方"启动后会占用终端，需另开窗口"）
- 返回其他状态码：报错给用户看，等他处理。

### 0.3 登录（拿 session cookie）

默认凭据 `admin / openmentor`，从缓存读取（首次询问后再保存）。

```python
import urllib.request, urllib.parse, http.cookiejar, json, os

CRED_PATH = os.path.expanduser("~/.claude/openmentor_credentials.json")
cred = json.load(open(CRED_PATH))
BASE = cred["base_url"]

cj = http.cookiejar.CookieJar()
opener = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(cj))

data = urllib.parse.urlencode({
    "username": cred.get("username", "admin"),
    "password": cred.get("password", "openmentor"),
}).encode()
req = urllib.request.Request(f"{BASE}/login", data=data)
req.add_header("Content-Type", "application/x-www-form-urlencoded")
resp = opener.open(req)
# 登录成功会 302 跳到 /  ；可读 final url 判断
assert "/login" not in resp.geturl(), "登录失败：账号或密码不对"
print("已登录")
```

**保存 opener 句柄**到一个 Python 临时脚本里，后续所有调用都复用同一个会话。

登录成功后告诉用户：「✓ 已连上 OpenMentor 服务（<base_url>），账号 <username>」。

---

## 步骤 1：让用户选模块

直接问用户：

> 你想用哪个模块？
> 
> **A. AI 导师模块** — AI 导师管理 / 班级花名册 / 学情大屏 / 对话审计 / AI 学情报告 / 导师广场
> 
> **B. QuickForm 模块** — 数据任务管理 / 制作数据采集页 / 制作数据大屏 / 智能分析报告
> 
> 也可以直接告诉我要做什么（例如「给三年级数学做一个 AI 导师」「做一个班级投票页+大屏」「看一下学情大屏」），我会自动判断走哪条路径。

收到回答后：
- 用户明确选 A → 进入步骤 2A
- 用户明确选 B → 进入步骤 2B
- 用户描述具体需求 → 由你判断：
  - 涉及 `AI 导师` / `system prompt` / `学生扫码` / `花名册` / `对话审计` / `学情报告` / `学情大屏` / `导师广场` / `紧急熔断` → 走 A
  - 涉及 `表单` / `数据采集` / `投票` / `测验` / `打卡` / `大屏可视化` / `数据分析` / `导入 QuickForm 任务` → 走 B
  - 模糊不清时再追问一句

---

## 步骤 2A：AI 导师模块（路由 `/assistant/*` `/roster` `/analytics`）

子菜单（询问用户具体要做什么）：

### 2A.1 创建 AI 导师

收集字段（按需追问，必填项标 *）：
- `title` * — 助学名称
- `description` — 简介
- `system_prompt` * — 系统提示词（不会写就调用 2A.6 让 AI 生成）
- `welcome_message` — 学生欢迎语
- `selected_model_name` — `deepseek` / `doubao` / `qwen` / `glm` / `siliconflow` / `ollama`，默认沿用全局
- `roster_mode` — `off`（自由填写，默认） / `strict`（必须从花名册选）
- `allow_image_input` / `allow_file_upload` / `allow_image_generation` — bool（取决于模型能力，见下文）
- `max_messages_per_student_daily` — 默认 50
- `link_expires_hours` — 1~168 小时，默认 48
- `bk_*_enabled` 与 `bk_*_keywords` — 黑名单四类（`violence`/`porn`/`jailbreak`/`cheat`），用户没要求就保持默认

模型能力对照：
| key | 视觉理解 | 文生图 |
|---|---|---|
| deepseek | ✗ | ✗ |
| doubao | ✓ | ✓ |
| qwen | ✓ | ✓ |
| glm | ✓ | ✓ |
| siliconflow | ✓ | ✓ |
| ollama | ✗ | ✗ |

如果用户要开"文件上传"但选了 deepseek，提醒：deepseek 不能直接看图（OpenMentor 会把文件抽文字后再喂模型，仍可用）。要开"图片输入"或"AI 生图"必须配支持多模态的模型。

POST 表单（注意是 `application/x-www-form-urlencoded` 或 `multipart/form-data`，含头像时用 multipart）：

```python
form = {
    "title": "...",
    "description": "...",
    "system_prompt": "...",
    "welcome_message": "...",
    "selected_model_name": "deepseek",
    "roster_mode": "off",
    "allow_image_input": "on",       # 不勾时直接不传该字段
    "allow_file_upload": "on",
    "allow_image_generation": "on",
    "max_messages_per_student_daily": "50",
    "link_expires_hours": "48",
    "bk_violence_enabled": "on",
    "bk_porn_enabled": "on",
    "bk_jailbreak_enabled": "on",
    # cheat 默认不开
}
data = urllib.parse.urlencode(form).encode()
req = urllib.request.Request(f"{BASE}/assistant/create", data=data)
resp = opener.open(req)
# 成功跳到 /assistant/<id>
import re
m = re.search(r"/assistant/(\d+)", resp.geturl())
assistant_id = int(m.group(1))
```

创建完用 `open <BASE>/assistant/<id>` 打开详情页让用户看二维码。

### 2A.2 编辑 AI 导师

POST `/assistant/edit/<id>` 同 2A.1 字段；多两个：
- `reset_expires=on` + `link_expires_hours=...` 才会刷新链接有效期
- `remove_avatar=on` 删头像

POST 前先 GET `/assistant/edit/<id>` 拿现有值，复用未改字段（避免清空）。

### 2A.3 查看 / 列出 AI 导师

```python
resp = opener.open(f"{BASE}/assistant/list")
html = resp.read().decode("utf-8")
# 用正则或 BeautifulSoup 抽 (id, title, 状态, 消息数, 会话数)
```
列完询问用户要不要 `open` 浏览器进某一个。

### 2A.4 克隆 / 删除 / 紧急熔断

| 动作 | 路由 | 方法 |
|---|---|---|
| 克隆 | `/assistant/<id>/clone` | POST |
| 删除 | `/assistant/<id>/delete` | POST |
| 启用/禁用 | `/assistant/<id>/toggle` | POST |
| 导出模板 JSON | `/assistant/<id>/export` | GET（直接下载 `.json`） |

执行前一律二次确认（尤其是删除 / 禁用）。

### 2A.5 导入模板（同事分享）

```python
# 文件方式：POST multipart 到 /assistant/import，表单字段 template_file
# JSON 文本方式：POST form 到 /assistant/import，表单字段 template_json
```

### 2A.6 让 AI 帮老师写 / 优化 system prompt

| 场景 | 路由 | 表单字段 |
|---|---|---|
| 生成草稿 | `/assistant/generate_prompt` (multipart) | `role` / `audience` / `dos` / `donts` / `tone` / `existing_draft` / 多个 `files` |
| 优化已有 | `/assistant/optimize_prompt` (JSON) | `current_prompt` / `optimization_goals` |

要求用户至少给 `role` 或上传一份素材；返回 JSON `{generated_prompt}` 或 `{optimized_prompt}` 直接给用户看，让他确认后用 2A.2 写回。

### 2A.7 班级花名册 `/roster`

| 动作 | 路由 | 备注 |
|---|---|---|
| 看 / 列 | GET `/roster` | 解析 HTML |
| 下载模板 xlsx | GET `/roster/template.xlsx` | |
| 导入 xlsx | POST `/roster/import` multipart, `mode=merge` 或 `replace` | |
| 手动加一行 | POST `/roster/add`，form `class_name` `student_name` `student_no` `notes` | |
| 删一行 | POST `/roster/<entry_id>/delete` | |
| 清空某班 | POST `/roster/clear_class`, form `class_name` | |
| 清空全部 | POST `/roster/clear` | |
| 导出 xlsx | GET `/roster/export.xlsx` | |
| 自由模式班级选项 | POST `/roster/class_options/save` form `options_text`（每行 `年级: 班1, 班2` 或不带年级直接列班级） | 清空走 `/roster/class_options/clear` |

### 2A.8 学情大屏 `/analytics`

数据 API：`GET /api/analytics/data?assistant_id=all|<id>&class_name=all|<name>&days=7|30|90|180`

返回 JSON 包含 `summary` / `daily_messages` / `class_activity` / `top_students` / `assistant_distribution` / `satisfaction` / `top_keywords` / `hour_heatmap`。

用户说"看大屏"→ 直接 `open <BASE>/analytics`。
用户说"导出某段时间数据 / 生成给我看一份摘要"→ 调 API 拉 JSON，再用 markdown 给用户摘要 + 可保存为文件。

### 2A.9 对话审计 / 学情报告

| 动作 | 路由 |
|---|---|
| 审计入口 | GET `/assistant/<id>/audit` |
| 会话列表 JSON | GET `/api/assistant/<id>/audit/conversations` |
| 单会话消息 JSON | GET `/api/assistant/<id>/audit/<conv_id>/messages` |
| 封禁该会话 | POST `/assistant/<id>/audit/<conv_id>/block` |
| 按姓名封禁（含多设备） | POST `/assistant/<id>/audit/student/block` form `student_class` `student_name` |
| 导出全部对话 Excel | GET `/assistant/<id>/audit/export` |
| 生成单学生 AI 报告 | POST `/assistant/<id>/audit/student_report` form `student_class` `student_name` (`stream=1` 走 SSE) |
| 生成班级 AI 报告 | POST `/assistant/<id>/audit/class_report` form `class_name`（空 = 全部） |
| 报告历史列表 | GET `/assistant/<id>/audit/reports?report_type=student\|class&student_class=&student_name=` |
| 报告详情 | GET `/assistant/<id>/audit/reports/<report_id>` |
| 删除报告 | POST `/assistant/<id>/audit/reports/<report_id>/delete` |

SSE 流式版本会边写边推 `event: meta / delta / done / error`，调用方需要按事件类型组装。如果只是要拿到最终 markdown，直接走非流式（不传 `stream`），返回 JSON `{report, report_id, ...}`。

### 2A.10 导师广场

| 动作 | 路由 |
|---|---|
| 浏览 | GET `/plaza` |
| 分享某导师到广场 | POST `/api/assistant/<id>/share_to_plaza` form `subject` `level` `purpose` `nickname` `school` |
| 克隆别人分享的 | POST `/api/plaza/clone` form `template_id` |

分享前一定要做"公开 + 不可撤回"二次确认。

---

## 步骤 2B：QuickForm 模块（路由 `/dashboard` `/create_task` `/task/*` `/api/*` `/import_task*` `/analyze/*`）

子菜单：

### 2B.1 新建数据任务

```python
data = urllib.parse.urlencode({"title": "...", "description": "..."}).encode()
req = urllib.request.Request(f"{BASE}/create_task", data=data)
resp = opener.open(req)
# 跳到 /task/<numeric_id>
m = re.search(r"/task/(\d+)", resp.geturl())
numeric_id = int(m.group(1))

# 从详情页解析真实 task_id（11 位随机串）
html = opener.open(f"{BASE}/task/{numeric_id}").read().decode("utf-8")
real_task_id = re.search(r"/api/([A-Za-z0-9]{11})", html).group(1)
```

后续两个关键 URL：
- `SUBMIT_URL = f"{BASE}/api/{real_task_id}"` — POST 提交数据
- `FETCH_URL = SUBMIT_URL` — GET 拿全部数据（同地址、不同方法）

### 2B.2 编辑 / 查看 / 删除任务

| 动作 | 路由 |
|---|---|
| 详情 | GET `/task/<numeric_id>` |
| 数据列表（HTML） | GET `/task/<numeric_id>/data` |
| 编辑 | POST `/edit_task/<numeric_id>` form `title` `description` `remove_attachments[]` + 文件 |
| 删除任务 | POST `/delete_task/<numeric_id>` |
| 删一条数据 | POST `/delete_submission/<sub_id>` |
| 清空全部数据 | GET `/clear_all_submissions/<numeric_id>` |
| 批量删除 | POST `/delete_multiple_submissions/<numeric_id>` form `submission_ids[]` |
| 上传附件到任务 | POST `/task/<numeric_id>/upload` multipart `file` |
| 删附件 | POST `/delete_attachment/<attachment_id>` |
| 导出 CSV | GET `/export/<numeric_id>` |
| 导出 JSON | GET `/export_json/<numeric_id>` |

### 2B.3 制作"带 QuickForm 数据采集"的 HTML 页面

**这是 skill 的高频用途**。OpenMentor 内置了 4 段参考提示词（dev `task_detail.html` 数据提交说明区，2026-05-19 起按"📥 采集页 / 📊 大屏"分类）：

📥 **数据采集页面（3 段）**：
1. 基础提交版（无附件）
2. 带附件提交版（multipart）
3. **AI 导师悬浮球版**（在采集页右下角嵌 iframe → AI 导师对话）

📊 **数据大屏页面（1 段）**：
4. 打开服务器本地文件夹版

#### 流程

1. **先确认 / 创建任务**：如果用户已经有任务，让他给一个数字 id 或 11 位 task_id；否则走 2B.1 临时建一个。
2. **收集页面需求**：交互方式 / 字段（key + 中文含义 + 类型）/ 是否需要附件 / **是否需要嵌入 AI 导师悬浮球** / 风格（参考 `references/page-styles.md`）/ 适用人群。
3. **生成单文件 HTML**：
   - **没有附件**：直接 fetch POST JSON 到 `SUBMIT_URL`，使用 `references/prompt-templates.md` 的"1. 基础提交版"。
   - **有附件**：必须 `enctype="multipart/form-data"` + `<input type="file" name="...">` + `fetch(url, {method:'POST', body: new FormData(form)})`（**不要手动设 Content-Type**）。用"2. 带附件提交版"。
   - **要嵌 AI 导师悬浮球**：在生成的 HTML 底部追加悬浮球片段（见 `references/prompt-templates.md` 的"3. AI 导师悬浮球版"），iframe src 替换为 `<BASE>/chat/<ASSISTANT_TASK_ID>`。**先走 2B.3.5 拿到那个 11 位 ASSISTANT_TASK_ID**。
   - CDN 用国内可访问的：Tailwind / Alpine.js / Font Awesome 经 `cdn.jsdelivr.net`。
   - 提交成功要给学生明确反馈（弹窗 / Toast）。
4. **保存**到当前目录 `<任务名>_采集页.html`。
5. **提 3 条测试数据**：用 curl 或 requests POST `SUBMIT_URL`（如果有附件字段，提交时跳过附件或仅传一条带附件的）。
6. **可选**：用 `open <BASE>/task/<numeric_id>` 让用户看实时数据列表。

### 2B.3.5 给页面嵌「AI 导师悬浮球」（可作为独立动作）

任何 HTML 页面（采集页、大屏、第三方教学页、习题页）都可以这样嵌一个 AI 导师入口，零侵入。

流程：
1. **拿 ASSISTANT_TASK_ID**：
   ```python
   import re
   html = opener.open(f"{BASE}/assistant/list").read().decode("utf-8")
   # 列表页用 a href="/assistant/<numeric_id>" 链接进详情；
   # 详情页二维码 URL 是 /chat/<11 位 task_id>
   detail_html = opener.open(f"{BASE}/assistant/<numeric_id>").read().decode("utf-8")
   assistant_task_id = re.search(r"/chat/([A-Za-z0-9]{11})", detail_html).group(1)
   ```
   或者直接让用户从浏览器复制 `/chat/<task_id>` 链接给我。
2. **如果用户还没有 AI 导师**：先走 2A.1 创建一个（必须填 system_prompt），然后再回来。
3. **嵌入悬浮球**：复用 `references/prompt-templates.md` 的"3. AI 导师悬浮球版" HTML 片段，把 `<BASE_URL>` 和 `<ASSISTANT_TASK_ID>` 替换好。
4. **测试**：
   - 在桌面浏览器打开页面（要用 `<BASE>` 同源 / 局域网域名访问，**避免跨域 iframe** —— OpenMentor 没特别给 iframe 放行 CORS / CSP 头，跨设备访问时 cookie 不一定能带过去）。
   - 点悬浮球 → 看到 `chat_identity` 填身份页 → 填班级 + 姓名 → 进入对话。
   - 若 iframe 报 `chat_unavailable`，去 2A 检查那个 AI 导师有没有禁用 / 过期。
5. **提醒用户**：
   - 学生看悬浮球需要在跟 OpenMentor 同局域网下打开页面（同生扫码访问的网段）。
   - 悬浮球小窗里学生的对话同样会被审计（2A.9），跟扫码进入是完全等价的对话流。
   - 想给不同页面 / 不同年级配不同导师 → 各页面用各自的 ASSISTANT_TASK_ID 即可，一个老师可以无上限地建多个导师。

### 2B.4 制作数据可视化大屏

1. 先 `GET FETCH_URL` 拿到真实数据结构。
2. 基于数据结构 + 用户的可视化诉求生成 HTML（ECharts via `cdn.jsdelivr.net`，单文件 inline）。
3. 大屏要素：
   - 顶部摘要卡（参与人数 / 总条数 / 平均分等）
   - 主体 ECharts 图表（按用户需求）
   - 如果需要附件预览：用 `references/prompt-templates.md` 中"打开服务器本地文件夹版"提示词的思路，附件区域加 📁 按钮 POST `<BASE>/attachment/reveal` form `path=<rel path 去掉开头 />`，**注意只在自部署本机环境有效**。
   - 实时刷新：`setInterval(fetchAndRender, 10000)`
4. 保存为 `<任务名>_大屏.html`。

### 2B.5 智能分析报告（基于已采集的数据让 AI 写一份分析）

| 动作 | 路由 |
|---|---|
| 进入分析页 | GET `/analyze/<numeric_id>/smart_analyze` |
| 触发生成并写库 | GET `/generate_report/<numeric_id>` 或 POST | 流程见 app.py |
| 下载报告 HTML | GET `/download_report/<numeric_id>` |

对老师友好的做法：先调 `/analyze/<id>/smart_analyze` 拿预览提示词（HTML 里能解析出来），让用户确认后再触发 `/generate_report/<id>`。

### 2B.6 从 QuickForm 官网导入任务

需要 quickform.cn 账号（不是 OpenMentor 的 admin），先 POST `/import_task` form `username` `password` 拿列表，再 GET `/import_task_action/<apiid>?task_name=...` 触发导入。注意 OpenMentor 的拦截：不能用 `127.0.0.1` / `localhost`，必须用局域网 IP 才能导入。

---

## 步骤 3：完成后小结

无论走哪个分支，操作完都给用户一份简短小结：
```
✓ 已完成：<动作>
🔗 直达：<BASE><相对路径>   ← 可点开
📌 下一步建议：<例如：把链接发给学生 / 看大屏 / 编辑提示词>
```

---

## 通用规范

- **决不在 Skill 里硬编码任何账号 / IP / API Key**。所有可变量从 `~/.claude/openmentor_credentials.json` 读 / 写。
- **写入凭据前一定问用户**（首次配置 / 用户主动改）。
- **危险动作必须二次确认**：删除导师 / 删除任务 / 清空花名册 / 紧急熔断 / 发布到广场。
- **HTML 文件命名**：用中文 + 下划线，如 `三年级_数学练习_采集页.html`；同一任务的采集页和大屏文件名前缀保持一致。
- **遇到 OpenMentor 返回非 200**：先把响应正文打给用户看，不要静默吞错。
- **学生扫码 URL**：必须用局域网 IP 不能用 `localhost`（学生设备访问不到本机回环）。skill 在打印链接时优先选 LAN IP。
- **冻结模式**：若用户事先说过"不同步 / 不改动 / 等下版本"，本 skill 也按冻结理解 —— 只读不写。

---

## 参考资料（必读）

- `references/prompt-templates.md` — OpenMentor 内置的 3 段参考提示词（普通版 / 带附件版 / 打开本地文件夹版）+ AI 学情报告 prompt 结构
- `references/api-routes.md` — 路由全表（路径 / 方法 / 表单字段 / 返回值）
- `references/page-styles.md` — 学生端页面常用风格（沿用 quickform-teaching-tool 的 6 种风格目录）
