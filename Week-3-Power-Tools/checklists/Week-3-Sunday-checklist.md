# Week 3 Sunday Checklist
## 10x Vibe Coding by 10x.in | Build: Smart Comparison Tool

### Build Objectives Verification

---

### 1. Comparison Engine (Backend)
- [ ] **Project has a proper CLAUDE.md** that defines the tech stack (Flask, SerpAPI, Claude API, Chart.js), project structure, and key rules (env vars for keys, caching, error handling)
- [ ] **Search module works:** `ComparisonEngine.search_product()` calls SerpAPI and returns structured data (title, price, rating, features)
- [ ] **Caching works:** Repeated searches for the same product load from cache instead of making a new API call
- [ ] **Analysis module works:** `ComparisonEngine.analyze_comparison()` sends product data to Claude API and returns scored comparison with pros/cons and recommendation
- [ ] **Full pipeline runs:** Search for 2+ products, analyze, and get complete comparison output

**Verification:** Run this in the student's project:
```bash
claude "Using the ComparisonEngine class, search for two products in your chosen niche and run analyze_comparison. Show me the full output including scores, pros/cons, and recommendation."
```
Expected: Structured comparison output with scores (1-10) for each category, at least 3 pros and 3 cons per product, a final recommendation, and a confidence percentage.

---

### 2. Web UI (Frontend)
- [ ] **Flask app runs** on localhost without errors
- [ ] **Search bar works:** User can type a comparison query and submit it
- [ ] **Loading state shows:** Skeleton cards or loading animation appears while results are being fetched
- [ ] **Comparison table renders:** Side-by-side product cards with names, prices, and ratings
- [ ] **Color-coded scores display:** Green (8-10), yellow (5-7), red (1-4) in the comparison table
- [ ] **AI recommendation card shows:** Best Overall badge, reasoning text, and confidence percentage
- [ ] **Pros/cons are expandable:** Collapsed by default, click to reveal
- [ ] **Responsive design:** Works on both desktop and mobile (test by resizing browser)

**Verification:** Have the student:
1. Open the comparison tool in a browser at `localhost:5000`
2. Type a comparison query (e.g., "iPhone 16 vs Samsung S25") and submit
3. Confirm loading animation appears
4. Confirm results display with: product cards, scored table with colors, radar chart, recommendation card
5. Click on a pros/cons section to expand it
6. Resize the browser to mobile width -- layout should stack vertically

---

### 3. Custom Skills
- [ ] **`.claude/commands/` folder exists** with at least 2 skill files
- [ ] **`/compare` skill works:** Quick comparison that outputs a concise terminal-friendly result
- [ ] **`/deep-compare` skill works:** Comprehensive comparison using search + scraping + analysis chain

**Verification:** Run this in the student's terminal:
```
/compare [Product A] vs [Product B]
```
Expected: Concise comparison output in the terminal with a specs table, scores, brief pros/cons, and a one-line recommendation. Should complete within 30 seconds.

---

### 4. Export and Share Features
- [ ] **PDF export works:** Clicking "Download PDF" generates a downloadable comparison report
- [ ] **Share link works:** Clicking "Share" generates a unique URL. Opening that URL shows the pre-loaded comparison results.

**Verification:** Have the student:
1. Complete a comparison
2. Click "Download PDF" -- a PDF file should download
3. Click "Share" -- a URL should be generated. Open it in a new incognito/private window. The comparison results should load without requiring a new search.

---

### 5. Deployment
- [ ] **Deployment files created:** requirements.txt, Procfile (or equivalent), .env.example
- [ ] **Application deployed** to a live URL (Railway, Render, or Vercel)
- [ ] **Live URL works:** Visiting the URL shows the comparison tool and a search returns results
- [ ] **Environment variables set** on the hosting platform (SERPAPI_KEY, ANTHROPIC_API_KEY, BRAVE_API_KEY)

**Verification:** Open the student's deployed URL in your browser. Type a comparison query and run it. Results should appear with scores, pros/cons, and recommendation -- same as localhost.

> **Note:** If deployment is incomplete due to time, the student should have at minimum: deployment files created, and the app working on localhost. They can complete deployment after the session.

---

### Completion Status

| Item | Status |
|------|--------|
| Comparison Engine (search + analysis pipeline) | [ ] Passed |
| Web UI (search, table, scores, recommendation) | [ ] Passed |
| Custom Skills (/compare + /deep-compare) | [ ] Passed |
| Export and Share (PDF + share link) | [ ] Passed |
| Deployment (live URL) | [ ] Passed |

**Session Result:** [ ] All 5 passed -- Smart Comparison Tool shipped and shared to community.10x.in

### Post-Session
- [ ] Screenshot posted to community.10x.in with `#Week3Compare`
- [ ] Deployed URL shared with the community
- [ ] At least one comparison in their chosen niche completed and shared
