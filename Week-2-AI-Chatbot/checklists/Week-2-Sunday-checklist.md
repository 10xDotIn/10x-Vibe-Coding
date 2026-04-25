# Week 2 Sunday Checklist: "Build: Your AI Chatbot"
## 10x Vibe Coding by 10x.in | Week 2: AI Chatbot

### Phase 1: n8n Backend

- [ ] **n8n workflow created and named**
  - New workflow created: "My Chatbot - [Your Bot's Name]"
  - Three nodes on canvas: Webhook, HTTP Request, Respond to Webhook
  - All three nodes connected in sequence

- [ ] **Webhook node configured**
  - HTTP Method: POST
  - Path: `chat`
  - Test URL and Production URL both visible

- [ ] **HTTP Request node configured (Claude API)**
  - Method: POST
  - URL: `https://api.anthropic.com/v1/messages`
  - Authentication: Header Auth with `x-api-key` and your Anthropic API key
  - Headers: `anthropic-version: 2023-06-01` and `content-type: application/json`
  - JSON body includes `system` prompt, `model`, `max_tokens`, and `messages` with history handling

- [ ] **Respond to Webhook node configured**
  - Responds with JSON
  - Body extracts Claude's response: `{{ $json.content[0].text }}`

- [ ] **Custom system prompt written and pasted in**
  - Generated using Claude Code
  - Includes: role, personality traits, communication style, rules, knowledge scope
  - Matches your chatbot's chosen purpose and personality

- [ ] **Backend tested with curl (at least 3 messages)**
  - Test 1: Basic greeting -- chatbot responds in character
  - Test 2: Memory test -- sent history, chatbot recalls information
  - Test 3: Personality test -- response matches your chatbot's personality
  - All three returned valid JSON responses

- [ ] **Workflow set to Active with Production URL copied**
  - Toggle switch set to Active in n8n header
  - Production URL saved (starts with `https://`)

### Phase 2: Chat UI

- [ ] **Chat UI built with Claude Code**
  - Single `index.html` file created
  - Dark theme with WhatsApp-style message bubbles
  - User messages on right (blue), AI messages on left (gray)
  - Header with chatbot name and online indicator
  - Input area fixed at bottom with send button
  - Typing indicator (bouncing dots) during AI processing

- [ ] **UI renders correctly in browser**
  - Opened `index.html` in Chrome/Edge
  - Dark theme displays properly
  - Welcome message appears
  - Input field and send button are functional
  - Mobile responsive (test with browser dev tools Ctrl+Shift+M)

- [ ] **Connected to n8n backend**
  - `WEBHOOK_URL` variable updated with Production URL
  - Messages successfully send from UI to n8n and back
  - Full loop working: type message -> typing indicator -> AI response appears
  - Tested with at least 3 messages through the UI

- [ ] **CORS handled (if needed)**
  - If CORS error appeared: added OPTIONS webhook in n8n with CORS headers
  - Or: modified fetch request in JS to handle CORS
  - Messages flow without browser console errors

### Phase 3: Polish & Deploy

- [ ] **At least 2 extra features added** (pick from below)
  - [ ] localStorage persistence -- chat survives page refresh
  - [ ] Better error handling -- error bubbles, retry button, timeout handling
  - [ ] Markdown rendering -- bold, italic, code blocks display properly
  - [ ] Clear Chat button -- clears messages and localStorage
  - [ ] Date separators between messages from different days
  - [ ] Other custom feature: _______________

- [ ] **Deployed to a live URL**
  - Deployment method used: GitHub Pages / Netlify / Vercel (circle one)
  - Live URL: _______________
  - Chatbot works at the live URL (not just locally)
  - Tested on mobile device or mobile browser view

- [ ] **Tested the live deployment**
  - Opened live URL in browser
  - Sent a message and received a response
  - Memory works (told chatbot your name, asked it to recall)
  - Shared URL with at least 1 other person

### Verification

To confirm your chatbot is fully working, complete this test sequence at your live URL:

1. Open your chatbot URL in a browser
2. Send: "Hello! My name is [your name]. What can you help me with?"
3. Verify: Response matches your chatbot's personality and purpose
4. Send: "What is my name?"
5. Verify: Chatbot remembers your name from the previous message
6. Refresh the page
7. Verify: Chat history is still visible (if you added localStorage)
8. Open the URL on your phone
9. Verify: Layout looks good on mobile, messages send and receive

### Week 2 Ship Checklist

- [ ] Live chatbot URL works and is shareable
- [ ] Chatbot has a custom personality (not default Claude)
- [ ] Memory works across messages in a conversation
- [ ] UI is polished (dark theme, typing indicator, timestamps)
- [ ] Shared URL with at least 1 person and got feedback
- [ ] Screenshot of a conversation saved or shared in community

### Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Webhook not found | Workflow not in test/active mode | Click "Test Workflow" or toggle Active |
| 401 from Claude API | Bad API key | Check x-api-key in Header Auth credential |
| Empty response | Expression mismatch | Verify `{{ $json.body.message }}` matches your data |
| CORS error in browser | Browser blocking cross-origin request | Add OPTIONS webhook + CORS headers in n8n |
| "Failed to fetch" | Wrong URL or workflow not active | Check Production URL, toggle Active |
| Timeout | Claude processing too long | Add 30-sec timeout in fetch, check n8n execution log |
| Works locally, fails deployed | Mixed content (HTTP vs HTTPS) | Ensure webhook URL uses `https://` |
| Mobile does not work | Using local n8n (localhost) | Switch to n8n Cloud for external access |
| Chat history lost on refresh | No localStorage | Add localStorage persistence feature |
| JSON parse error in n8n | Unescaped quotes in system prompt | Use single quotes inside prompt or escape with backslash |
