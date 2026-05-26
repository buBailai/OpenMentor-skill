# OpenMentor 路由全表 · v1.4.0

> Skill v1.4.0 · 参考自 `OpenMentor/app.py` **V1.4.0**（2026-05-25）。所有路由都基于 `<BASE_URL>` 拼接（默认 `http://localhost:5001` 或局域网 IP）。带 `@login_required` 的路由必须先用 session 登录；带 `@campus_admin_required` 的仅 campus 形态 + admin 可访问。

> 形态区分：`OPENMENTOR_EDITION` 环境变量取 `community`（默认） / `campus`。校园版多出 `/campus/*` 路由族。

---

## 1. 通用 / 系统

| 路径 | 方法 | 说明 | 登录 |
|---|---|---|---|
| `/login` | GET/POST | 登录页 / 提交（`username`/`password`） | ✗ |
| `/logout` | GET | 登出 | ✓ |
| `/` | GET | 首页 | ✗ |
| `/manifest.json` | GET | PWA manifest | ✗ |
| `/sw.js` | GET | PWA service worker | ✗ |
| `/profile` | GET/POST | 个人设置（修改密码 / AI 配置）；校园版强制改密走这里 | ✓ |
| `/changelog` | GET | 更新日志页（V1.2 起，跟随 `CHANGELOG.md` 自动滚动） | ✓ |
| `/plaza` | GET | 公开导师广场 | ✓ |
| `/api/system/init` | POST | 系统初始化；**校园版返回 403** | ✗ |
| `/test_api_key` | POST/OPTIONS | 测试 API Key | ✓ |
| `/api/checkin` | POST | 首页打卡（form `province`，V1.1.4 加） | ✗ |
| `/api/checkin/stats` | GET | 打卡热力图统计（按行政区） | ✗ |

---

## 2. AI 导师模块（`/assistant/*`）

| 路径 | 方法 | 关键字段 / 返回 |
|---|---|---|
| `/assistant/list` | GET | HTML 列表 |
| `/assistant/create` | GET/POST | multipart, 字段见 SKILL.md 2A.1 |
| `/assistant/edit/<id>` | GET/POST | multipart, 同 create + `reset_expires` / `remove_avatar` |
| `/assistant/<id>` | GET | 详情页 HTML（含二维码） |
| `/assistant/<id>/toggle` | POST | 启用 / 禁用（紧急熔断） |
| `/assistant/<id>/delete` | POST | 删除 |
| `/assistant/<id>/clone` | POST | 克隆 |
| `/assistant/<id>/export` | GET | 下载 `.json` 模板 |
| `/assistant/import` | GET/POST | 表单 `template_file` 或 `template_json` |
| `/assistant/generate_prompt` | POST | multipart `role/audience/dos/donts/tone/existing_draft + files`，返回 `{generated_prompt}` |
| `/assistant/optimize_prompt` | POST | JSON `{current_prompt, optimization_goals}`，返回 `{optimized_prompt}` |

### 2.x 审计 / 报告

| 路径 | 方法 | 备注 |
|---|---|---|
| `/assistant/<id>/audit` | GET | 审计页 HTML |
| `/api/assistant/<id>/audit/conversations` | GET | 会话列表 JSON |
| `/assistant/<id>/audit/<conv_id>` | GET | 单会话 HTML |
| `/api/assistant/<id>/audit/<conv_id>/messages` | GET | 消息流 JSON |
| `/assistant/<id>/audit/<conv_id>/block` | POST | 封禁该会话 |
| `/assistant/<id>/audit/student/block` | POST | form `student_class/student_name`（按姓名跨设备封禁） |
| `/assistant/<id>/audit/export` | GET | 导出 Excel |
| `/assistant/<id>/audit/student_report` | POST | form `student_class/student_name[/stream=1/prompt=<可覆盖>]` |
| `/assistant/<id>/audit/class_report` | POST | form `class_name[/stream=1/prompt=<可覆盖>/selected_students[]=班级\|姓名]`（V1.4 起支持勾选学生） |
| `/assistant/<id>/audit/reports` | GET | query `report_type/student_class/student_name` |
| `/assistant/<id>/audit/reports/<report_id>` | GET | 报告详情 |
| `/assistant/<id>/audit/reports/<report_id>/delete` | POST | 删除报告 |

### 2.y 导师广场（V1.2 起；V1.4 加公共广场同步 + 校内广场）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/api/assistant/<id>/share_to_plaza` | POST | form `subject/level/purpose/nickname/school` |
| `/api/plaza/clone` | POST | form `template_id` |
| `/api/plaza/public/templates` | GET | **V1.4** 拉公共广场模板（含同步刷新机制） |
| `/api/campus/plaza/templates` | GET | **校园版** 校内广场列表；普通教师只看 `status=active` |
| `/api/campus/plaza/templates/<template_id>/toggle` | POST | **校园版 admin** 切换某模板可见性 |

### 2.z 学生端聊天（不需要登录）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/chat/<task_id>` | GET | 学生端入口（未识别 → 填身份页；已识别 → 聊天室） |
| `/chat/<task_id>/identify` | POST | form `student_class/student_name`，下发 cookie |
| `/chat/<task_id>/leave` | POST | 清 cookie |
| `/api/chat/<task_id>/history` | GET | 拉历史 |
| `/api/chat/<task_id>/upload` | POST | 学生上传图片 / 文件 |
| `/api/chat/<task_id>/generate_image` | POST | AI 生图 |
| `/api/chat/<task_id>/message` | POST | 发消息（SSE 流式） |
| `/api/chat/<task_id>/end` | POST | 结束会话 |
| `/api/chat/<task_id>/rate` | POST | 评分 👍/👎 |

---

## 3. 班级花名册（`/roster*`）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/roster` | GET | HTML 入口 |
| `/roster/template.xlsx` | GET | 下载模板 |
| `/roster/export.xlsx` | GET | 导出当前花名册 |
| `/roster/import` | POST | multipart `file/mode=merge\|replace` |
| `/roster/add` | POST | form `class_name/student_name/student_no/notes` |
| `/roster/<entry_id>/delete` | POST | 删一行 |
| `/roster/clear_class` | POST | form `class_name` |
| `/roster/clear` | POST | 清空全部 |
| `/roster/class_options/save` | POST | form `options_text`（自由模式班级选项） |
| `/roster/class_options/clear` | POST | 清空选项 |

---

## 4. 学情大屏（`/analytics`）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/analytics` | GET | HTML 大屏 |
| `/api/analytics/data` | GET | query `assistant_id/class_name/days`，返回完整 JSON |

JSON 返回结构：
```jsonc
{
  "summary": {"active_students", "active_classes", "total_messages", "total_user_messages",
              "total_tokens", "blocked_hits", "satisfaction_pct", "thumbs_up", "thumbs_down"},
  "daily_messages": [{"date", "user", "assistant"}, ...],
  "class_activity": [{"class_name", "messages", "students"}, ...],
  "top_students":   [{"name", "class_name", "messages"}, ...],
  "assistant_distribution": [{"title", "messages"}, ...],
  "satisfaction": {"up", "down", "unrated"},
  "top_keywords": [{"keyword", "hits"}, ...],
  "hour_heatmap": [{"hour", "count"}, ...]
}
```

---

## 5. QuickForm 模块（`/dashboard`, `/task/*`, `/create_task`, `/import_task*`）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/dashboard` | GET | 任务列表 |
| `/create_task` | GET/POST | form `title/description` + 多文件 `file/file_2/file_3` |
| `/task/<numeric_id>` | GET | 任务详情（含数据使用矩阵 / HTML 附件下载 + 在线编辑入口） |
| `/task/<numeric_id>/data` | GET | 数据列表页 |
| `/task/<numeric_id>/upload` | POST | multipart `file` 上传附件到任务（教师素材，非学生提交） |
| `/task/<numeric_id>/attachment/<attachment_id>/edit` | GET/POST | **V1.4** HTML 附件在线编辑器；POST `content` + `encoding`；GET 可加 `?action=repair` 触发"一键修复旧链接"模式 |
| `/task/<numeric_id>/prompt_matrix/sync` | POST | **V1.4** 数据使用矩阵手动同步（远程数据源 → 本地） |
| `/edit_task/<numeric_id>` | GET/POST | 同 create + `remove_attachments[]` |
| `/delete_task/<numeric_id>` | POST | 删任务 |
| `/delete_submission/<sub_id>` | POST/GET | 删一条数据 |
| `/clear_all_submissions/<numeric_id>` | GET | 清空数据 |
| `/delete_multiple_submissions/<numeric_id>` | POST | form `submission_ids` |
| `/delete_attachment/<attachment_id>` | POST | 删任务附件 |
| `/export/<numeric_id>` | GET | 导出 CSV |
| `/export_json/<numeric_id>` | GET | 导出 JSON |

### 5.x 从 QuickForm 官网导入（V1.4 推荐先 test_connection + qf/list）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/api/qf/test_connection` | POST | 测 quickform.cn 凭据（form `username/password`） |
| `/api/qf/list` | GET | 拉 quickform.cn 任务列表（JSON） |
| `/import_task` | GET/POST | 老路由，向下兼容；form `username/password` |
| `/import_task_action/<apiid>` | GET | 触发导入（query `task_name`） |
| `/import_task_by_url` | GET | query `url`（含 `/api/<apiid>`） |
| `/import_task_from_file` | POST | multipart `task_file`（QuickForm zip） |

---

## 6. 数据采集 API（学生 / 第三方调用）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/api/<task_id>` | GET | 取全部提交（JSON） |
| `/api/<task_id>` | POST | 提交数据（JSON / form / multipart 含附件） |
| `/api/<task_id>` | OPTIONS | CORS 预检 |
| `/api/<task_id>/all` | GET | 等价 GET `/api/<task_id>`（301 重定向） |

POST 响应：`{"message":"提交成功", "attachments":[{name,url,size}], "upload_warnings":[]}`。

---

## 7. 智能分析（数据任务）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/analyze/<id>/smart_analyze` | GET | 智能分析页（预览提示词 + 数据统计） |
| `/generate_report/<id>` | GET/POST | 触发 AI 写分析报告 |
| `/download_report/<id>` | GET | 下载 HTML 报告 |

---

## 8. 附件操作（与采集页 / 大屏配合）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/attachment/reveal` | POST | form `path=<去掉前导/的相对路径>`，在服务器机器弹 Finder/Explorer |
| `/static/uploads/<filename>` | GET | 公开静态附件；HTML 文件可加 `download` 属性触发下载 |

---

## 9. 移动控制台（V1.3.0 新增，`/mobile` `/api/mobile/*`）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/mobile` | GET | 移动控制台总入口（HTML 给手机端） |
| `/mobile/assistant/<assistant_id>` | GET | 单个 AI 导师控制页 |
| `/api/mobile/assistants` | GET | 当前老师全部 AI 导师摘要 JSON |
| `/api/mobile/assistant/<id>/status` | POST | JSON `{status:"active"\|"disabled"}` 紧急熔断 / 启用 |
| `/api/mobile/assistant/<id>/settings` | POST | JSON `{allow_image_input, allow_file_upload, allow_image_generation, max_messages_per_student_daily}` |
| `/api/mobile/assistant/<id>/link` | POST | JSON `{expires_hours:1~168}` 重置学生链接时长 |
| `/api/mobile/assistant/<id>/blacklist` | POST | JSON `{categories:{violence:[...],porn:[...],jailbreak:[...],cheat:[...]}}` 覆盖式 |
| `/api/mobile/assistant/<id>/alerts` | GET | query `since_id/limit`，黑名单命中告警（轮询） |
| `/api/mobile/assistant/<id>/students` | GET | 学生列表（含是否被封） |
| `/api/mobile/assistant/<id>/student/block` | POST | JSON `{student_class, student_name}` 按姓名跨设备封禁 |

所有 `/api/mobile/*` 都要求当前 session 是该 AI 导师的 owner 教师；非 owner 会被 404 拒绝。

---

## 10. 校园管理（V1.3.0 起，仅 campus 形态，`/campus/*`）

普通教师可访问 `/profile`、`/campus/usage`（如果 admin 允许）等，但下面带 `@campus_admin_required` 的只有 admin 能调。

| 路径 | 方法 | 备注 |
|---|---|---|
| `/campus/teachers` | GET | admin：教师列表 + 搜索（query `q/page/per_page`） |
| `/campus/teachers` | POST | admin：新建教师（form `username/display_name/temp_password`） |
| `/campus/teachers/template.xlsx` | GET | admin：下载批导入模板（表头「手机号 / 姓名」） |
| `/campus/teachers/import` | POST | admin：multipart `file` 批量导入；默认密码 `openmentor` |
| `/campus/teachers/<user_id>/toggle` | POST | admin：启用 / 禁用 |
| `/campus/teachers/<user_id>/reset_password` | POST | admin：form `new_password`；重置后强制改密 |
| `/campus/usage` | GET | admin：学校级使用大屏（query `range=today\|7\|30\|90\|all` `user_id=all\|<uid>`） |

校园版 user 模型扩展字段：
```text
User.role                 # 'admin' / 'teacher'
User.is_active_flag       # bool，禁用账号不能登录
User.display_name         # 显示名（非账号）
User.force_password_change # bool，登录后强制修改临时密码
User.last_login_at        # 最近登录时间
```

旧个人版升级到 campus 时：
- 旧用户默认 active
- 旧用户默认不强制改密
- 如果没有 admin，最早创建的用户自动升级为 admin

---

## 11. 凭据缓存格式

`~/.claude/openmentor_credentials.json`：

```json
{
  "base_url": "http://192.168.1.10:5001",
  "username": "admin",
  "password": "openmentor",
  "lan_ip": "192.168.1.10",
  "edition": "community",
  "last_active_at": "2026-05-25T18:00:00+08:00"
}
```

字段说明：
- `base_url` — OpenMentor 服务地址（含协议 + 端口）
- `username` / `password` — 默认 `admin / openmentor`；首次配置时让用户确认
- `lan_ip` — 学生分享链接时优先用这个，不能用 `localhost`
- `edition` — `community` / `campus`，0.4 探测后回写，下次免再探
- `last_active_at` — 上次成功探活时间（ISO 8601），便于排查会话过期

---

## 12. 路由总表速查（按访问频次粗排）

**高频（每次任务都可能用）**：`/login` `/dashboard` `/task/<id>` `/api/<task_id>` `/assistant/list` `/assistant/<id>` `/assistant/create`

**做页面**：`/task/<id>/attachment/<aid>/edit` `/chat/<assistant_task_id>` `/attachment/reveal`

**审计 / 报告**：`/assistant/<id>/audit` `/assistant/<id>/audit/{student_report,class_report}` `/api/analytics/data`

**课堂应急**：`/mobile` `/api/mobile/assistant/<id>/{status,settings,link,alerts}`

**校园 admin**：`/campus/teachers` `/campus/usage` `/api/campus/plaza/templates/<tid>/toggle`

**导师协作**：`/plaza` `/api/plaza/public/templates` `/api/assistant/<id>/share_to_plaza` `/api/plaza/clone`

**低频但很关键**：`/test_api_key`（API Key 不通时排查）、`/api/qf/test_connection`（导入 quickform 任务时）、`/task/<id>/prompt_matrix/sync`（矩阵远程同步）
