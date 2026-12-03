# 插件手动新增网址 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 插件弹窗新增「＋ 新增网址」入口，不访问页面也能手动填名称/地址添加导航条目。

**Architecture:** 复用现有添加表单（`showAdd`/`addPrefill`），新按钮只是以空预填打开同一表单；新增 `state.addFocusSrc` 控制焦点落地址框还是名称框。

**Tech Stack:** 原生 HTML/CSS/JS（Chrome MV3 扩展 popup），无构建、无测试框架。

**Spec:** `docs/superpowers/specs/2026-12-03-extension-manual-add-design.md`

## Global Constraints

- 只改 `extension/popup.html`、`extension/popup.js`、`extension/popup.css`，不动 `background.js`、native host、导航站页面。
- 右键菜单行为保持现状。
- 文案、样式沿用现有 `.btn.small` / `.toolbar` 风格；UI 文字为中文。
- 本仓库无测试框架（无 package.json）：验证 = `node --check` 语法检查 + 加载未打包扩展手工核对清单，不做自动化测试。

## Review Focus

手工核对时按此清单检查（规格未逐一写明、但容易踩的行为）：
1. 「新增网址」打开的表单必须全空（不得残留上次输入或当前页预填），光标在地址框。
2. 手输非法地址（如 `abc def`）→ 提示「地址不合法（需 http/https）」，不产生条目。
3. 同一分类下重复地址 → 提示「该分类下已存在此地址」；不同分类允许同地址（与现有 doAdd 行为一致；注意 doMove 移动是禁止跨分类重复的，两者策略本就不同）。
4. 「添加当前页」行为不得改变：仍预填当前标签页、焦点仍在名称框。
5. 切换分类 chip 时表单收起、不留半填状态（现有行为，验证未被破坏）。

---

### Task 1: 新增网址入口（按钮 + 空表单 + 焦点 + 布局）

**Files:**
- Modify: `extension/popup.html:17-20`（toolbar）
- Modify: `extension/popup.js:14-23`（state）、`extension/popup.js:191-209`（renderAddForm）、`extension/popup.js:392-399`（add-open case）、`extension/popup.js:437-444`（btnAdd handler）
- Modify: `extension/popup.css:106-121`（.toolbar）

**Interfaces:**
- Consumes: 现有 `state.showAdd`、`state.addPrefill`、`renderAddForm()`、`render()`，均不改签名。
- Produces: `state.addFocusSrc`（boolean，true 时表单焦点落 `#addSrc`，否则 `#addAlt`）；HTML 新按钮 `id="btnAddNew"`。

- [x] **Step 1: popup.html 工具栏加按钮**

在 `#btnAdd` 之后加一行（沿用 `.btn.small`）：

```html
<button id="btnAddNew" class="btn small">＋ 新增网址</button>
```

- [x] **Step 2: popup.css 工具栏允许换行，防止 380px 内挤爆**

`.toolbar` 规则块加一行 `flex-wrap: wrap;`；`.toolbar input` 规则块加一行 `min-width: 130px;`（放不下时筛选框整体换行，按钮保持一行）。

- [x] **Step 3: popup.js 加焦点状态字段**

`state` 对象（`addPrefill` 之后）加 `addFocusSrc: false,`，注释 `// 打开添加表单时焦点是否落在地址框`。

- [x] **Step 4: popup.js renderAddForm 按状态聚焦**

`renderAddForm()` 末尾的 `$('addAlt').focus();` 改为：

```js
if (state.addFocusSrc) $('addSrc').focus();
else $('addAlt').focus();
```

- [x] **Step 5: popup.js 三个打开入口显式设置焦点状态**

- `btnAddNew` 监听器（新增，放在 `btnAdd` 监听器旁边）：

```js
$('btnAddNew').addEventListener('click', () => {
    state.showAdd = true;
    state.addPrefill = { alt: '', src: '' };
    state.addFocusSrc = true;
    render();
});
```

- `$('btnAdd').addEventListener` 回调内加 `state.addFocusSrc = false;`（`addPrefill` 赋值之后）。
- click 委托里 `case 'add-open':` 内加 `state.addFocusSrc = false;`。

- [x] **Step 6: 语法检查**

Run: `node --check extension/popup.js`
Expected: 无输出（语法通过）。

- [ ] **Step 7: 手工核对（待用户在浏览器执行）**

浏览器 `chrome://extensions` 重新加载扩展，打开 popup，逐条核对：
上面 Review Focus 的 5 项 + 新增网址→填名称/地址→选分类→添加 出现在列表并 toast「已添加（未保存到文件）」
+ 右键菜单「添加到 Guide 导航」→ 打开 popup：仍预填、焦点在名称框
+ 表单开着时新建分类（点＋→建）：已输入的名称/地址保留、焦点回到原输入框（对应审查 Important #1 的回归项）。

- [x] **Step 8: Commit**

```bash
git add extension/popup.html extension/popup.js extension/popup.css
git commit -m "feat: 插件支持手动新增网址"
```
