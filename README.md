# md2jira-html-skill

A Claude Code skill that converts Markdown (MD) text into **Jira-compatible HTML** with inline CSS — ready to paste directly into Jira's HTML source editor.

---

## Features

- Converts all standard Markdown elements: headings, bold/italic, lists, code blocks, tables, blockquotes, links, images, horizontal rules, strikethrough
- All CSS is **inline** on each element — no external stylesheets, no `<style>` blocks, no JavaScript
- Output is a **clean HTML fragment** — no `<!DOCTYPE>`, `<html>`, `<head>`, `<meta>`, or `<body>` tags
- Uses Jira's standard color palette (`#172B4D`, `#0052CC`, `#DFE1E6`, `#F4F5F7`)
- Alternating table row backgrounds for readability
- HTML-escapes `<`, `>`, `&` inside code blocks

---

## Requirements

- [Claude Code](https://claude.ai/code) (the CLI tool)

---

## Installation

1. Copy `SKILL.md` into your Claude skills directory:

   ```bash
   mkdir -p ~/.claude/skills/md2jira-html-skill
   cp SKILL.md ~/.claude/skills/md2jira-html-skill/SKILL.md
   ```

2. That's it. Claude Code automatically picks up skills from `~/.claude/skills/`.

---

## Usage

Just describe what you want in plain language. The skill triggers whenever you mention converting to Jira HTML:

```
Convert this markdown to Jira HTML format: ...
```

```
I need to paste this into a Jira ticket, convert it to Jira HTML: ...
```

```
md to jira html: ...
```

Claude will produce a clean HTML fragment you can paste into Jira's **"HTML"** source editor (the `<>` button in the description toolbar).

---

## Example

**Input (Markdown):**

```markdown
## Release Notes v1.2

**What's new:**

- Faster login flow
- Dark mode support (beta)

> Note: Requires app version ≥ 3.0

### Fixed issues

| Issue | Description |
|-------|-------------|
| #101  | Login crash on iOS |
| #102  | Missing translations |
```

**Output (Jira HTML):**

```html
<h2 style="font-size:20px;font-weight:bold;color:#172B4D;margin:14px 0 6px 0;border-bottom:1px solid #DFE1E6;padding-bottom:3px;">Release Notes v1.2</h2>
<p style="margin:8px 0;line-height:1.6;"><strong style="font-weight:bold;">What's new:</strong></p>
<ul style="margin:8px 0;padding-left:24px;list-style-type:disc;">
  <li style="margin:4px 0;">Faster login flow</li>
  <li style="margin:4px 0;">Dark mode support (beta)</li>
</ul>
<blockquote style="border-left:4px solid #DFE1E6;margin:8px 0;padding:8px 16px;color:#5E6C84;background:#F4F5F7;">Note: Requires app version ≥ 3.0</blockquote>
<h3 style="font-size:16px;font-weight:bold;color:#172B4D;margin:12px 0 4px 0;">Fixed issues</h3>
<table style="border-collapse:collapse;width:100%;margin:8px 0;">
  <thead>
    <tr>
      <th style="border:1px solid #DFE1E6;background:#F4F5F7;padding:8px 12px;text-align:left;font-weight:bold;">Issue</th>
      <th style="border:1px solid #DFE1E6;background:#F4F5F7;padding:8px 12px;text-align:left;font-weight:bold;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border:1px solid #DFE1E6;padding:8px 12px;">#101</td>
      <td style="border:1px solid #DFE1E6;padding:8px 12px;">Login crash on iOS</td>
    </tr>
    <tr style="background:#FAFBFC;">
      <td style="border:1px solid #DFE1E6;padding:8px 12px;">#102</td>
      <td style="border:1px solid #DFE1E6;padding:8px 12px;">Missing translations</td>
    </tr>
  </tbody>
</table>
```

---

## Supported Markdown Elements

| Markdown | HTML Output |
|----------|-------------|
| `# H1` … `###### H6` | `<h1>` … `<h6>` with inline styles |
| `**bold**` | `<strong>` |
| `*italic*` | `<em>` |
| `~~strikethrough~~` | `<del>` |
| `` `inline code` `` | `<code>` with pill style |
| ` ```code block``` ` | `<pre><code>` |
| `- item` / `* item` | `<ul><li>` |
| `1. item` | `<ol><li>` |
| `> quote` | `<blockquote>` |
| `---` | `<hr>` |
| `[text](url)` | `<a href>` |
| `![alt](url)` | `<img>` |
| `\| table \|` | `<table>` with `<thead>/<tbody>` |

---

## How to Paste into Jira

1. In a Jira issue description or comment, click the **"…"** (more options) or find the **HTML / Source** button `<>`
2. Switch to **HTML** mode
3. Paste the output HTML directly
4. Switch back to the visual editor to preview

---

## License

MIT

---

## 中文說明

請見下方中文版。

---

# md2jira-html-skill（中文說明）

這是一個 **Claude Code** 技能（skill），可以將 Markdown（MD）文字自動轉換成 **Jira 相容的 HTML**，附帶 inline CSS，可直接貼入 Jira 的 HTML 原始碼編輯器。

## 特色

- 支援所有常見 Markdown 元素：標題、粗體/斜體、清單、程式碼區塊、表格、引用、連結、圖片、分隔線、刪除線
- 所有 CSS **直接寫在標籤的 `style` 屬性**，不使用外部樣式表或 `<style>` 區塊，不含 JavaScript
- 輸出為**純 HTML 片段**，不包含 `<!DOCTYPE>`、`<html>`、`<head>`、`<meta>`、`<body>` 等標籤
- 使用 Jira 標準配色（`#172B4D`、`#0052CC`、`#DFE1E6`、`#F4F5F7`）

## 需求

- [Claude Code](https://claude.ai/code)（CLI 工具）

## 安裝方式

1. 將 `SKILL.md` 複製到 Claude skills 目錄：

   ```bash
   mkdir -p ~/.claude/skills/md2jira-html-skill
   cp SKILL.md ~/.claude/skills/md2jira-html-skill/SKILL.md
   ```

2. 完成！Claude Code 會自動載入 `~/.claude/skills/` 目錄下的所有技能。

## 使用方式

在 Claude Code 中，只要用自然語言描述需求即可，技能會在以下情境自動觸發：

```
請將這段 markdown 轉成 Jira HTML 格式：...
```

```
我要把這段文字貼到 Jira，幫我轉成 Jira HTML：...
```

```
md to jira html: ...
```

Claude 會輸出可直接貼入 Jira 描述欄（HTML 原始碼模式）的 HTML 片段。

## 使用範例

**輸入（Markdown）：**

```markdown
## 版本 1.2 更新說明

**新功能：**

- 更快的登入流程
- 深色模式支援（測試版）

> 注意：需要 App 版本 ≥ 3.0

### 修復問題

| 編號 | 說明 |
|------|------|
| #101 | iOS 登入崩潰 |
| #102 | 翻譯缺漏 |
```

**輸出（Jira HTML）：**

```html
<h2 style="font-size:20px;font-weight:bold;color:#172B4D;...">版本 1.2 更新說明</h2>
<p style="margin:8px 0;line-height:1.6;"><strong style="font-weight:bold;">新功能：</strong></p>
<ul style="margin:8px 0;padding-left:24px;list-style-type:disc;">
  <li style="margin:4px 0;">更快的登入流程</li>
  <li style="margin:4px 0;">深色模式支援（測試版）</li>
</ul>
<blockquote style="border-left:4px solid #DFE1E6;...">注意：需要 App 版本 ≥ 3.0</blockquote>
...
```

## 如何貼入 Jira

1. 在 Jira 議題描述或留言欄，點擊 **HTML / 原始碼** 按鈕（`<>`）
2. 切換到 **HTML 模式**
3. 直接貼上輸出的 HTML
4. 切換回視覺化編輯器預覽結果

## 授權

MIT
