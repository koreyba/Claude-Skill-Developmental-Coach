# Coaching Session Format (Notion)

## Structure

Sessions are stored in the Notion database **"Developmental Coaching Sessions"**.

Each session is a separate **page** in the database.

## Database Properties

- **Topic** (title) — Session topic
- **Created** (created_time) — Creation date and time (auto)
- **Updated** (last_edited_time) — Last update date and time (auto)
- **Tags** (multi_select) — Tags for categorization
  - `Claude-Coach` — always include (identifies AI coaching sessions)
  - Additional tags based on topic type

## Page Content Structure (Notion Markdown)

```markdown
## {icon} {Session Topic}

### Context
{What the user came with}

### Exploration
{What was discussed and explored}

### Key Insights
- {insight 1}
- {insight 2}
- {insight 3}

### Meta-Observations
- {meta-observation 1}
- {meta-observation 2}

### Experiments / Practices
- {experiment 1}
- {experiment 2}

### Open Questions
- {question 1}
- {question 2}
```

## Topic Icons

| Topic Type | Icon |
|------------|------|
| Patterns, habits | 🔄 |
| Insights, realizations | 🔮 |
| Internal conflict | 🌀 |
| Relationships | 💕 |
| Career, work | 💼 |
| Values, meaning | 💎 |
| Fears, anxiety | 🌊 |
| Goals, plans | 🎯 |
| Reflection | 🪞 |
| General | 📝 |

## Good Title Examples

✅ "Exploring the conflict avoidance pattern"
✅ "Working with the inner critic"  
✅ "Reframing relationship with uncertainty"
✅ "Integrating Orange and Green values"

❌ "Session 1" (uninformative)
❌ "Conversation" (too generic)

## Workflow

### 1. Loading Context (at conversation start)
- Use `notion-search` to find recent sessions
- query_type: "internal"
- semantic_query: "developmental coaching session"
- Limit results (e.g., last 2-3 sessions)

### 2. Creating New Session
- Use `notion-create-pages` to create a page in the database
- parent: specify data_source_id of the database
- properties: `{"Topic": "Session Topic", "Tags": ["Claude-Coach", "relevant-tag"]}`
- content: structured content in Notion Markdown

**CRITICAL:** Tags must be an **array of strings**, not a comma-separated string.

### 3. Updating Existing Session
- Use `notion-update-page` 
- command: "replace_content" or "insert_content_after"
- Add new section or replace all content

### 4. Multiple Topics in One Session
- Either create separate pages (recommended)
- Or add new section with `---` divider to existing page
