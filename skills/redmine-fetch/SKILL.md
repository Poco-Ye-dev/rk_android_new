---
name: redmine-fetch
description: >
  Fetch a Redmine issue from https://redmine.rock-chips.com/, download all attachments
  and journals, then provide a comprehensive problem analysis displayed on screen.
  Use this skill whenever the user mentions "分析 redmine" followed by an issue number,
  or asks to download/fetch/get attachments from a Redmine issue by number.
  Also use when the user says things like "redmine 639463", "下载 redmine issue 的附件",
  "查看 redmine bug", or any similar phrase involving a Redmine issue number.
  This skill should ALWAYS be triggered when a Redmine issue number appears
  alongside the word "redmine" in a Chinese or English context.
---

# Redmine Issue Fetcher & Analyzer

## Configuration

```
REDMINE_URL="https://redmine.rock-chips.com"
API_KEY="0db32d7e587b3778f39cec5f9fda71f8f6f7a961"
ISSUE_NUMBER=<extract from user message>
```

## Step 1: Check for existing data

Before fetching, check if this issue was already downloaded:

```bash
if [ -f "./tmp/redmine/$ISSUE_NUMBER/issue.md" ]; then
  echo "EXISTS"
else
  echo "NEW"
fi
```

If `EXISTS`, note that this is an **incremental update** — we only need new attachments and new journals.

## Step 2: Create output directory and fetch issue JSON

```bash
mkdir -p ./tmp/redmine/$ISSUE_NUMBER/ && \
curl -s -H "X-Redmine-API-Key: 0db32d7e587b3778f39cec5f9fda71f8f6f7a961" \
  "https://redmine.rock-chips.com/issues/$ISSUE_NUMBER.json?include=attachments,journals" \
  -o ./tmp/redmine/$ISSUE_NUMBER/issue.json
```

If HTTP 404: tell user "Issue $ISSUE_NUMBER 不存在" and stop.

## Step 3: Save issue.md + download attachments (incremental)

Run this Python script. It handles both first-time and incremental updates:

```python
import json, os, subprocess

ISSUE_NUMBER = "$ISSUE_NUMBER"

with open(f'./tmp/redmine/{ISSUE_NUMBER}/issue.json') as f:
    data = json.load(f)

issue = data['issue']
journals = issue.get('journals', [])
attachments = issue.get('attachments', [])
att_map = {str(a['id']): a['filename'] for a in attachments}
outdir = f'./tmp/redmine/{ISSUE_NUMBER}'
os.makedirs(outdir, exist_ok=True)

# --- Detect incremental vs fresh ---
existing_files = set(os.listdir(outdir))
old_journal_count = 0
if 'issue.md' in existing_files:
    # Read old issue.md to get previous journal count
    with open(os.path.join(outdir, 'issue.md')) as f:
        for line in f:
            if line.startswith('### #'):
                old_journal_count = max(old_journal_count, int(line.split('#')[1].split(' ')[0]))

new_journal_count = len(journals) - old_journal_count
is_incremental = old_journal_count > 0

# --- issue.md (always overwrite with latest) ---
lines = []
lines.append(f"# [{issue['tracker']['name']} #{issue['id']}] {issue['subject']}")
lines.append("")
lines.append("| 字段 | 值 |")
lines.append("|------|----|")
lines.append(f"| 状态 | {issue['status']['name']} |")
lines.append(f"| 优先级 | {issue['priority']['name']} |")
lines.append(f"| 项目 | {issue['project']['name']} |")
lines.append(f"| 作者 | {issue['author']['name']} |")
if issue.get('assigned_to'):
    lines.append(f"| 指派给 | {issue['assigned_to']['name']} |")
if issue.get('fixed_version'):
    lines.append(f"| 版本 | {issue['fixed_version']['name']} |")
lines.append(f"| 创建时间 | {issue['created_on']} |")
lines.append(f"| 更新时间 | {issue['updated_on']} |")
for f in issue.get('custom_fields', []):
    if f.get('value'):
        lines.append(f"| {f['name']} | {f['value']} |")
lines.append("")
lines.append("## 描述")
lines.append("")
lines.append(issue.get('description', '') or '(无描述)')
lines.append("")
lines.append("---")
lines.append("## 评论")
lines.append("")

for idx, j in enumerate(journals, 1):
    is_new = idx > old_journal_count
    marker = " 🆕" if is_new else ""
    user = j.get('user', {}).get('name', '?')
    notes = j.get('notes', '').strip()
    details = j.get('details', [])
    created = j['created_on']
    lines.append(f"### #{idx}{marker} — {user} ({created})")
    for d in details:
        prop = d.get('property', '')
        name = d.get('name', '')
        if prop == 'attachment':
            fname = att_map.get(name, name)
            lines.append(f"- 添加附件: `{fname}`")
        elif prop == 'attr':
            lines.append(f"- {d.get('name')}: `{d.get('old_value','')}` → `{d.get('new_value','')}`")
    lines.append("")
    lines.append(notes if notes else "*(无文字)*")
    lines.append("")

lines.append("## 附件列表")
lines.append("")
for att in attachments:
    author = att.get('author', {}).get('name', '?')
    lines.append(f"- `{att['id']}_{att['filename']}` ({att['filesize']} bytes, by {author})")

with open(os.path.join(outdir, 'issue.md'), 'w') as f:
    f.write('\n'.join(lines))

# --- Download attachments (skip existing) ---
downloaded = 0
skipped = 0
for att in attachments:
    fname = f"{att['id']}_{att['filename']}"
    path = os.path.join(outdir, fname)
    if os.path.exists(path):
        skipped += 1
    else:
        url = att['content_url']
        subprocess.run(['curl', '-s', '-o', path, url, '-H', 'X-Redmine-API-Key: 0db32d7e587b3778f39cec5f9fda71f8f6f7a961'])
        downloaded += 1

total_size = sum(os.path.getsize(os.path.join(outdir, f)) for f in os.listdir(outdir) if os.path.isfile(os.path.join(outdir, f)))

print(f"issue.md saved ({len(journals)} journals)")
if is_incremental:
    print(f"INCREMENTAL: {new_journal_count} new journals, {downloaded} new attachments, {skipped} skipped, total size: {total_size/1024/1024:.1f}M")
else:
    print(f"FRESH: {downloaded} attachments downloaded, total size: {total_size/1024/1024:.1f}M")
```

## Step 4: Display analysis on screen

ONLY after all files are saved. Include incremental info if applicable.

```
# Issue #xxx 问题分析报告

[If incremental: ⚡ 增量更新 — N 条新评论 · N 个新附件]

## 基本信息
(table with all fields, highlight any changed fields)

## 问题描述
(original description)

## 完整处理时间线
Print EVERY journal in full. Mark new ones with 🆕.
If incremental: show only new journals since last fetch, then note "## 历史评论 (N 条已省略，详见 issue.md)"

### #1 — 作者 (时间)
- 变更: ...
> 评论内容

### #22 🆕 — 作者 (时间)
...

## 下载详情
- 保存位置: ./tmp/redmine/$ISSUE_NUMBER/
- 本次: N 条新评论 | N 个新附件已下载 | N 个附件跳过(已存在)
- 总计: N 文件 · XM

## 问题分析
### 1. 现象描述
### 2. 根因分析
### 3. 模组/平台差异

## 处理方案详解
(each patch: files changed, what was modified, effect)

## 剩余问题及分析

## 当前状态与建议
### 已有进展
### 进一步优化建议
```

**Important**: Do NOT save analysis to file. Display on screen only.

## Error handling

- **404**: "Issue $ISSUE_NUMBER 不存在，请检查号码是否正确。"
- **No attachments**: Still save issue.md, note "无附件"
- **No journals**: Generate analysis from description only
- **Network error**: Check network/API key
- **Permission denied (403)**: API key may have expired
