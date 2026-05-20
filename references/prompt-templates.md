# OpenMentor 内置参考提示词

这些提示词是 OpenMentor 在 `task_detail.html` 里给老师的"复制按钮"用的，已经过项目作者打磨。做数据采集页 / 大屏时复用这些提示词去喂 AI，能避开常见坑。

> **分类（与 dev 页面一致）**
> - 📥 **数据采集页面** — 用来让 AI 生成收学生数据 / 附件 / 作品的 HTML：
>   1. 基础提交版
>   2. 带附件提交版
>   3. AI 导师悬浮球版
> - 📊 **数据大屏页面** — 用来让 AI 生成查看 / 分析 / 展示提交结果的页面：
>   4. 打开服务器本地文件夹版

---

## 1. 基础提交版（数据采集页面）

适用于：纯文字字段（无附件）的采集页面。

```text
创建完应用后，以 POST 方式向 '<BASE_URL>/api/<TASK_ID>' 发送数据
```

实际 HTML 模板里：
```html
<form id="f">
  <input name="student_name" />
  <input name="answer" />
  <button type="button" onclick="submit()">提交</button>
</form>
<script>
async function submit() {
  const fd = new FormData(document.getElementById('f'));
  const body = Object.fromEntries(fd.entries());
  const r = await fetch('<BASE_URL>/api/<TASK_ID>', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });
  alert((await r.json()).message);
}
</script>
```

---

## 2. 带附件提交版（数据采集页面 · V1.1.3+）

适用于：要让学生上传图片 / 文档 / 音视频的页面。

```text
创建带附件上传的 HTML 表单 → form 设 method="POST" 和 enctype="multipart/form-data"，
附件用 <input type="file" name="字段名">；用 fetch + new FormData(form) 提交到
"<BASE_URL>/api/<TASK_ID>"，不要手动设 Content-Type
```

关键坑位（必须严格遵守）：
- ✅ `<form enctype="multipart/form-data">`
- ✅ `<input type="file" name="字段名">`（多文件就多个 input）
- ✅ `new FormData(form)` 自动序列化所有字段（含文件）
- ❌ **绝对不要** `fetch(url, { headers: {'Content-Type': 'multipart/form-data'} })` —— 浏览器需要自己加 boundary，手动设会丢 boundary 导致后端解析不到附件
- 服务端会把附件存到 `static/uploads/quickform/<日期>/<任务ID>/` 并在数据 JSON 中追加 `_attachments` 字段

HTML 模板：
```html
<form id="f" enctype="multipart/form-data">
  <input name="student_name" />
  <input type="file" name="screenshot" accept="image/*" />
  <input type="file" name="paper" />
</form>
<button type="button" onclick="submit()">提交</button>
<script>
async function submit() {
  const r = await fetch('<BASE_URL>/api/<TASK_ID>', {
    method: 'POST',
    body: new FormData(document.getElementById('f')),
    // 注意：不要设 Content-Type
  });
  const result = await r.json();
  alert(result.message);
  if (result.attachments) console.log('附件 URL:', result.attachments);
}
</script>
```

POST 响应里 `attachments[]` 包含每个附件的 `name` `url` `size`，前端可立即显示缩略图。

---

## 3. AI 导师悬浮球版（数据采集页面）

适用于：在采集页 / 教学工具页右下角嵌一个「AI 导师」悬浮球，学生答题时遇到困难可即时调出 AI 导师小窗求助。**前置条件：用户先有一个 AI 导师，并能拿到它的 11 位 task_id**（用 GET `/assistant/list` 解析 HTML 或者用户手动给）。

```text
请在这个 HTML 页面右下角增加一个「AI 导师」悬浮球：右下角固定显示圆形按钮，
点击后弹出小窗；小窗顶部显示「AI 导师」和关闭按钮，主体用 iframe 嵌入 AI 导师
学生访问链接（把链接替换成 "<BASE_URL>/chat/<ASSISTANT_TASK_ID>"）；
桌面端小窗约 380px × 560px，手机端接近全屏宽度、高度约 75vh；
不要破坏原页面表单、按钮、样式和 JavaScript；
所有 CSS 和 JavaScript 写在当前 HTML 文件里；
请输出完整 HTML 代码
```

实施要点：
- `<ASSISTANT_TASK_ID>` 是 11 位随机串（不是数字 id）；从 `/assistant/list` 详情页或 `<BASE>/assistant/<id>` 详情页的二维码链接里抽
- 学生扫码 + iframe 嵌入两条路径都共用 `/chat/<task_id>` 入口，cookie 跟着 iframe 域走
- 悬浮球本身只是 UI 包装，OpenMentor 后端不需要任何额外配置
- 小窗内 OpenMentor 会按 `_check_assistant_accessible` 检查（链接是否过期 / 是否启用 / 是否封禁），过期或熔断时会自动渲染 `chat_unavailable.html`
- 学生身份（班级 + 姓名）走标准对话流程：iframe 首次加载会出现 chat_identity 填写页
- **桌面端 380×560 / 手机端宽接近 100%、高 75vh** 是项目作者给的推荐尺寸，沿用

HTML 模板片段（嵌入到已有页面的 `</body>` 之前即可）：
```html
<button id="omFab" aria-label="呼出 AI 导师"
        style="position:fixed;right:20px;bottom:20px;width:56px;height:56px;border-radius:50%;border:none;background:#B8463E;color:#fff;font-size:24px;cursor:pointer;box-shadow:0 4px 16px rgba(0,0,0,.2);z-index:9998;">🤖</button>

<div id="omPanel" role="dialog" aria-hidden="true"
     style="display:none;position:fixed;right:20px;bottom:88px;width:380px;height:560px;background:#fff;border-radius:12px;box-shadow:0 8px 24px rgba(0,0,0,.18);overflow:hidden;z-index:9999;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#F7F4EC;border-bottom:1px solid #E5E0D8;">
    <strong style="color:#2D2A24;">AI 导师</strong>
    <button id="omClose" style="background:none;border:none;font-size:20px;cursor:pointer;color:#6B6760;">×</button>
  </div>
  <iframe src="<BASE_URL>/chat/<ASSISTANT_TASK_ID>" style="border:none;width:100%;height:calc(100% - 41px);"></iframe>
</div>

<style>
  @media (max-width: 640px) {
    #omPanel { right:5%; left:5%; width:90%; height:75vh; bottom:80px; }
  }
</style>

<script>
  const fab = document.getElementById('omFab');
  const panel = document.getElementById('omPanel');
  fab.addEventListener('click', () => {
    panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
  });
  document.getElementById('omClose').addEventListener('click', () => {
    panel.style.display = 'none';
  });
</script>
```

常见用法：
- 在 2B.3 制作的采集页底部追加悬浮球（让学生填表过程中可问 AI 导师）
- 在 2B.4 制作的数据大屏里追加悬浮球（让老师看大屏时可问 AI 导师协助分析 —— iframe 里身份选自己即可）
- 与任何第三方教学 HTML（书签、教程、习题页）配合，零侵入嵌入 AI 导师

---

## 4. 打开服务器本地文件夹版（数据大屏页面）

适用于：大屏 / 数据看板里给附件加「📁 打开服务器文件夹」按钮，让运行 OpenMentor 那台电脑的 Finder / Explorer 高亮该文件 —— **自部署场景免下载**。

```text
想给附件加「📁 打开服务器文件夹」按钮（自部署场景免下载直接看）→ 发 POST 到
"<BASE_URL>/attachment/reveal"，body 用 FormData 设 path=附件 url 去掉开头的 /
（例：static/uploads/quickform/.../xxx.png）；会在跑 OpenMentor 那台电脑上弹出
Finder / 资源管理器并高亮该文件
```

注意：
- 只在自部署本机有效（学生设备上点这个按钮没意义）
- `path` 字段去掉前导 `/`；服务端校验路径合法性，越界会被拒
- 适合做"教师投屏审查作业"场景

HTML 模板：
```html
<button onclick="revealOnHost('static/uploads/quickform/2026-05/abc.png')">📁 本机打开</button>
<script>
async function revealOnHost(path) {
  const fd = new FormData();
  fd.set('path', path);
  await fetch('<BASE_URL>/attachment/reveal', { method: 'POST', body: fd });
}
</script>
```

---

## 5. AI 帮老师写 system prompt（PROMPT_META_TEMPLATE）

OpenMentor 内部用，参数：
- `role` 角色定位
- `audience` 目标学生
- `dos` 期望行为
- `donts` 禁止行为
- `tone` 语气与风格
- `material_section` 老师上传的素材
- `draft_section` 老师已有的草稿

输出要求：开篇明确角色身份 + 教学法定位 → 3-5 条具体行为准则 → 1 个示范对话片段 → 明确边界 → 800 字以内 → 直接输出正文（不要包 markdown 代码块）。

调用方式：POST `/assistant/generate_prompt` multipart，返回 `{ generated_prompt }`。

---

## 6. AI 优化已有 system prompt（PROMPT_OPTIMIZE_TEMPLATE）

参数：
- `current_prompt` 老师现有的 system prompt
- `optimization_goals` 优化方向（如"更适合小学生"/"增加互动性"）

输出要求：保留原 prompt 有价值的部分 → 针对性优化 → 教学法兜底（用户要"AI 直接给答案"时改成"先引导后给答案"） → 完整新版（不要 diff） → 800 字内 → 直接输出正文。

调用方式：POST `/assistant/optimize_prompt` JSON `{ current_prompt, optimization_goals }`，返回 `{ optimized_prompt }`。

---

## 7. AI 学情报告 prompt 结构（仅作模仿参考）

**单学生报告**（POST `/assistant/<id>/audit/student_report`）输出结构：
- 一、学习画像（提问类型 / 关注学科 / 学习风格）
- 二、知识盲点（2-5 条 + 学生原话佐证）
- 三、AI 互动效果（评分 / 学生是真思考还是要答案 / AI 是否到位）
- 四、安全与态度（黑名单触发 / 提问态度）
- 五、给老师的建议（2-3 条具体可操作）
- 字数 800-1200，事实导向、不空泛

**班级报告**（POST `/assistant/<id>/audit/class_report`）输出结构：
- 一、整体使用情况
- 二、共性知识盲点（3-6 条）
- 三、提问类型分布
- 四、AI 互动质量
- 五、值得关注的学生（最多 3-5 名）
- 六、教学改进建议（3 条）
- 字数 1200-1800

如果用户要"自己用 AI 出一份学情报告"但不走 OpenMentor 后端 —— 可以把这套结构作为提示词给到他选的 LLM。
