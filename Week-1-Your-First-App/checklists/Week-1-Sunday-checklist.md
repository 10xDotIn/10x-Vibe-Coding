# Week 1 Sunday Checklist

**Session:** Build: Your Data Dashboard (90 min build)
**Course:** 10x Vibe Coding by 10x.in

---

## Pre-Build Setup

- [ ] Project folder exists: `data-dashboard/`
- [ ] `data-dashboard/data/` folder contains `ecommerce_orders.csv`
- [ ] Claude Code opens in terminal
- [ ] ANTHROPIC_API_KEY is set and working
- [ ] Browser ready (Chrome or Firefox recommended)
- [ ] 90 minutes of uninterrupted focus

---

## Build Phase 1: Data Pipeline (25 min)

### Step 1: Create CLAUDE.md

- [ ] Open Claude Code inside `data-dashboard/` folder
- [ ] Paste Prompt 1 to create CLAUDE.md
- [ ] Verify CLAUDE.md file exists in project root

### Step 2: Build Core Flask App

- [ ] Paste Prompt 2 (core application)
- [ ] Wait for Claude to create all files:
  - [ ] `app.py`
  - [ ] `templates/index.html`
  - [ ] `static/css/style.css`
  - [ ] `static/js/app.js`
  - [ ] `requirements.txt`
  - [ ] `data/` folder
- [ ] Install dependencies and run the app
- [ ] Confirm app loads at http://localhost:5000

### Step 3: Upload CSV Data

- [ ] Use the upload form to upload `ecommerce_orders.csv`
- [ ] Confirm data appears in the table
- [ ] Summary cards show totals (rows, revenue, etc.)

### Step 4: Verify Data

- [ ] Paste Prompt 3 to check database integrity
- [ ] Confirm correct row count (should be ~500)
- [ ] Confirm all columns imported correctly

**CHECKPOINT: App running + Data showing in table = Phase 1 complete**

---

## Build Phase 2: Visualizations and UI (30 min)

### Step 5: Add Charts

- [ ] Paste Prompt 4 (Chart.js visualizations)
- [ ] Refresh browser
- [ ] Verify 3 charts appear:
  - [ ] Revenue Trend (line chart)
  - [ ] Category Breakdown (doughnut chart)
  - [ ] Regional Comparison (bar chart)
- [ ] Hover over charts to see tooltips working

### Step 6: Add Filters

- [ ] Paste Prompt 5 (interactive filters)
- [ ] Refresh browser
- [ ] Verify filter bar appears with:
  - [ ] Date range picker
  - [ ] Category dropdown
  - [ ] Region dropdown
  - [ ] Apply button
  - [ ] Reset button
- [ ] Test: Select a category > Apply > Charts and table update
- [ ] Test: Reset > Everything returns to full data

### Step 7: Polish Design

- [ ] Paste Prompt 6 (polish)
- [ ] Refresh browser
- [ ] Verify:
  - [ ] Dark theme applied consistently
  - [ ] Summary cards have hover effects
  - [ ] Table is sortable (click column headers)
  - [ ] Table search works
  - [ ] Pagination on table
  - [ ] Smooth animations present
  - [ ] Resize browser -- layout adapts for mobile

**CHECKPOINT: Charts + Filters + Clean UI = Phase 2 complete**

---

## Build Phase 3: AI Query + Deploy (20 min)

### Step 8: AI Natural Language Queries

- [ ] Paste Prompt 7 (AI query interface)
- [ ] Refresh browser
- [ ] Verify "Ask AI About Your Data" section appears
- [ ] Test these 5 questions (type each one and hit Enter or click Ask):

| Question | Expected Result |
|----------|----------------|
| "What is the total revenue?" | Should return a specific dollar amount |
| "Which category is most profitable?" | Should name a category with numbers |
| "Show me monthly revenue trends" | Should describe trends with data points |
| "Are there any concerning patterns?" | Should analyze and flag issues |
| "What should I focus on to grow revenue?" | Should give actionable recommendations |

- [ ] Verify question history shows on page

### Step 9: Generate Report Button

- [ ] Paste Prompt 8 (Generate Report)
- [ ] Refresh browser
- [ ] Click "Generate Full Report"
- [ ] Verify report appears with:
  - [ ] Overall performance metrics
  - [ ] Top and bottom performers
  - [ ] Trends and patterns
  - [ ] Actionable recommendations
- [ ] Test "Copy Report" button

### Step 10: Prepare for Deployment

- [ ] Paste Prompt 9 (deployment prep)
- [ ] Verify these files were created:
  - [ ] `Procfile`
  - [ ] `.gitignore`
  - [ ] `README.md`
  - [ ] Updated `requirements.txt` (includes gunicorn)

**CHECKPOINT: AI queries working + Report generating = Phase 3 complete**

---

## Deployment (Optional -- Do After Session)

### Option A: Render.com (Free, Recommended)

- [ ] Go to render.com and create free account
- [ ] Push your code to a GitHub repository
- [ ] In Render: New > Web Service > Connect GitHub repo
- [ ] Set build command: `pip install -r requirements.txt`
- [ ] Set start command: `gunicorn app:app`
- [ ] Add environment variable: `ANTHROPIC_API_KEY` = your key
- [ ] Click Deploy
- [ ] Wait 2-3 minutes for build
- [ ] Access your live dashboard at the provided URL

### Option B: Railway.app (Free Tier)

- [ ] Go to railway.app and sign up
- [ ] New Project > Deploy from GitHub
- [ ] Select your repo
- [ ] Add ANTHROPIC_API_KEY as environment variable
- [ ] Railway auto-detects Flask and deploys

### Option C: Quick Share with ngrok (Temporary)

- [ ] Install: `npm install -g ngrok`
- [ ] With your app running locally, open new terminal
- [ ] Run: `ngrok http 5000`
- [ ] Share the provided URL (works for a few hours)

---

## Ship and Share

- [ ] Take a screenshot of your finished dashboard
- [ ] Post to community.10x.in with #Week1Ship
- [ ] If deployed, share your live URL
- [ ] Celebrate -- you built a full-stack AI-powered app!

---

## Final Checklist: What You Built

By the end of this session, you should have:

- [ ] A Flask web application
- [ ] SQLite database with automated CSV import
- [ ] 3 interactive Chart.js visualizations
- [ ] Real-time filtering (date, category, region)
- [ ] Sortable, searchable, paginated data table
- [ ] AI-powered natural language query interface
- [ ] One-click executive report generation
- [ ] Professional dark theme with animations
- [ ] Mobile responsive design
- [ ] Deployment-ready configuration

---

## Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix Prompt |
|---------|-------------|------------|
| App will not start | Missing module | "Install all required packages from requirements.txt and start the app" |
| Upload fails | File path or permission issue | "CSV upload is failing with this error: [paste error]. Fix it." |
| Charts empty | API endpoint not returning data | "Charts are empty. Debug the /api/charts endpoint and make sure it returns JSON data" |
| Filters do not work | JavaScript not sending params | "Filters are not updating data. Check that the Apply button sends filter parameters to the API" |
| AI query fails | API key issue | "AI query returns an error. Check that ANTHROPIC_API_KEY is loaded and the /api/ask endpoint handles errors gracefully" |
| Page looks broken | CSS not loading | "Styles are not loading. Check that static files are served correctly from the /static/ folder" |
| Database error after filter | SQL query issue | "Getting a database error when applying filters. Check the SQL query in the /api/data endpoint" |

**Universal fix:** Copy the EXACT error message and paste it to Claude Code with: "I got this error: [error]. Fix it."

---

## Prepare for Week 2

- [ ] Keep your data-dashboard project -- we will reference it
- [ ] Create a Supabase account at supabase.com (free tier)
- [ ] Think about what kind of SaaS app you might want to build
- [ ] Review: What is user authentication? (login/signup)

**Next Saturday:** The SaaS Foundation -- user accounts, real-time data, multi-user access
**Next Sunday:** Build a SaaS application from scratch
