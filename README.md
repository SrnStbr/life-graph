# 🧠 Life Graph

Transform your spoken descriptions into interactive diagrams using **Gemma 4** on-device AI. Life Graph is an AI Edge Gallery Skill that brings visualization superpowers to large language models — completely offline.

## ✨ What it does

Life Graph takes natural language descriptions like:
- *"Draw my decision tree for the job change"*
- *"Schedule my weekly tasks in a Gantt chart"*
- *"Show me where my ideas sit on a prioritization matrix"*

and turns them into **interactive, editable, savable diagrams** using Mermaid.js and Chart.js — all within a sandboxed webview.

## 🎯 Diagram Types

| Type | Engine | Best For |
|------|--------|----------|
| Flowchart | Mermaid | Decisions, processes, workflows |
| Gantt | Mermaid | Schedules, timelines, projects |
| Sequence | Mermaid | Interactions, conversations |
| Mind Map | Mermaid | Ideas, brainstorming, concepts |
| Timeline | Mermaid | Life events, history |
| Journey | Mermaid | User experiences |
| Pie/Doughnut | Chart.js | Proportions, budgets, breakdowns |
| Bar/Line | Chart.js | Data comparisons, trends |
| Quadrant | Custom SVG | Priority matrices, positioning |

## 🏗️ Architecture

```
User speaks → Gemma 4 understands → calls run_js → 
scripts/index.html generates data → assets/webview.html renders → 
Mermaid.js / Chart.js → interactive diagram
```

**Key Features:**
- ✏️ **Editable**: Modify Mermaid code directly in the webview
- 💾 **Persistent**: Save diagrams to localStorage (up to 100)
- 🖼️ **Exportable**: Download as PNG images
- 📋 **Shareable**: Copy raw Mermaid code
- 📊 **Dashboard**: Overview of all saved diagrams

## 📱 How to Install

1. Open **AI Edge Gallery** on Android
2. Load a **Gemma 4** model
3. Go to **Agent Skills** → **Skills** → **(+)**
4. Select **"Load skill from URL"**
5. Enter: `https://srnstbr.github.io/life-graph`

## 🗣️ Usage Examples

- `"Draw a flowchart for my career decision"`
- `"Create a Gantt chart for my project next month"`
- `"Show my budget breakdown as a pie chart"`
- `"Map out my user journey for the app idea"`
- `"Prioritize my tasks in a matrix"`
- `"Show me where I saved my diagrams"` → dashboard
- `"List my diagrams"` → saved collection

## 🔒 Privacy

All diagrams are processed and stored **on-device**. No data ever leaves your phone. localStorage persists across sessions without any cloud dependency.

## 📄 License

Apache 2.0 — See LICENSE file.
