---
name: md2jira-html-skill
description: Converts Markdown (MD) text to Jira-compatible HTML with inline CSS. Use this skill whenever the user asks to convert markdown, md, or plain text to Jira HTML format, jira html, or wants HTML output suitable for pasting into Jira. Trigger on phrases like "convert to jira html", "md to jira", "markdown to jira html", "paste into jira", "jira compatible html", or any request to format text for Jira's HTML editor. Always use this skill when the target is Jira or JIRA, even if the user doesn't say "html" explicitly.
---

# Markdown to Jira HTML Converter

Convert Markdown (or plain text) into clean, Jira-compatible HTML. Jira's HTML editor accepts a limited subset of HTML, so the goal is to produce well-structured markup with inline CSS that renders correctly when pasted into a Jira issue description, comment, or wiki page.

## Why inline CSS matters

Jira's renderer strips external stylesheets and `<style>` blocks but keeps most inline `style=""` attributes. This means every visual style (color, font-weight, padding, etc.) must be embedded directly on each element — not in a class or a `<style>` tag. JavaScript is not allowed.

## Output rules

- Output **only the HTML fragment** — no `<!DOCTYPE html>`, no `<html>`, `<head>`, `<meta>`, or `<body>` tags.
- All CSS must be **inline** on the element (`style="..."`). No `<style>` blocks, no class attributes for styling.
- No JavaScript — not even event handlers like `onclick`.
- The output should be ready to paste directly into Jira's "HTML" source editor.
- Preserve the logical structure of the original content — don't flatten headings to bold text, etc.

## Markdown element mapping

Apply these conversions. Use sensible inline CSS that looks good in Jira's default white background, dark-text theme.

### Headings

```
# H1   → <h1 style="font-size:24px;font-weight:bold;color:#172B4D;margin:16px 0 8px 0;border-bottom:2px solid #DFE1E6;padding-bottom:4px;">...</h1>
## H2  → <h2 style="font-size:20px;font-weight:bold;color:#172B4D;margin:14px 0 6px 0;border-bottom:1px solid #DFE1E6;padding-bottom:3px;">...</h2>
### H3 → <h3 style="font-size:16px;font-weight:bold;color:#172B4D;margin:12px 0 4px 0;">...</h3>
#### H4–H6 → progressively smaller, same color
```

### Inline formatting

- `**bold**` or `__bold__` → `<strong style="font-weight:bold;">...</strong>`
- `*italic*` or `_italic_` → `<em style="font-style:italic;">...</em>`
- `~~strikethrough~~` → `<del style="text-decoration:line-through;">...</del>`
- `` `inline code` `` → `<code style="background:#F4F5F7;border:1px solid #DFE1E6;border-radius:3px;padding:1px 4px;font-family:monospace;font-size:90%;">...</code>`

### Links

`[text](url)` → `<a href="url" style="color:#0052CC;text-decoration:none;">text</a>`

### Images

`![alt](url)` → `<img src="url" alt="alt" style="max-width:100%;height:auto;" />`

### Lists

Unordered (`-`, `*`, `+`):
```html
<ul style="margin:8px 0;padding-left:24px;list-style-type:disc;">
  <li style="margin:4px 0;">item</li>
</ul>
```

Ordered (`1.`, `2.`):
```html
<ol style="margin:8px 0;padding-left:24px;list-style-type:decimal;">
  <li style="margin:4px 0;">item</li>
</ol>
```

Support nested lists by nesting `<ul>`/`<ol>` elements. Each nesting level adds `padding-left:24px`.

### Blockquotes

`> text` → wrap in:
```html
<blockquote style="border-left:4px solid #DFE1E6;margin:8px 0;padding:8px 16px;color:#5E6C84;background:#F4F5F7;">...</blockquote>
```

### Code blocks

Fenced code blocks (` ```lang ... ``` ` or indented 4 spaces):
```html
<pre style="background:#F4F5F7;border:1px solid #DFE1E6;border-radius:3px;padding:12px;overflow-x:auto;font-family:monospace;font-size:13px;line-height:1.5;"><code>...escaped content...</code></pre>
```

Remember to HTML-escape `<`, `>`, `&` inside code blocks.

### Tables

```html
<table style="border-collapse:collapse;width:100%;margin:8px 0;">
  <thead>
    <tr>
      <th style="border:1px solid #DFE1E6;background:#F4F5F7;padding:8px 12px;text-align:left;font-weight:bold;">Header</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border:1px solid #DFE1E6;padding:8px 12px;">Cell</td>
    </tr>
  </tbody>
</table>
```

Alternate row background: every other `<tr>` in tbody gets `background:#FAFBFC`.

### Horizontal rule

`---` or `***` → `<hr style="border:none;border-top:2px solid #DFE1E6;margin:16px 0;" />`

### Paragraphs

Separate paragraphs → `<p style="margin:8px 0;line-height:1.6;">...</p>`

## Conversion process

1. Read the full input carefully.
2. Identify all Markdown structures (headings, lists, code blocks, tables, etc.). Handle them in order of precedence: fenced code blocks first (they protect their contents from further parsing), then block elements, then inline elements.
3. Produce the HTML fragment. If the user did not provide an explicit target language for code blocks, use `<code>` without a language label.
4. Output the raw HTML (not wrapped in a markdown code fence) unless the user specifically asks for it in a code block. If the context makes it clearer to show it in a fence, you may do so — but make it obvious what to copy.
5. If the input has no Markdown formatting at all, still wrap plain paragraphs in `<p>` tags so Jira renders them cleanly.

## Example

**Input (Markdown):**
```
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
