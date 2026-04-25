# Week 3 Saturday Checklist
## 10x Vibe Coding by 10x.in | Skills, MCP & Superpowers

### Learning Objectives Verification

---

### 1. Skills -- Teaching Claude Recipes
- [ ] **Can explain what a skill is** in one sentence (a markdown file in `.claude/commands/` that becomes a reusable slash command)
- [ ] **Can create a skill file** by placing a `.md` file in the correct folder and invoking it with `/command-name`
- [ ] **Can articulate the difference** between giving Claude a one-off prompt vs using a skill (consistency, reusability, shareability)
- [ ] **Can list the 4 best practices** for writing great skills: specific output format, edge case handling, test and iterate, version your skills

**Verification:** Ask the student: "You want a slash command that takes a business idea and generates a one-page analysis with market size, competition, and a viability score. Where do you put the file, what do you name it, and what goes inside?"

Expected answer: Create a file at `.claude/commands/analyze-idea.md` (or similar name) containing instructions that specify the output format (market size section, competition section, viability score 1-10), how to handle vague ideas (ask for clarification), and how to structure the final output. Invoke with `/analyze-idea [business idea]`.

---

### 2. MCP -- USB for AI
- [ ] **Can explain MCP in plain language** using the USB analogy (one standard protocol connecting AI to any external service)
- [ ] **Can name the three things MCP provides:** Tools (actions/hands), Resources (data/eyes), Prompts (templates)
- [ ] **Can install an MCP server** using the `claude mcp add` command
- [ ] **Has both Brave Search and Playwright MCP servers working** on their machine
- [ ] **Can articulate how Skills + MCP work together** (Skills say WHAT to do, MCP gives the TOOLS to do it)

**Verification:** Ask the student to run these two tests live:

Test 1 -- Brave Search:
```bash
claude "Search the web for 'best wireless earbuds 2026' and give me the top 3 results"
```
Expected: Real, current web search results appear (not made-up data).

Test 2 -- Playwright:
```bash
claude "Visit google.com and tell me what you see on the page"
```
Expected: Claude describes the Google homepage content (search bar, buttons, etc.), confirming Playwright is working.

---

### 3. APIs & Web Scraping
- [ ] **Can explain the difference** between APIs (official door -- structured data, API key required) and web scraping (side door -- reading public pages directly)
- [ ] **Can name when to use each:** APIs when available (faster, cleaner), scraping when no API exists
- [ ] **Can list the 4 rules of ethical scraping:** check robots.txt, rate limiting, public data only, check terms of service
- [ ] **Has a working SerpAPI key** and understands the free tier limit (100 searches/month)
- [ ] **Can explain API quota management strategies:** caching results, using mock data for testing, batching requests

**Verification:** Ask the student: "You want to build a tool that compares gym membership prices across 5 local gyms. None of them have APIs. How do you get the data, and what rules do you follow?"

Expected answer: Use web scraping with Playwright MCP to visit each gym's pricing page. Before scraping, check each site's robots.txt. Make one request at a time with pauses between them. Only scrape publicly visible pricing data. Check each site's terms of service. Cache the results so you do not re-scrape unnecessarily.

---

### 4. Comparison Tool Architecture
- [ ] **Can describe the 5-stage pipeline** of the comparison tool: Input Query, Search Phase, Data Collection, Analysis Phase, Output Phase
- [ ] **Can explain which tool handles each stage:** Skills (orchestration), Brave Search MCP (search), SerpAPI + Playwright MCP (data collection), Claude API (analysis), Flask + HTML/JS (output)
- [ ] **Has chosen a niche** for their comparison tool and can explain why

**Verification:** Ask the student to draw or describe the flow when a user types "Product A vs Product B" into the comparison tool. They should mention: the skill reads the query, Brave Search finds relevant pages, SerpAPI and/or Playwright collect structured data, the data is normalized, Claude API analyzes and scores, and the results are displayed in the UI.

---

### 5. Pre-Build Readiness
- [ ] **Brave Search MCP installed and tested**
- [ ] **Playwright MCP installed and tested**
- [ ] **SerpAPI key obtained** (free tier at serpapi.com)
- [ ] **Claude API key set up** (from Mastery Week 2)
- [ ] **Niche chosen** for their comparison tool

---

### Completion Status

| Item | Status |
|------|--------|
| Skills (concept + creation) | [ ] Passed |
| MCP (concept + both servers working) | [ ] Passed |
| APIs & Web Scraping (concept + ethics) | [ ] Passed |
| Comparison Architecture (pipeline understanding) | [ ] Passed |
| Pre-Build Readiness (keys + MCP + niche) | [ ] Passed |

**Session Result:** [ ] All 5 passed -- Ready for Sunday Build Session
