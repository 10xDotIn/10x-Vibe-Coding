# Week 1 Saturday Checklist

**Session:** The Vibe Coding Revolution (90 min teach)
**Course:** 10x Vibe Coding by 10x.in

---

## Before the Session

- [ ] Claude Code is installed and opens when you type `claude` in terminal
- [ ] You have a code editor installed (VS Code recommended)
- [ ] Your ANTHROPIC_API_KEY is set as an environment variable
- [ ] You have completed Week 1 of 10x Claude Code Mastery
- [ ] Stable internet connection
- [ ] Headphones ready for the live session

## During the Session -- Key Concepts

### Segment 1: The Vibe Coding Mindset

- [ ] Understand the vibe coding loop: **Describe > Review > Refine > Ship**
- [ ] Understand why domain knowledge matters more than syntax knowledge
- [ ] Know the 5-point prompt checklist:
  1. WHAT am I building?
  2. WHAT does the data look like?
  3. HOW should it look?
  4. WHAT tools/tech to use?
  5. WHAT is the user experience?
- [ ] Understand what CLAUDE.md does and why every project needs one

### Segment 2: From CSV to Database

- [ ] Understand why apps need databases instead of spreadsheets
- [ ] Know when to use SQLite (local/prototype) vs Supabase (multi-user/production)
- [ ] Understand the data pipeline: CSV > Parse > Store > Query
- [ ] Saw the demo of Claude Code importing CSV into SQLite

### Segment 3: Full-Stack Apps

- [ ] Know what full-stack means: Frontend + Backend + Database
- [ ] Understand the multi-prompt strategy:
  - Prompt 1: THE CORE (basic working app)
  - Prompt 2: THE FEATURES (search, filters, charts)
  - Prompt 3: THE POLISH (design, animations, responsive)
- [ ] Saw the live demo of building a product catalog in 3 prompts
- [ ] Understand the iteration mindset: first attempt is a draft

### Segment 4: AI-Powered Features

- [ ] Understand the difference between CRUD apps and AI-powered apps
- [ ] Saw how to add a "Ask AI" feature using the Claude API
- [ ] Understand that AI features analyze data and give insights, not just display data

## After the Session -- Prepare for Sunday

### Required

- [ ] Confirm Claude Code works: open terminal, type `claude`, get a response
- [ ] Confirm API key works: in Claude Code, ask "What is 2+2?" -- if it responds, you are good
- [ ] Create your project folder:
  ```bash
  mkdir data-dashboard
  cd data-dashboard
  mkdir data
  ```
- [ ] Download the e-commerce CSV dataset from community.10x.in and save it to `data-dashboard/data/ecommerce_orders.csv`
- [ ] Block 90 minutes of uninterrupted time for Sunday's build session

### Optional Homework

- [ ] Try this prompt in Claude Code to test your setup:
  ```
  Create a simple Flask app that displays "Hello, World!" 
  on a webpage. Use a dark theme. Add a button that shows 
  the current date and time when clicked.
  ```
- [ ] If the Flask app runs successfully at http://localhost:5000, you are 100% ready
- [ ] Review your CLAUDE.md notes from Mastery Week 1

## Key Terms to Remember

| Term | Meaning |
|------|---------|
| Vibe Coding | Describing what you want, AI builds it, you refine and ship |
| CLAUDE.md | Project instruction file that Claude reads automatically |
| Full-Stack | Frontend (what users see) + Backend (logic) + Database (storage) |
| Flask | Python web framework that runs your app |
| SQLite | A database stored as a single file on your computer |
| Chart.js | JavaScript library for creating interactive charts |
| Claude API | The AI service that powers intelligent features in your apps |
| Multi-Prompt | Strategy of building in 3 phases: Core > Features > Polish |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `claude` command not found | Reinstall Claude Code: `npm install -g @anthropic-ai/claude-code` |
| API key not working | Check: `echo $ANTHROPIC_API_KEY` (Mac/Linux) or `echo %ANTHROPIC_API_KEY%` (Windows). If empty, set it again. |
| Flask not installing | Run: `pip install flask` or `pip3 install flask` |
| Port 5000 in use | On Mac: AirPlay uses 5000. Use `python app.py --port 5001` or change port in app.py |
| "Module not found" error | Run: `pip install -r requirements.txt` in your project folder |

## Notes

_Use this space to jot down anything from the session:_

---
---
---
---
---
