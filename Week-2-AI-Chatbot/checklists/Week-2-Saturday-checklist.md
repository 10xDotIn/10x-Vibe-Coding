# Week 2 Saturday Checklist: "Agents, Brains & Personalities"
## 10x Vibe Coding by 10x.in | Week 2: AI Chatbot

### Understanding Checklist

- [ ] **Can explain the difference between a chatbot and an agent**
  - Chatbot: receives question, generates answer, done
  - Agent: receives task, thinks, plans, executes, checks, repeats
  - Claude Code is an agent -- it plans, writes files, runs code, and iterates
  - The agent loop: receive -> think -> execute -> check -> repeat

- [ ] **Can name the three agent superpowers**
  - Tool use: agents can search, query databases, call APIs, create files
  - Planning: agents break complex tasks into multi-step solutions
  - Memory: agents remember previous interactions and build on them

- [ ] **Understands the 3-node n8n chatbot architecture**
  - Node 1: Webhook -- receives incoming messages (POST to /chat)
  - Node 2: HTTP Request -- sends message to Claude API, gets response
  - Node 3: Respond to Webhook -- sends Claude's answer back to the caller
  - Data flow: message arrives at webhook -> sent to Claude -> response returned

- [ ] **Understands how system prompts work**
  - System prompt = chatbot's personality DNA
  - Four parts: role, personality, rules, knowledge
  - Goes in the `system` field of the Claude API call
  - Different system prompts create completely different chatbots from the same backend
  - The user never sees the system prompt

- [ ] **Understands how conversation memory works**
  - Claude does not remember between separate API calls
  - Memory = sending the full conversation history array with each new message
  - The frontend stores the history and sends it every time
  - Format: `[{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}, ...]`

- [ ] **Understands routing (IF/Switch nodes)**
  - Routing = checking user intent and taking different paths
  - IF node checks a condition (e.g., message contains "joke")
  - True path goes one way, False path goes another
  - Switch node handles multiple conditions
  - This is what separates a chatbot from an agent

### Preparation for Sunday Build Day

- [ ] **n8n accessible**
  - Option A: n8n Cloud account created at n8n.io (recommended)
  - Option B: Local n8n running via `npx n8n` at localhost:5678
  - Can create new workflows

- [ ] **Anthropic API key ready**
  - Same key from Claude Code Mastery setup
  - Available at console.anthropic.com if you need to find it
  - Do NOT create a new key unless the old one was deleted

- [ ] **Claude Code installed and working**
  - Can open Claude Code in terminal
  - Can create files with prompts

- [ ] **Chatbot purpose and personality decided**
  - Chatbot name chosen: _______________
  - Purpose defined (what it does): _______________
  - Personality described (how it communicates): _______________
  - 2-3 rules it should follow: _______________

### Key Concepts Reference

| Concept | One-Line Summary |
|---------|-----------------|
| Chatbot | Answers questions -- input in, output out |
| Agent | Thinks, plans, uses tools, remembers, iterates |
| Agent Loop | Receive -> Think -> Execute -> Check -> Repeat |
| n8n | Visual workflow builder -- flowcharts that run |
| Webhook | A URL that receives incoming data (your chatbot's front door) |
| System Prompt | Hidden instructions that control chatbot personality and behavior |
| Conversation Memory | Sending full message history with each API call |
| Routing | Checking user intent and taking different workflow paths |
| Test URL | n8n URL that works only during manual testing |
| Production URL | n8n URL that works 24/7 when workflow is Active |
