# OpenMentor 路由全表

> 参考自 `OpenMentor/app.py` v1.2.2。所有路由都基于 `<BASE_URL>` 拼接（默认 `http://localhost:5001` 或局域网 IP）。带 `@login_required` 的路由必须先用 admin session 登录。

## 1. 通用 / 系统

| 路径 | 方法 | 说明 | 登录 |
|---|---|---|---|
| `/login` | GET/POST | 登录页 / 提交（`username`/`password`） | ✗ |
| `/logout` | GET | 登出 | ✓ |
| `/` | GET | 首页 | ✗ |
| `/manifest.json` | GET | PWA manifest | ✗ |
| `/sw.js` | GET | PWA service worker | ✗ |
| `/profile` | GET/POST | 个人设置（修改密码 / AI 配置） | ✓ |
| `/changelog` | GET | 更新日志页 | ✓ |
| `/plaza` | GET | 导师广场 | ✓ |
| `/api/system/init` | POST | 系统初始化 | ✗ |
| `/test_api_key` | POST/OPTIONS | 测试 API Key | ✓ |

## 2. AI 导师模块（`/assistant/*`）

| 路径 | 方法 | 关键字段 / 返回 |
|---|---|---|
| `/assistant/list` | GET | HTML 列表 |
| `/assistant/create` | GET/POST | multipart, 字段见 SKILL.md 2A.1 |
| `/assistant/edit/<id>` | GET/POST | multipart, 同 create + `reset_expires` / `remove_avatar` |
| `/assistant/<id>` | GET | 详情页 HTML（含二维码） |
| `/assistant/<id>/toggle` | POST | 启用 / 禁用 |
| `/assistant/<id>/delete` | POST | 删除 |
| `/assistant/<id>/clone` | POST | 克隆 |
| `/assistant/<id>/export` | GET | 下载 `.json` 模板 |
| `/assistant/import` | GET/POST | 表单 `template_file` 或 `template_json` |
| `/assistant/generate_prompt` | POST | multipart `role/audience/dos/donts/tone/existing_draft + files`，返回 `{generated_prompt}` |
| `/assistant/optimize_prompt` | POST | JSON `{current_prompt, optimization_goals}`，返回 `{optimized_prompt}` |
| `/api/assistant/<id>/share_to_plaza` | POST | form `subject/level/purpose/nickname/school` |
| `/api/plaza/clone` | POST | form `template_id` |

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
| `/assistant/<id>/audit/student_report` | POST | form `student_class/student_name[/stream=1]` |
| `/assistant/<id>/audit/class_report` | POST | form `class_name[/stream=1]` |
| `/assistant/<id>/audit/reports` | GET | query `report_type/student_class/student_name` |
| `/assistant/<id>/audit/reports/<report_id>` | GET | 报告详情 |
| `/assistant/<id>/audit/reports/<report_id>/delete` | POST | 删除报告 |

### 2.y 学生端聊天（不需要登录）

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

## 5. QuickForm 模块（`/dashboard`, `/task/*`, `/create_task`, `/import_task*`）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/dashboard` | GET | 任务列表 |
| `/create_task` | GET/POST | form `title/description` + 多文件 `file/file_2/file_3` |
| `/task/<numeric_id>` | GET | 任务详情 |
| `/task/<numeric_id>/data` | GET | 数据列表页 |
| `/task/<numeric_id>/upload` | POST | multipart `file` 上传附件到任务（教师素材，非学生提交） |
| `/edit_task/<numeric_id>` | GET/POST | 同 create + `remove_attachments[]` |
| `/delete_task/<numeric_id>` | POST | 删任务 |
| `/delete_submission/<sub_id>` | POST/GET | 删一条数据 |
| `/clear_all_submissions/<numeric_id>` | GET | 清空数据 |
| `/delete_multiple_submissions/<numeric_id>` | POST | form `submission_ids` |
| `/delete_attachment/<attachment_id>` | POST | 删任务附件 |
| `/export/<numeric_id>` | GET | 导出 CSV |
| `/export_json/<numeric_id>` | GET | 导出 JSON |
| `/import_task` | GET/POST | 从 quickform.cn 导入（form `username/password`）|
| `/import_task_action/<apiid>` | GET | 触发导入（query `task_name`）|
| `/import_task_by_url` | GET | query `url`（含 `/api/<apiid>`） |
| `/import_task_from_file` | POST | multipart `task_file`（QuickForm zip） |
| `/api/qf/test_connection` | POST | 测试 quickform.cn 凭据 |
| `/api/qf/list` | GET | 拉 quickform.cn 任务列表 |

## 6. 数据采集 API（学生 / 第三方调用）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/api/<task_id>` | GET | 取全部提交（JSON） |
| `/api/<task_id>` | POST | 提交数据（JSON / form / multipart 含附件） |
| `/api/<task_id>` | OPTIONS | CORS 预检 |
| `/api/<task_id>/all` | GET | 等价 GET `/api/<task_id>`（301 重定向） |

POST 响应：`{"message":"提交成功", "attachments":[{name,url,size}], "upload_warnings":[]}`。

## 7. 智能分析（数据任务）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/analyze/<id>/smart_analyze` | GET | 智能分析页（预览提示词 + 数据统计） |
| `/generate_report/<id>` | GET/POST | 触发 AI 写分析报告 |
| `/download_report/<id>` | GET | 下载 HTML 报告 |

## 8. 附件操作（与采集页 / 大屏配合）

| 路径 | 方法 | 备注 |
|---|---|---|
| `/attachment/reveal` | POST | form `path=<去掉前导/的相对路径>`，在服务器机器弹 Finder/Explorer |

## 9. 凭据缓存格式

`~/.claude/openmentor_credentials.json`：

```json
{
  "base_url": "http://192.168.1.10:5001",
  "username": "admin",
  "password": "openmentor",
  "lan_ip": "192.168.1.10",
  "last_active_at": "2026-05-19T12:42:00+08:00"
}
```

`lan_ip` 用来在打印学生分享链接时优先取（不能用 `localhost` 给学生）。
