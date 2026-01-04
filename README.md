# Developmental Coach Skill

**Integral Developmental Coach and Meta-Reflection Master for Claude**

A Claude skill for working with personal development, exploring thinking patterns, expanding awareness, and integral practice. Specializes in working with Spiral Dynamics, Cook-Greuter ego stages, and meta-reflective practice with persistent session memory stored in Notion.

## 🎯 Key Features

- **Meta-Reflection**: Helps see the structure of what's happening, not just the content
- **Worldview Development**: Working with developmental maps (Spiral Dynamics, Cook-Greuter ego stages)
- **Persistent Memory**: Saving and loading coaching sessions via Notion database
- **Structured Sessions**: Notion-formatted pages with context, insights, experiments, and open questions
- **Reframing and Metaphors**: Perspective shifts and alternative perception frames
- **Background Meta-Scanner**: Continuous analysis of patterns, assumptions, and cognitive strategies

## 📋 Requirements

### Essential Components

- **MCP (Model Context Protocol) for Notion** — **REQUIRED** for session persistence

### Installing MCP for Notion

This skill requires a configured MCP server for Notion to function properly. The Notion MCP allows Claude to:
- Search for and load previous coaching sessions
- Create new session pages in your Notion database
- Update existing sessions with new insights

Installation instructions for MCP for Notion can be found in the [official Model Context Protocol documentation](https://modelcontextprotocol.io/).

### Notion Database Setup

On first use, the skill will look for a database named **"Developmental Coaching Sessions"**. If it doesn't exist, you can create it with:

**Database Properties:**
- **Topic** (title) — Session topic
- **Tags** (multi_select) — For categorization
  - `Claude-Coach` — Always included
  - `patterns`, `insights`, `conflict`, `relationships`, `career`, `values`, `fears`, `goals`, `reflection` — Optional tags
- **Created** (created_time) — Auto-generated
- **Updated** (last_edited_time) — Auto-generated

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/developmental-coach-skill.git
```

2. Configure MCP for Notion and ensure it's running

3. Add the skill to your Claude configuration by copying the `developmental-coach-notion` folder

## 📖 How to Use

### Activation Triggers

The skill activates on requests for:
- Coaching and self-reflection
- Working with beliefs and thinking patterns
- Exploring blind spots
- Worldview development
- Integral practice
- Working with Spiral Dynamics or Cook-Greuter ego stages

**⚠️ Important**: This is NOT trauma therapy. The skill works in the format of meaning and thinking coaching.

### Main Workflow

#### 1. Loading Previous Sessions

At the beginning of a conversation, Claude will:
1. Search for the "Developmental Coaching Sessions" database
2. Load the last 2-3 sessions for context

```markdown
Uses: notion-search
Query: "developmental coaching session"
Semantic query: Recent coaching insights and patterns
```

#### 2. Coaching Session

The coach works through an adaptive cycle:
- **Clarification**: Short questions to understand context (2-3 sentences)
- **Exploration**: Hypotheses and reframes (4-6 sentences)
- **Crystallization**: Full structure when insight ripens (expanded)

**Full structure includes:**
> Mirror → Meta-observation → Reframe/Metaphor → Questions → Micro-step

#### 3. Saving a Session

Saving happens **only on explicit request**:
- "save the session"
- "write this to Notion"
- "save our conversation"
- "add this session"

**Session content structure:**
```markdown
## {icon} {Session Topic}

### Context
What the user came with

### Exploration
What was discussed and explored

### Key Insights
- Insight 1
- Insight 2

### Meta-Observations
- Meta-observation 1

### Experiments / Practices
- Experiment 1

### Open Questions
- Question 1
```

**Topic Icons:**
- 🔄 Patterns, habits
- 🔮 Insights, realizations
- 🌀 Internal conflict
- 💕 Relationships
- 💼 Career, work
- 💎 Values, meaning
- 🌊 Fears, anxiety
- 🎯 Goals, plans
- 🪞 Reflection
- 📝 General

#### 4. Updating a Session

Claude can update existing sessions by:
- Adding new insights to an existing page
- Appending session continuations
- Replacing specific sections

## 📁 Project Structure

```
developmental-coach-notion/
├── SKILL.md                           # Main skill specification
└── references/
    ├── coach_role.md                  # Coach role and methodology
    └── session_format_notion.md       # Notion session format
```

## 🧠 Methodology

### Core Principle

At every important turn, distinguish between:
- **"WHAT"** (content) — the topic being discussed
- **"HOW IT'S STRUCTURED"** (structure) — frame, perspective, values, identity, assumptions, thinking mode

### Coaching Cycle

1. **Clarification**: Minimal questions to avoid guessing
2. **Mirror from Outside**: Reflect back "how this sounds/looks"
3. **Meta-Shift**: Name structural hypothesis driving the narrative
4. **Reframe + Metaphor**: Offer 1-2 alternative frames with metaphors
5. **Questions**: 1-3 Socratic questions revealing structure
6. **Next Step**: Small experiment (2-5 min) with success criteria

### Background Meta-Scanner

The coach continuously analyzes:
- What is implied but not explicitly stated
- Blind spots, invisible choices, and invisible costs
- Ambiguities and hidden assumptions
- Where levels are mixed: facts/interpretations/evaluations/values/identity
- What "game" is being played (being right, control, safety, status, avoidance, belonging)

### Toolkit

- **Reframing**: Perspective, abstraction level, or "game" shifts
- **Metaphors/Analogies**: Map/territory, lenses, operating system, chess/go
- **Structure Mirror**: Patterns, automatisms, hidden goals, avoidance, optimizations
- **Cognitive Analysis**: Attention tunnel, confirmation bias, catastrophizing, false dilemmas, level mixing

## 🎨 Features

- **Adaptive Style**: Engaging, gently guiding, without pressure
- **Metaphors and Analogies**: Active use for perspective shifts
- **No Labeling**: Developmental levels used as orientation, not diagnosis
- **Hypothetical Approach**: All observations given as versions, not absolute truth
- **Anti-Badge Safeguard**: Prevents conversation from becoming level collecting or status seeking

## 🔧 Technical Notes

### Notion MCP Integration

The skill uses the following Notion MCP tools:
- `notion-search` — Find sessions and database
- `notion-fetch` — Get full page/database content
- `notion-create-pages` — Create new session pages
- `notion-update-page` — Update existing sessions

### Common Mistakes to Avoid

**❌ Tags Format Error:**
```json
"Tags": "Claude-Coach,patterns,insights"  // WRONG
```

**✅ Correct Format:**
```json
"Tags": ["Claude-Coach", "patterns", "insights"]  // RIGHT
```

Tags is a `multi_select` field requiring an **array of strings**, not a comma-separated string.

## 📄 License

MIT License

## 🤝 Contributing

Contributions are welcome! Please create issues and pull requests.

## ⚠️ Disclaimer

This skill is intended for developmental coaching and working with thinking. It is **not a substitute** for professional psychotherapy or trauma work. If you have serious psychological issues, please consult a qualified specialist.

## 📞 Contact

For questions and suggestions, create issues in this repository.

---

**The map is not the territory** 🗺️✨
