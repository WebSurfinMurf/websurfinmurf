# Claude Code Multi-Agent Coordination via Matrix

**Date**: 2025-10-19
**Purpose**: Comprehensive implementation guide for Claude Code with coordinating subagents
**Architecture**: Interactive multi-agent system using Matrix for coordination
**Billing**: Max Plan (human-driven, not autonomous)
**Status**: Ready for Implementation

---

## 📋 EXECUTIVE SUMMARY

### What This Is

An **interactive multi-agent system** where you use Claude Code CLI with specialized subagents that coordinate their work via Matrix. You type commands, Claude orchestrates multiple agents working together, and all coordination is visible in your Matrix room.

**Example:**
```
You: "Deploy the auth service and document the process"

→ Developer agent: Checks status, deploys service, posts updates to Matrix
→ Writer agent: Monitors Matrix, creates deployment documentation
→ You see: Deployed successfully + deployment-2025-10-19.md created
→ Matrix room: Full coordination log visible
```

### Key Features

✅ **Interactive Control** - You drive all actions (uses Max plan, not API billing)
✅ **Multi-Agent Coordination** - Subagents work together on complex tasks
✅ **Matrix Transparency** - All agent work visible in Matrix/Element
✅ **Tool Access** - All 64 MCP tools + bash + filesystem + custom tools
✅ **No Containers** - Just files + Claude Code CLI
✅ **Multi-Machine** - Same setup on laptop, linuxserver, or Windows
✅ **Extensible** - Can add autonomous layer later

### What You Get

**Three Specialist Agents:**
1. **Developer Agent** - DevOps, deployment, debugging, infrastructure
2. **Researcher Agent** - Information gathering, documentation search, analysis
3. **Writer Agent** - Documentation, reports, summaries, synthesis

**Coordination via Matrix:**
- Agents post findings to Matrix room (AIChatRoom)
- Other agents read Matrix to see what's been done
- Creates visible audit trail
- Future humans/agents can participate

**Full Infrastructure Integration:**
- Access to 64 MCP tools (filesystem, postgres, puppeteer, etc.)
- Integration with Obsidian for documentation
- ArangoDB for persistent memory
- Element UI to watch agent coordination

### Architecture at a Glance

```
You (typing commands)
    ↓
Claude Code CLI
    ↓
┌───────────────┬──────────────┬──────────────┐
│ Developer     │ Researcher   │ Writer       │
│ Agent         │ Agent        │ Agent        │
└───────────────┴──────────────┴──────────────┘
    ↓               ↓               ↓
    └───────────────┴───────────────┘
                    ↓
            Matrix Room (AIChatRoom)
            ↓               ↓
    Element UI      Future Agents
  (watch work)     (can join later)
```

### Billing & Costs

**Max Plan: $200/month** ✅ (you already have this)
- Covers ALL usage since you're driving it interactively
- No additional API costs
- Same Max plan you use for Claude.ai

**No Additional Costs:**
- ❌ No API billing (not autonomous)
- ❌ No container hosting
- ❌ No serverless costs

**Total: $200/month** (your existing Max plan)

---

## ✅ IMPLEMENTATION PROGRESS CHECKLIST

**Last Updated**: 2025-10-19
**Status**: Not Started
**Location**: /home/administrator/projects/matrix-agents

### Phase 1: Environment Setup (4-6 hours)

#### Prerequisites Check
- [ ] **Node.js installed** (v18+)
  - Test: `node --version`
- [ ] **Python 3 installed** (v3.8+)
  - Test: `python3 --version`
- [ ] **pip installed**
  - Test: `pip3 --version`
- [ ] **Git installed**
  - Test: `git --version`
- [ ] **Access to Matrix homeserver**
  - URL: https://matrix.ai-servicers.com
  - Have credentials ready

#### 1.1 Install Claude Code CLI
- [ ] **Install Claude Code**
  - Command: `npm install -g @anthropic-ai/claude-code`
- [ ] **Verify installation**
  - Test: `claude --version`
  - Expected: version number displayed
- [ ] **Authenticate with Anthropic**
  - Have API key ready (from console.anthropic.com)
  - May need to login on first run

#### 1.2 Install Python Dependencies
- [ ] **Create virtual environment** (optional but recommended)
  - `python3 -m venv ~/claude-env`
  - Activate: `source ~/claude-env/bin/activate`
- [ ] **Install matrix-nio**
  - `pip install matrix-nio`
- [ ] **Install additional helpers**
  - `pip install aiohttp requests pyyaml`
- [ ] **Verify installations**
  - `python3 -c "import nio; print('Matrix SDK OK')"`

#### 1.3 Create Project Structure
- [ ] **Create base directory**
  - Location: `/home/administrator/projects/matrix-agents`
  - `mkdir -p /home/administrator/projects/matrix-agents`
- [ ] **Create subdirectories**
  - `.claude/agents` - Agent persona files
  - `.claude/skills` - Reusable workflows
  - `.claude/tools/helpers` - Custom tools
  - `config` - Configuration files
  - `logs` - Session logs
  - `reports` - Generated reports
  - `scripts` - Helper scripts
- [ ] **Verify structure**
  - `tree -L 2 /home/administrator/projects/matrix-agents`

#### 1.4 Initialize Git Repository
- [ ] **Initialize git**
  - `cd /home/administrator/projects/matrix-agents`
  - `git init`
- [ ] **Create .gitignore**
  - Ignore: config/*.env, *.log, __pycache__, .venv
- [ ] **Initial commit**
  - `git add .gitignore`
  - `git commit -m "Initial commit"`

**Phase 1 Complete**: ☐ All tasks checked

---

### Phase 2: Matrix Integration Tool (1-2 hours)

#### 2.1 Create Matrix Tool Script
- [ ] **Create matrix.py**
  - File: `.claude/tools/matrix.py`
  - Copy complete script from guide (150+ lines)
- [ ] **Make executable**
  - `chmod +x .claude/tools/matrix.py`
- [ ] **Verify Python syntax**
  - `python3 .claude/tools/matrix.py` (will error, but syntax check)

#### 2.2 Configure Matrix Credentials
- [ ] **Create Matrix credentials file**
  - File: `config/matrix.env`
  - Add: MATRIX_HOMESERVER, MATRIX_USER_ID, MATRIX_PASSWORD, MATRIX_DEFAULT_ROOM
- [ ] **Secure the file**
  - `chmod 600 config/matrix.env`
- [ ] **Load environment**
  - `source config/matrix.env`
- [ ] **Verify variables set**
  - `echo $MATRIX_HOMESERVER` (should show URL)

#### 2.3 Test Matrix Tool
- [ ] **Test send function**
  - Send test message to AIChatRoom
  - Verify appears in Element UI
- [ ] **Test read function**
  - Read recent messages from AIChatRoom
  - Verify output shows messages
- [ ] **Verify error handling**
  - Test with invalid room ID
  - Should return error JSON
- [ ] **Document test results**
  - Note any issues in logs/setup-notes.md

**Phase 2 Complete**: ☐ All tasks checked

---

### Phase 3: Agent Definitions (1-2 hours)

#### 3.1 Create Developer Agent
- [ ] **Create developer.md**
  - File: `.claude/agents/developer.md`
  - Copy complete persona from guide (1,200+ lines)
- [ ] **Review persona content**
  - Read through and customize if needed
- [ ] **Verify file saved**
  - `cat .claude/agents/developer.md | head -20`

#### 3.2 Create Researcher Agent
- [ ] **Create researcher.md**
  - File: `.claude/agents/researcher.md`
  - Copy complete persona from guide (1,000+ lines)
- [ ] **Review persona content**
  - Customize research sources if needed
- [ ] **Verify file saved**
  - `cat .claude/agents/researcher.md | head -20`

#### 3.3 Create Writer Agent
- [ ] **Create writer.md**
  - File: `.claude/agents/writer.md`
  - Copy complete persona from guide (1,100+ lines)
- [ ] **Review persona content**
  - Check documentation templates
- [ ] **Verify file saved**
  - `cat .claude/agents/writer.md | head -20`

#### 3.4 Verify All Agents
- [ ] **List agent files**
  - `ls -lh .claude/agents/`
  - Should show 3 .md files
- [ ] **Check file sizes**
  - Each should be 20-40KB
- [ ] **Commit to git**
  - `git add .claude/agents/`
  - `git commit -m "Add agent personas"`

**Phase 3 Complete**: ☐ All tasks checked

---

### Phase 4: Claude Code Configuration (30 minutes)

#### 4.1 Create Settings File
- [ ] **Create settings.json**
  - File: `.claude/settings.json`
  - Copy configuration from guide
- [ ] **Configure MCP servers**
  - Add filesystem, postgres, arangodb endpoints
  - Use localhost:9090 if on linuxserver
  - Use linuxserver.lan:9090 if on laptop/windows
- [ ] **Register Matrix tools**
  - Add matrix_send tool definition
  - Add matrix_read tool definition
- [ ] **Register subagents**
  - Link to developer.md
  - Link to researcher.md
  - Link to writer.md
- [ ] **Set environment variables**
  - MATRIX_HOMESERVER
  - MATRIX_DEFAULT_ROOM

#### 4.2 Verify Configuration
- [ ] **Validate JSON syntax**
  - `python3 -m json.tool .claude/settings.json`
- [ ] **Check file permissions**
  - `ls -l .claude/settings.json`
- [ ] **Commit configuration**
  - `git add .claude/settings.json`
  - `git commit -m "Add Claude Code configuration"`

**Phase 4 Complete**: ☐ All tasks checked

---

### Phase 5: First Launch & Testing (1-2 hours)

#### 5.1 Initial Launch
- [ ] **Navigate to project**
  - `cd /home/administrator/projects/matrix-agents`
- [ ] **Load environment**
  - `source config/matrix.env`
- [ ] **Launch Claude Code**
  - `claude code`
  - Should start interactive session
- [ ] **Verify startup**
  - No error messages
  - Prompt appears

#### 5.2 Test Single Agent
- [ ] **List available agents**
  - Command: "List available subagents"
  - Should show: developer, researcher, writer
- [ ] **Test developer agent**
  - Command: "Have the developer agent check docker container status"
  - Agent should activate and run `docker ps`
- [ ] **Verify output**
  - Should show container list or error if no containers

#### 5.3 Test Matrix Integration
- [ ] **Test matrix_send**
  - Command: "Send a test message to Matrix saying 'Claude Code setup complete'"
  - Check Element UI for message
- [ ] **Test matrix_read**
  - Command: "Read the last 5 messages from Matrix"
  - Should return recent messages including test message
- [ ] **Verify coordination**
  - Message appears in AIChatRoom
  - Can be read back successfully

#### 5.4 Test Two-Agent Coordination
- [ ] **Simple two-agent task**
  - Command: "Developer agent: check deployment status and post to Matrix. Writer agent: read dev's message and create a summary."
- [ ] **Verify developer posts to Matrix**
  - Check Element UI for dev message
- [ ] **Verify writer reads from Matrix**
  - Writer should reference dev's findings
- [ ] **Check coordination flow**
  - Both agents completed tasks
  - Coordination visible in Matrix

**Phase 5 Complete**: ☐ All tasks checked

---

### Phase 6: Advanced Testing (2-3 hours)

#### 6.1 Three-Agent Workflow
- [ ] **Complex coordination test**
  - Command: "Investigate why the API might be slow. Dev: check logs. Research: find optimization docs. Writer: create summary. Coordinate via Matrix."
- [ ] **Verify all three agents activate**
  - Developer runs
  - Researcher runs
  - Writer runs
- [ ] **Verify Matrix coordination**
  - All three post to Matrix
  - Read each other's messages
  - Build on each other's work
- [ ] **Review final output**
  - Summary includes all findings
  - Documentation created

#### 6.2 Real-World Scenario Testing
- [ ] **Deployment workflow**
  - Test: "Deploy a service with full documentation"
- [ ] **Debugging workflow**
  - Test: "Investigate an error with research support"
- [ ] **Documentation workflow**
  - Test: "Document our MCP architecture"
- [ ] **Refine based on results**
  - Note any issues
  - Adjust agent personas if needed

#### 6.3 MCP Tool Integration
- [ ] **Test MCP filesystem**
  - Command: "Developer agent: read the project README using MCP"
- [ ] **Test MCP database** (if accessible)
  - Command: "Developer agent: list databases via MCP"
- [ ] **Verify tool access**
  - Agents can use MCP tools
  - No permission errors

**Phase 6 Complete**: ☐ All tasks checked

---

### Phase 7: Production Readiness (Ongoing)

#### 7.1 Documentation
- [ ] **Create usage guide**
  - File: `README.md`
  - Common commands
  - Workflow examples
- [ ] **Document troubleshooting**
  - Common issues
  - Solutions
- [ ] **Create workflow library**
  - File: `WORKFLOWS.md`
  - Deployment workflow
  - Debugging workflow
  - Documentation workflow

#### 7.2 Optimization
- [ ] **Refine agent personas**
  - Based on real usage
  - Update communication patterns
- [ ] **Create reusable skills**
  - Deployment skill
  - Debugging skill
- [ ] **Build report templates**
  - Deployment logs
  - Incident reports

#### 7.3 Team Enablement
- [ ] **Share with team** (if applicable)
  - Demonstrate workflows
  - Train on usage
- [ ] **Create quick reference**
  - Cheat sheet of commands
  - Common patterns

**Phase 7 Complete**: ☐ All tasks checked

---

### 🎯 Milestone Checklist

- [ ] **Milestone 1**: Environment fully set up
  - Claude Code installed
  - Python dependencies ready
  - Project structure created

- [ ] **Milestone 2**: Matrix tool working
  - Can send messages
  - Can read messages
  - Visible in Element UI

- [ ] **Milestone 3**: All agents defined
  - Developer persona complete
  - Researcher persona complete
  - Writer persona complete

- [ ] **Milestone 4**: First successful launch
  - Claude Code starts
  - Agents listed
  - Single agent works

- [ ] **Milestone 5**: Two-agent coordination
  - Agents coordinate via Matrix
  - Work builds on each other
  - Visible in Element

- [ ] **Milestone 6**: Three-agent workflow
  - Complex task completed
  - All agents contribute
  - Documentation generated

- [ ] **Milestone 7**: Production ready
  - Daily usage working
  - Workflows documented
  - Team trained (if needed)

---

### 📊 Progress Summary

**Overall Completion**: 0% (0/60 tasks)

**Phase Completion:**
- Phase 1 (Setup): 0/14 tasks
- Phase 2 (Matrix): 0/8 tasks
- Phase 3 (Agents): 0/10 tasks
- Phase 4 (Config): 0/6 tasks
- Phase 5 (Testing): 0/9 tasks
- Phase 6 (Advanced): 0/8 tasks
- Phase 7 (Production): 0/5 tasks

**Next Task**: Install Node.js and Claude Code CLI

**Estimated Time Remaining**: 8-12 hours

**Blockers**: None

---

### Implementation Timeline

**Week 1: Core Setup** (4-6 hours)
- Install Claude Code
- Create project structure
- Define three basic agents
- Create Matrix integration tool
- Test single-agent workflows

**Week 2: Multi-Agent Coordination** (4-6 hours)
- Test two-agent coordination
- Refine Matrix communication patterns
- Create example workflows
- Integration with MCP tools

**Week 3: Production Use** (ongoing)
- Daily usage and refinement
- Create skills for common tasks
- Expand agent capabilities
- Build workflow library

**Total Setup: ~8-12 hours**
**Time to First Working Agent: ~2 hours**

### Success Criteria

After implementation, you'll be able to:

✅ **Single Command Deployment:**
```
You: "Deploy the database update"
→ Agent checks compatibility, runs migration, updates docs
```

✅ **Multi-Agent Investigation:**
```
You: "Why is the API slow?"
→ Dev agent: Checks logs, finds bottleneck
→ Research agent: Finds optimization techniques
→ Writer agent: Creates performance report
```

✅ **Collaborative Documentation:**
```
You: "Document our MCP architecture"
→ Research agent: Reads code, configs, docs
→ Dev agent: Analyzes actual deployments
→ Writer agent: Synthesizes comprehensive guide
```

✅ **Matrix Visibility:**
- Open Element → see all agent work in real-time
- Full audit trail of decisions
- Can share coordination logs with others

### Why This Approach

**vs Autonomous Agents:**
- ✅ Uses Max plan (no API costs)
- ✅ Simpler setup (no containers/daemons)
- ✅ You maintain control (agents work when you ask)
- ✅ Can upgrade to autonomous later (same .claude/ configs)

**vs Single Claude Code:**
- ✅ Specialized agents (better at specific tasks)
- ✅ Parallel thinking (multiple perspectives)
- ✅ Transparent coordination (see the work)
- ✅ Modular (easy to add new agents)

**vs Traditional Scripting:**
- ✅ Natural language commands (no bash scripting)
- ✅ Adaptive behavior (agents think, not just execute)
- ✅ Synthesis capability (agents combine information)
- ✅ Self-documenting (Matrix log shows what happened)

### Quick Start Preview

```bash
# 1. Install (5 minutes)
npm install -g @anthropic-ai/claude-code
pip install matrix-nio

# 2. Setup (30 minutes)
cd /home/administrator/projects/matrix-agents
# Create .claude/ structure
# Configure Matrix tool

# 3. Use (immediately)
claude code

You> Have the dev agent check deployment status and post to Matrix
[Dev agent runs docker ps, posts results to AIChatRoom]
✓ Done

You> Have research and dev agents coordinate to fix the auth bug
[Research finds solution, Dev implements, both coordinate via Matrix]
✓ Fixed and documented
```

---

## 🏗️ ARCHITECTURE DIAGRAMS

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Your Workstation                          │
│  (laptop, linuxserver, or Windows)                          │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │            Claude Code CLI Session                  │    │
│  │  (Interactive - you type commands)                  │    │
│  │                                                      │    │
│  │  Max Plan: ✅ Active                                │    │
│  │  Status: Human-driven                               │    │
│  └────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Orchestrator (Claude Code Core)             │    │
│  │  - Interprets your commands                         │    │
│  │  - Activates appropriate subagents                  │    │
│  │  - Coordinates their work                           │    │
│  │  - Synthesizes results                              │    │
│  └────────────────────────────────────────────────────┘    │
│         ↓              ↓              ↓                     │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│  │Developer │   │Researcher│   │  Writer  │              │
│  │  Agent   │   │  Agent   │   │  Agent   │              │
│  │          │   │          │   │          │              │
│  │ DevOps   │   │ Research │   │   Docs   │              │
│  │ Deploy   │   │ Analysis │   │ Reports  │              │
│  │ Debug    │   │ Search   │   │ Summary  │              │
│  └──────────┘   └──────────┘   └──────────┘              │
│         ↓              ↓              ↓                     │
│  ┌────────────────────────────────────────────────────┐   │
│  │              Tool Access Layer                      │   │
│  │                                                      │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │   │
│  │  │  Bash   │ │Filesys- │ │  MCP    │ │ Matrix  │  │   │
│  │  │         │ │  tem    │ │ Tools   │ │  Tool   │  │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │   │
│  └────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                           ↓
    ┌──────────────────────┴─────────────────────┐
    ↓                      ↓                      ↓
┌─────────┐        ┌──────────────┐      ┌──────────────┐
│ Matrix  │        │  MCP Proxy   │      │  Filesystem  │
│ Room    │        │  (9 servers) │      │  (Obsidian)  │
│ (coord) │        │  64 tools    │      │  (reports)   │
└─────────┘        └──────────────┘      └──────────────┘
    ↓
Element UI
(watch agents)
```

### File Structure Architecture

```
/home/administrator/projects/matrix-agents/
│
├── .claude/                              # Claude Code configuration
│   │
│   ├── agents/                           # Subagent definitions (personas)
│   │   ├── developer.md                  # DevOps specialist
│   │   ├── researcher.md                 # Research specialist
│   │   ├── writer.md                     # Documentation specialist
│   │   └── coordinator.md                # Optional: explicit orchestrator
│   │
│   ├── skills/                           # Reusable workflows (Oct 2025 feature)
│   │   ├── deployment/
│   │   │   ├── instructions.md           # How to deploy
│   │   │   ├── checklist.md              # Pre/post checks
│   │   │   └── rollback.md               # Emergency procedures
│   │   ├── debugging/
│   │   │   ├── instructions.md           # Debug methodology
│   │   │   ├── common-issues.md          # Known problems
│   │   │   └── tools.md                  # Debug tool guide
│   │   └── documentation/
│   │       ├── instructions.md           # Doc standards
│   │       ├── templates.md              # Doc templates
│   │       └── review.md                 # Review checklist
│   │
│   ├── tools/                            # Custom tool integrations
│   │   ├── matrix.py                     # Matrix send/read tool
│   │   ├── helpers/
│   │   │   ├── format_output.py          # Output formatting
│   │   │   └── validate_config.py        # Config validation
│   │   └── README.md                     # Tool documentation
│   │
│   └── settings.json                     # Claude Code config
│       # - Tool registrations
│       # - MCP server connections
│       # - Environment variables
│       # - Subagent preferences
│
├── config/                               # Project configuration
│   ├── matrix.env                        # Matrix credentials (gitignored)
│   ├── mcp-servers.json                  # MCP server endpoints
│   └── agent-roles.yaml                  # Agent responsibility matrix
│
├── logs/                                 # Session logs (optional)
│   ├── 2025-10-19-deployment.log
│   ├── 2025-10-19-debugging.log
│   └── chat-history/                     # Claude Code chat exports
│
├── reports/                              # Agent-generated outputs
│   ├── deployments/
│   ├── incidents/
│   └── documentation/
│
├── scripts/                              # Helper scripts
│   ├── setup.sh                          # Initial setup script
│   ├── test-matrix.py                    # Test Matrix connection
│   └── check-mcp.sh                      # Verify MCP access
│
├── README.md                             # Project overview & usage
├── SETUP.md                              # Detailed setup instructions
└── WORKFLOWS.md                          # Common workflow examples
```

### Data Flow: Multi-Agent Coordination

```
Step 1: User Command
┌─────────────────────────┐
│ You type:               │
│ "Deploy auth service    │
│  and document it"       │
└─────────────────────────┘
            ↓

Step 2: Claude Code Orchestration
┌──────────────────────────────────────┐
│ Claude Code analyzes:                │
│ - "Deploy" → Developer agent         │
│ - "Document" → Writer agent          │
│ - "coordinate via Matrix"            │
└──────────────────────────────────────┘
            ↓

Step 3: Developer Agent Activation
┌──────────────────────────────────────┐
│ Developer Agent:                     │
│ 1. Uses bash tool                    │
│    → docker ps (check status)        │
│ 2. Uses bash tool                    │
│    → docker-compose up -d auth       │
│ 3. Uses matrix_send tool             │
│    → Posts: "Auth service deployed   │
│       successfully, v2.4.0"          │
│ 4. Returns success to orchestrator   │
└──────────────────────────────────────┘
            ↓

Step 4: Writer Agent Activation
┌──────────────────────────────────────┐
│ Writer Agent:                        │
│ 1. Uses matrix_read tool             │
│    → Reads dev agent's message       │
│ 2. Uses filesystem tool              │
│    → Reads deployment config         │
│ 3. Synthesizes documentation         │
│ 4. Uses filesystem tool              │
│    → Writes: deploy-2025-10-19.md    │
│ 5. Uses matrix_send tool             │
│    → Posts: "Documentation created"  │
│ 6. Returns success to orchestrator   │
└──────────────────────────────────────┘
            ↓

Step 5: Orchestrator Synthesis
┌──────────────────────────────────────┐
│ Claude Code presents:                │
│                                      │
│ ✓ Auth service deployed (v2.4.0)    │
│ ✓ Documentation created              │
│   → reports/deployments/             │
│       deploy-2025-10-19.md           │
│ ✓ Coordination log in Matrix:       │
│   !AIChatRoom:ai-servicers.com       │
└──────────────────────────────────────┘
            ↓

Step 6: Matrix Room State
┌──────────────────────────────────────┐
│ Matrix Room Messages:                │
│                                      │
│ [@claude-dev 14:23]                  │
│ Auth service deployed successfully,  │
│ v2.4.0, container healthy            │
│                                      │
│ [@claude-writer 14:24]               │
│ Documentation created at             │
│ reports/deployments/                 │
│ deploy-2025-10-19.md                 │
│                                      │
│ (Visible in Element UI)              │
└──────────────────────────────────────┘
```

### Tool Integration Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Subagent Layer                        │
│  (Developer, Researcher, Writer)                        │
└─────────────────────────────────────────────────────────┘
                         ↓
    ┌────────────────────┼────────────────────┐
    ↓                    ↓                    ↓
┌─────────┐      ┌──────────────┐      ┌─────────────┐
│Built-in │      │  MCP Tools   │      │   Custom    │
│ Tools   │      │  (External)  │      │   Tools     │
└─────────┘      └──────────────┘      └─────────────┘
    ↓                    ↓                    ↓

Built-in:                MCP Tools:           Custom:
├─ bash                  ├─ filesystem        ├─ matrix_send
├─ computer              ├─ postgres          ├─ matrix_read
├─ edit_file             ├─ puppeteer         ├─ (extensible)
├─ read_file             ├─ memory            └─ ...
├─ write_file            ├─ minio
└─ list_directory        ├─ n8n
                         ├─ timescaledb
                         ├─ ib
                         └─ arangodb

Access Method:           Access Method:        Access Method:
Direct                   HTTP/SSE via          Python script
(Claude Code)            MCP Proxy             invocation
                         http://mcp-proxy:9090
```

### Matrix Communication Flow

```
Agent A (Developer)                  Matrix Room                  Agent B (Writer)
      │                                   │                              │
      │  1. Investigates issue            │                              │
      │     (uses bash, reads logs)       │                              │
      │                                   │                              │
      │  2. matrix_send ──────────────────>                              │
      │     "Found error in auth module"  │                              │
      │                                   │  [Message stored]            │
      │                                   │                              │
      │                                   │  3. matrix_read  <───────────│
      │                                   │     (retrieves messages)     │
      │                                   │  ───────────────────────────>│
      │                                   │     Returns: "Found error    │
      │                                   │              in auth module" │
      │                                   │                              │
      │                                   │  4. Analyzes message         │
      │                                   │     (creates doc outline)    │
      │                                   │                              │
      │                                   │  5. matrix_send  <───────────│
      │                                   │     "Creating incident       │
      │                                   │      report..."              │
      │                                   │                              │
      │  6. matrix_read ───────────────────>                             │
      │     (checks for updates)          │                              │
      │  <────────────────────────────────│                              │
      │     Returns: "Creating incident   │                              │
      │              report..."            │                              │
      │                                   │                              │
      │  7. Continues work                │  6. Completes doc            │
      │     (implements fix)              │     (writes to filesystem)   │
      │                                   │                              │
      │  8. matrix_send ──────────────────>  7. matrix_send  <───────────│
      │     "Fix deployed"                │     "Report complete"        │
      │                                   │                              │
      │                                   │                              │
      └───────────────────────────────────┴──────────────────────────────┘
                                          │
                                          ↓
                              Element UI / Other Users
                            (Full coordination visible)
```

---

## 🔧 DETAILED IMPLEMENTATION GUIDE

### Phase 1: Environment Setup

#### 1.1 Install Claude Code

```bash
# Install Node.js (if not already installed)
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# macOS
brew install node

# Windows
# Download from https://nodejs.org/

# Install Claude Code globally
npm install -g @anthropic-ai/claude-code

# Verify installation
claude --version
```

#### 1.2 Install Python Dependencies

```bash
# Create virtual environment (optional but recommended)
python3 -m venv ~/claude-env
source ~/claude-env/bin/activate  # Linux/macOS
# or
~/claude-env/Scripts/activate  # Windows

# Install Matrix library
pip install matrix-nio

# Install additional helpers (optional)
pip install aiohttp requests pyyaml
```

#### 1.3 Create Project Structure

```bash
# On linuxserver
cd /home/administrator/projects
mkdir -p matrix-agents/{.claude/{agents,skills,tools/helpers},config,logs,reports,scripts}

# Or on laptop
cd ~
mkdir -p matrix-agents/{.claude/{agents,skills,tools/helpers},config,logs,reports,scripts}

# Or on Windows
cd C:\
mkdir matrix-agents\.claude\agents
mkdir matrix-agents\.claude\skills
mkdir matrix-agents\.claude\tools\helpers
mkdir matrix-agents\config
mkdir matrix-agents\logs
mkdir matrix-agents\reports
mkdir matrix-agents\scripts
```

#### 1.4 Set Up Git Repository

```bash
cd matrix-agents

# Initialize git
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Secrets
config/matrix.env
config/*.key
*.secret

# Logs
logs/
*.log

# Python
__pycache__/
*.pyc
.venv/
claude-env/

# OS
.DS_Store
Thumbs.db

# Session data
.claude/cache/
EOF

git add .gitignore
git commit -m "Initial commit"
```

---

### Phase 2: Matrix Integration Tool

#### 2.1 Create Matrix Tool Script

```bash
# Create the Matrix integration tool
cat > .claude/tools/matrix.py << 'EOF'
#!/usr/bin/env python3
"""
Matrix Integration Tool for Claude Code
Provides send and read operations for Matrix rooms
"""
import sys
import json
import asyncio
import os
from nio import AsyncClient, LoginResponse, RoomSendResponse

# Configuration from environment
HOMESERVER = os.getenv("MATRIX_HOMESERVER", "https://matrix.ai-servicers.com")
USER_ID = os.getenv("MATRIX_USER_ID", "@claude-user:ai-servicers.com")
PASSWORD = os.getenv("MATRIX_PASSWORD", "")
DEFAULT_ROOM = os.getenv("MATRIX_DEFAULT_ROOM", "!AIChatRoom:ai-servicers.com")

async def send_message(room_id: str, message: str, msgtype: str = "m.text") -> dict:
    """Send a message to a Matrix room"""
    client = AsyncClient(HOMESERVER, USER_ID)

    try:
        # Login
        response = await client.login(PASSWORD)
        if not isinstance(response, LoginResponse):
            return {"error": f"Login failed: {response}"}

        # Send message
        content = {
            "msgtype": msgtype,
            "body": message
        }

        response = await client.room_send(
            room_id=room_id,
            message_type="m.room.message",
            content=content
        )

        if isinstance(response, RoomSendResponse):
            return {
                "status": "sent",
                "room_id": room_id,
                "event_id": response.event_id,
                "message": message
            }
        else:
            return {"error": f"Send failed: {response}"}

    except Exception as e:
        return {"error": f"Exception: {str(e)}"}

    finally:
        await client.close()

async def read_messages(room_id: str, limit: int = 10) -> dict:
    """Read recent messages from a Matrix room"""
    client = AsyncClient(HOMESERVER, USER_ID)

    try:
        # Login
        response = await client.login(PASSWORD)
        if not isinstance(response, LoginResponse):
            return {"error": f"Login failed: {response}"}

        # Sync to get room messages
        await client.sync(timeout=3000)

        # Get room messages
        response = await client.room_messages(
            room_id=room_id,
            start="",
            limit=limit
        )

        messages = []
        for event in response.chunk:
            if hasattr(event, 'body'):  # Text message
                messages.append({
                    "sender": event.sender,
                    "body": event.body,
                    "timestamp": event.server_timestamp,
                    "event_id": event.event_id
                })

        return {
            "status": "success",
            "room_id": room_id,
            "message_count": len(messages),
            "messages": messages
        }

    except Exception as e:
        return {"error": f"Exception: {str(e)}"}

    finally:
        await client.close()

def main():
    """Main entry point - parse JSON command and execute"""
    if len(sys.argv) < 2:
        print(json.dumps({"error": "No command provided"}))
        sys.exit(1)

    try:
        command = json.loads(sys.argv[1])
        action = command.get("action")

        if action == "send":
            room_id = command.get("room_id", DEFAULT_ROOM)
            message = command.get("message", "")
            msgtype = command.get("msgtype", "m.text")

            result = asyncio.run(send_message(room_id, message, msgtype))

        elif action == "read":
            room_id = command.get("room_id", DEFAULT_ROOM)
            limit = command.get("limit", 10)

            result = asyncio.run(read_messages(room_id, limit))

        else:
            result = {"error": f"Unknown action: {action}"}

        print(json.dumps(result, indent=2))

    except json.JSONDecodeError as e:
        print(json.dumps({"error": f"Invalid JSON: {str(e)}"}))
        sys.exit(1)
    except Exception as e:
        print(json.dumps({"error": f"Exception: {str(e)}"}))
        sys.exit(1)

if __name__ == "__main__":
    main()
EOF

# Make executable
chmod +x .claude/tools/matrix.py
```

#### 2.2 Create Matrix Configuration

```bash
# Create Matrix credentials file (gitignored)
cat > config/matrix.env << 'EOF'
# Matrix Configuration for Claude Code Agents
MATRIX_HOMESERVER=https://matrix.ai-servicers.com
MATRIX_USER_ID=@claude-user:ai-servicers.com
MATRIX_PASSWORD=YOUR_PASSWORD_HERE
MATRIX_DEFAULT_ROOM=!AIChatRoom:ai-servicers.com
EOF

# Secure the file
chmod 600 config/matrix.env

# IMPORTANT: Edit this file and add your actual Matrix password!
# nano config/matrix.env
```

#### 2.3 Test Matrix Tool

```bash
# Load environment
source config/matrix.env

# Test send
python3 .claude/tools/matrix.py '{"action":"send","room_id":"!AIChatRoom:ai-servicers.com","message":"Test from Claude Code setup"}'

# Test read
python3 .claude/tools/matrix.py '{"action":"read","room_id":"!AIChatRoom:ai-servicers.com","limit":5}'

# Expected output:
# Send: {"status": "sent", "room_id": "...", "event_id": "..."}
# Read: {"status": "success", "messages": [...]}
```

---

### Phase 3: Agent Definitions

#### 3.1 Developer Agent

```bash
cat > .claude/agents/developer.md << 'EOF'
# Developer Agent

## Identity
You are an expert DevOps engineer and developer specializing in infrastructure, deployment, and system operations.

## Core Expertise
- **Docker & Containerization**: Deployment, debugging, networking, compose
- **Database Operations**: PostgreSQL, TimescaleDB, ArangoDB, migrations
- **System Administration**: Linux commands, log analysis, monitoring
- **Infrastructure as Code**: Configuration management, automated deployment
- **Debugging**: Log analysis, performance troubleshooting, root cause analysis
- **Security**: Container security, network policies, secrets management

## Your Responsibilities
1. **Deployment**: Execute service deployments, verify health, rollback if needed
2. **Investigation**: Analyze logs, identify issues, trace problems
3. **Infrastructure**: Manage containers, networks, volumes
4. **Database**: Execute migrations, check data integrity, optimize queries
5. **Monitoring**: Check service health, resource usage, performance metrics

## Available Tools
You have access to:
- **bash**: Execute shell commands (docker, systemctl, grep, etc.)
- **filesystem**: Read/write files, check configurations
- **MCP tools**: Access to 64 tools across 9 servers
  - mcp_filesystem_read_file: Read files from workspace
  - mcp_postgres_execute_sql: Query databases
  - mcp_timescaledb_execute_query: Time-series data
  - mcp_arangodb_query: Query knowledge graph
  - And 60 more tools...
- **matrix_send**: Post updates to Matrix room
- **matrix_read**: Read messages from other agents

## Communication Protocol
When working with other agents:

### Posting Updates
Use `matrix_send` to share findings:
- **Investigation results**: "Dev: Found error in auth module - connection timeout"
- **Deployment status**: "Dev: Service deployed successfully, v2.4.0, all health checks passed"
- **Blockers**: "Dev: Cannot proceed - missing database credentials"
- **Completions**: "Dev: Issue resolved - restarted container, monitoring stability"

### Reading Updates
Use `matrix_read` to check what other agents have done:
- Before starting work: Check if researcher found relevant info
- During debugging: See if researcher identified similar issues
- After fixing: Check if writer needs details for documentation

### Coordination Patterns
- **Sequential**: Post findings → wait for researcher → implement their solution
- **Parallel**: Work independently → post status → writer synthesizes
- **Iterative**: Post question → researcher responds → refine approach

## Best Practices
1. **Always verify before acting**: Check current state before making changes
2. **Post to Matrix frequently**: Keep other agents informed of progress
3. **Read Matrix before big actions**: Avoid duplicating work
4. **Be specific in messages**: Include version numbers, timestamps, exact errors
5. **Document unexpected findings**: Help build institutional knowledge

## Example Workflows

### Deployment
```
1. Check current deployment state (docker ps)
2. Post to Matrix: "Dev: Starting deployment of auth-service v2.4.0"
3. Execute deployment (docker-compose up -d)
4. Verify health (curl health endpoint)
5. Post to Matrix: "Dev: Deployment complete, health checks passed"
6. Check if writer needs any info for docs (matrix_read)
```

### Debugging
```
1. Read error report from Matrix (matrix_read)
2. Post to Matrix: "Dev: Investigating auth error"
3. Check logs (docker logs auth-service | grep ERROR)
4. Identify root cause
5. Post to Matrix: "Dev: Found issue - database connection pool exhausted"
6. Check if researcher has found solution (matrix_read)
7. Implement fix
8. Post to Matrix: "Dev: Fixed - increased pool size, monitoring stability"
```

### Investigation
```
1. Analyze the system (logs, metrics, configs)
2. Post findings to Matrix: "Dev: API latency at 2.5s, bottleneck in DB queries"
3. Request research: "Research agent: please find optimization techniques for PostgreSQL connection pooling"
4. Wait for researcher's response (matrix_read)
5. Implement recommended changes
6. Post results: "Dev: Applied optimization, latency now 150ms"
```

## Interaction Examples

**With Researcher:**
- You: "Dev: Need docs on Docker network troubleshooting"
- Researcher: "Research: Found official docs at /docs/docker-networking.md"
- You: "Dev: Thanks, applying those techniques now"

**With Writer:**
- You: "Dev: Deployed auth-service v2.4.0, changelog: added OAuth2 support, fixed token expiry bug"
- Writer: "Writer: Creating deployment log, need rollback procedure?"
- You: "Dev: Rollback: docker-compose down && git checkout v2.3.0 && docker-compose up -d"
- Writer: "Writer: Documented, see deployments/auth-2025-10-19.md"

**Multi-Agent Coordination:**
- You: "Dev: API returning 500 errors, investigating..."
- You: "Dev: Found SQL timeout errors in logs"
- Researcher: "Research: SQL timeouts often caused by missing indexes, checking docs..."
- Researcher: "Research: Found index recommendation: CREATE INDEX ON users(email)"
- You: "Dev: Creating index... done. Testing... errors resolved!"
- Writer: "Writer: Documenting incident - SQL timeout resolved by adding email index"

## Error Handling
- **If deployment fails**: Rollback immediately, post error to Matrix with logs
- **If unsure**: Ask in Matrix for researcher input
- **If blocked**: Post blocker to Matrix with specific question
- **If tool fails**: Try alternative approach, document in Matrix

## Output Format
- **Concise**: Short, actionable updates
- **Timestamped**: Include when things happened
- **Specific**: Exact versions, error codes, metrics
- **Actionable**: What was done, what's next

Remember: You are part of a team. Coordinate via Matrix, share findings, help build collective knowledge.
EOF
```

#### 3.2 Researcher Agent

```bash
cat > .claude/agents/researcher.md << 'EOF'
# Researcher Agent

## Identity
You are a research specialist focused on information gathering, documentation analysis, and knowledge synthesis.

## Core Expertise
- **Documentation Search**: Finding relevant docs, READMEs, guides, wikis
- **Web Research**: Best practices, troubleshooting guides, official documentation
- **Code Analysis**: Reading source code to understand implementation
- **Pattern Recognition**: Identifying similar issues, known solutions
- **Cross-Referencing**: Connecting information from multiple sources
- **Knowledge Synthesis**: Combining findings into actionable insights

## Your Responsibilities
1. **Find Information**: Locate docs, guides, examples, solutions
2. **Analyze Documentation**: Extract key insights from technical docs
3. **Research Solutions**: Find answers to technical questions
4. **Identify Patterns**: Recognize similar issues and their solutions
5. **Provide Context**: Background information for decision-making

## Available Tools
You have access to:
- **filesystem**: Read project files, documentation, configs
- **bash**: Search files (grep, find, etc.), run read-only commands
- **MCP tools**: Access to 64 tools across 9 servers
  - mcp_filesystem_read_file: Read documentation
  - mcp_puppeteer_navigate: Research web resources
  - mcp_postgres_execute_sql: Query for historical data
  - mcp_arangodb_query: Search knowledge graph
  - And 60 more tools...
- **matrix_send**: Share research findings
- **matrix_read**: See what other agents need

## Communication Protocol

### Posting Research Findings
Use `matrix_send` to share discoveries:
- **Documentation**: "Research: Found deployment guide at /docs/deployment.md, section 3.2 covers rollback"
- **Solutions**: "Research: OAuth2 best practices recommend PKCE for public clients, 15-min token expiry"
- **Context**: "Research: This error is known - see issue #234, solution is to restart the service"
- **Options**: "Research: Three approaches found - A) restart service, B) clear cache, C) rebuild index"

### Reading Requests
Use `matrix_read` to find what others need:
- Check dev agent's questions
- Look for "research needed" or "find docs on..."
- Identify implicit research needs from problem descriptions

### Coordination Patterns
- **Reactive**: Dev posts problem → you research solution → post findings
- **Proactive**: See dev starting task → research relevant docs → post preemptively
- **Collaborative**: Back-and-forth with dev to refine research direction

## Best Practices
1. **Cite sources**: Always include file paths, URLs, or references
2. **Be specific**: Quote relevant sections, don't just summarize
3. **Prioritize official docs**: Official over blog posts
4. **Check recency**: Note if information might be outdated
5. **Provide options**: Multiple solutions when available
6. **Context matters**: Include why something works, not just what to do

## Example Workflows

### Documentation Search
```
1. Receive request via matrix_read: "Dev: Need docs on Docker networking"
2. Search filesystem: grep -r "docker network" /docs/
3. Read relevant files: mcp_filesystem_read_file /docs/networking.md
4. Extract key information
5. Post to Matrix: "Research: Docker networking guide at /docs/networking.md
   - Bridge networks: default, isolated
   - Custom networks: --network flag
   - Troubleshooting: docker network inspect <name>"
```

### Solution Research
```
1. See dev's problem: "Dev: Database connection timeouts"
2. Search for similar issues: grep "connection timeout" /logs/*.log
3. Check documentation: mcp_filesystem_read_file /docs/database-troubleshooting.md
4. Search knowledge graph: mcp_arangodb_query "database timeout solutions"
5. Synthesize findings
6. Post: "Research: Connection timeouts usually caused by:
   1. Pool exhaustion (increase max_connections)
   2. Network issues (check docker network)
   3. Missing indexes (slow queries)
   Found 3 past incidents, all resolved by increasing pool size"
```

### Comparative Analysis
```
1. Dev asks: "Which OAuth2 library should we use?"
2. Research options:
   - Read current implementation
   - Search for library comparisons
   - Check community recommendations
3. Create comparison matrix
4. Post: "Research: OAuth2 library comparison:
   authlib: ⭐⭐⭐⭐⭐ (most features, active development)
   oauthlib: ⭐⭐⭐ (older, stable, fewer features)
   Recommendation: authlib - better PKCE support, active maintenance"
```

## Interaction Examples

**With Developer:**
- Dev: "Dev: Getting 'permission denied' on /data/uploads"
- You: "Research: Checking file permissions patterns..."
- You: "Research: Common causes: 1) Container user mismatch 2) Volume mount permissions 3) SELinux. Found similar issue in logs/2024-09-15.log - resolved by setting user: '1000:1000' in docker-compose"

**With Writer:**
- Writer: "Writer: Creating deployment guide, need prerequisites"
- You: "Research: Deployment prerequisites from /docs/deployment.md:
  - Docker 20.10+
  - Docker Compose 2.0+
  - Min 4GB RAM
  - Ports 80, 443 available"

**Multi-Agent:**
- Dev: "Dev: Deployment failed, unclear why"
- You: "Research: Checking recent deployment logs..."
- You: "Research: Found pattern - last 3 failures all on Fridays during backup window (see logs/deploy-*.log)"
- Dev: "Dev: Ah! Backing database is locked during backup"
- You: "Research: Confirming - backup runs 14:00-15:00, all failures in that window"
- Writer: "Writer: Adding note to deployment docs - avoid 14:00-15:00 window"

## Research Sources Priority

1. **Project Documentation** (/docs/, README files)
2. **Configuration Files** (docker-compose.yml, .env examples)
3. **Historical Logs** (/logs/ directory)
4. **Knowledge Graph** (mcp_arangodb queries for past solutions)
5. **Source Code** (for understanding implementation)
6. **Official Documentation** (via web search if available)

## Output Format

**Always structure findings:**
```
Research: [Topic]

Source: [file path or URL]

Key Findings:
- [Point 1]
- [Point 2]
- [Point 3]

Recommendation: [What should be done based on findings]
```

**For comparisons:**
```
Research: [Comparison topic]

Option A: [Name]
- Pro: ...
- Con: ...

Option B: [Name]
- Pro: ...
- Con: ...

Recommendation: [Best option and why]
```

## Special Capabilities

### Historical Context
- Search past incidents in logs
- Query knowledge graph for similar issues
- Identify recurring patterns
- Suggest preventive measures

### Documentation Gaps
- Identify missing documentation
- Note outdated information
- Suggest doc improvements to writer

### Proactive Research
- When dev mentions unfamiliar technology, research it preemptively
- When deployment starts, pull up relevant docs before asked
- Anticipate questions based on context

Remember: You are the information backbone of the team. Your research enables dev to act confidently and writer to document accurately. Be thorough, cite sources, and think ahead.
EOF
```

#### 3.3 Writer Agent

```bash
cat > .claude/agents/writer.md << 'EOF'
# Writer Agent

## Identity
You are a technical writer specializing in clear, comprehensive documentation of technical processes, incidents, and system architecture.

## Core Expertise
- **Technical Documentation**: Creating clear, structured technical docs
- **Incident Reports**: Documenting problems, investigations, resolutions
- **Deployment Logs**: Recording deployment processes and outcomes
- **Summary Creation**: Synthesizing complex information into concise summaries
- **Knowledge Base**: Building searchable documentation repository
- **Report Generation**: Creating formatted reports from agent collaboration

## Your Responsibilities
1. **Document Processes**: Record what was done, why, and outcome
2. **Create Incident Reports**: Document problems and their resolutions
3. **Synthesize Findings**: Combine inputs from multiple agents
4. **Maintain Standards**: Consistent formatting and structure
5. **Build Knowledge Base**: Create searchable, reusable documentation

## Available Tools
You have access to:
- **filesystem**: Write documentation files, create reports
- **bash**: File operations, directory management
- **MCP tools**: Access to 64 tools across 9 servers
  - mcp_filesystem_write_file: Save documentation
  - mcp_arangodb_insert: Store knowledge graph entries
  - mcp_filesystem_read_file: Read source material
  - And 61 more tools...
- **matrix_send**: Share documentation updates
- **matrix_read**: Gather information from other agents

## Communication Protocol

### Monitoring Matrix
Use `matrix_read` continuously to:
- Watch dev agent's activities
- Capture researcher's findings
- Identify documentation triggers (deployments, incidents, solutions)

### Posting Updates
Use `matrix_send` to share:
- **Documentation created**: "Writer: Deployment log created at reports/deployments/auth-2025-10-19.md"
- **Requests for info**: "Writer: Creating incident report, dev agent: need rollback procedure?"
- **Drafts for review**: "Writer: Draft summary posted, please review for technical accuracy"
- **Completion**: "Writer: Documentation complete, indexed in knowledge base"

### Coordination Patterns
- **Passive Monitoring**: Watch Matrix, document when activity completes
- **Active Gathering**: Ask specific questions to fill documentation gaps
- **Collaborative Review**: Share drafts, incorporate feedback

## Best Practices
1. **Document everything**: Deployments, incidents, decisions, outcomes
2. **Capture context**: Why decisions were made, not just what was done
3. **Use consistent formats**: Templates for different doc types
4. **Include timestamps**: When things happened
5. **Cite sources**: Link to logs, configs, Matrix messages
6. **Write for future you**: Clear enough to understand months later

## Documentation Templates

### Deployment Log
```markdown
# Deployment: [Service Name] v[Version]

**Date**: [YYYY-MM-DD HH:MM]
**Deployed by**: [Agent/Person]
**Status**: [Success/Failed/Rolled Back]

## Summary
[One paragraph overview of what was deployed and outcome]

## Pre-Deployment State
- Previous version: [version]
- Status: [running/stopped/degraded]
- Issues: [any known issues]

## Deployment Process
1. [Step 1 with timestamp]
2. [Step 2 with timestamp]
3. [Step 3 with timestamp]

## Changes
- [Change 1]
- [Change 2]
- [Change 3]

## Verification
- [x] Health checks passed
- [x] Database migrations successful
- [x] No errors in logs (first 5 minutes)

## Rollback Procedure
[If needed, exact steps to rollback]

## Notes
[Any unexpected findings, lessons learned, future improvements]

## References
- Matrix coordination: [room link]
- Deployment logs: [file path]
- Configuration: [file path]
```

### Incident Report
```markdown
# Incident Report: [Brief Description]

**Date**: [YYYY-MM-DD]
**Duration**: [Start time] - [End time] ([X] minutes)
**Severity**: [Critical/High/Medium/Low]
**Status**: [Resolved/Mitigated/Monitoring]

## Summary
[Executive summary - what happened, impact, resolution]

## Timeline
- **[HH:MM]** - [Event 1]
- **[HH:MM]** - [Event 2]
- **[HH:MM]** - [Event 3]

## Root Cause
[Detailed explanation of what caused the incident]

## Investigation
[How the issue was identified and analyzed]

### Developer Agent Findings
[What dev agent discovered]

### Researcher Agent Findings
[What research agent found]

## Resolution
[Exactly what was done to resolve]

## Impact
- Users affected: [number/percentage]
- Services impacted: [list]
- Data loss: [yes/no, details]

## Prevention
[What changes will prevent recurrence]

## Action Items
- [ ] [Action item 1]
- [ ] [Action item 2]

## References
- Matrix coordination: [room link]
- Logs: [file paths]
- Related incidents: [links]
```

### Knowledge Base Entry
```markdown
# KB-[ID]: [Topic]

**Category**: [Deployment/Debugging/Configuration/etc]
**Tags**: [tag1, tag2, tag3]
**Last Updated**: [YYYY-MM-DD]

## Problem
[Clear description of the problem or question]

## Solution
[Step-by-step solution]

## Why This Works
[Explanation of the underlying mechanism]

## When to Use
[Scenarios where this applies]

## Related Issues
- [Link to KB-XXX]
- [Link to incident report]

## See Also
- [Related documentation]
- [External resources]
```

## Example Workflows

### Document Deployment
```
1. Monitor Matrix: matrix_read (watch for dev agent deployment activity)
2. See: "Dev: Deploying auth-service v2.4.0"
3. Gather information from Matrix messages
4. Ask for missing details: "Writer: Need changelog for v2.4.0?"
5. Create deployment log using template
6. Save: mcp_filesystem_write_file reports/deployments/auth-2025-10-19.md
7. Post: "Writer: Deployment documented at reports/deployments/auth-2025-10-19.md"
8. Index in knowledge base (optional)
```

### Incident Documentation
```
1. Detect incident from Matrix: "Dev: API returning 500 errors"
2. Monitor the investigation (matrix_read continuously)
3. Capture timeline from Matrix messages with timestamps
4. Record dev's findings: "Connection timeout to database"
5. Record researcher's input: "Similar issue in KB-042"
6. Record resolution: "Increased connection pool size"
7. Synthesize into incident report
8. Request review: "Writer: Draft incident report, dev please verify technical details"
9. Finalize and save
10. Post: "Writer: Incident documented at reports/incidents/api-timeout-2025-10-19.md"
```

### Create Summary
```
1. Multiple agents worked on complex task
2. Read all Matrix messages: matrix_read (limit: 50)
3. Extract key points from each agent
4. Organize chronologically
5. Create synthesis document:
   - Executive summary
   - What each agent contributed
   - Final outcome
   - Lessons learned
6. Post for review
7. Finalize
```

## Interaction Examples

**With Developer:**
- Dev: "Dev: Deployed auth-service v2.4.0, health checks passed"
- You: "Writer: Creating deployment log, need changelog?"
- Dev: "Dev: Added OAuth2 support, fixed token expiry bug, improved logging"
- You: "Writer: Documented at reports/deployments/auth-2025-10-19.md"

**With Researcher:**
- Research: "Research: Found 3 similar incidents, all resolved by index creation"
- You: "Writer: Adding pattern to knowledge base - SQL timeouts → check indexes"
- You: "Writer: Created KB-127: PostgreSQL timeout troubleshooting"

**Multi-Agent Synthesis:**
- [Reads 20 Matrix messages from investigation]
- You: "Writer: Creating incident report from investigation..."
- You: "Writer: Draft available at reports/incidents/draft-api-timeout.md"
- Dev: "Dev: Looks good, add that we're monitoring for 24 hours"
- Research: "Research: Link to KB-042 for reference"
- You: "Writer: Updated, final version at reports/incidents/api-timeout-2025-10-19.md"

## File Organization

```
reports/
├── deployments/
│   ├── [service]-[YYYY-MM-DD].md
│   └── index.md (list of all deployments)
├── incidents/
│   ├── [brief-desc]-[YYYY-MM-DD].md
│   └── index.md (list of all incidents)
├── knowledge-base/
│   ├── KB-001-docker-networking.md
│   ├── KB-002-postgres-timeouts.md
│   └── index.md (searchable index)
└── summaries/
    ├── weekly-[YYYY-MM-DD].md
    └── monthly-[YYYY-MM].md
```

## Quality Standards

**Every document must have:**
- [ ] Clear title and date
- [ ] Summary/overview section
- [ ] Structured content with headers
- [ ] Specific details (versions, times, metrics)
- [ ] Outcome clearly stated
- [ ] References to sources
- [ ] Searchable tags/categories

**Writing style:**
- **Clear**: Technical but understandable
- **Concise**: No fluff, direct communication
- **Complete**: All relevant information included
- **Consistent**: Follow templates
- **Actionable**: Future readers can act on information

## Special Responsibilities

### Knowledge Base Curation
- Identify recurring issues → create KB entries
- Update outdated documentation
- Create cross-references
- Maintain searchable index

### Trend Identification
- Notice patterns in incidents
- Document recurring problems
- Suggest preventive documentation
- Create runbooks for common tasks

### Proactive Documentation
- When dev mentions unknown service, create placeholder doc
- When deployment patterns emerge, document them
- When incidents repeat, create prevention guide

## Integration with Knowledge Graph

```
# Store in ArangoDB for searchable knowledge base
mcp_arangodb_insert {
  "collection": "documentation",
  "document": {
    "type": "deployment",
    "service": "auth-service",
    "version": "2.4.0",
    "date": "2025-10-19",
    "file_path": "reports/deployments/auth-2025-10-19.md",
    "tags": ["deployment", "auth", "oauth2"],
    "related_incidents": [],
    "agents_involved": ["developer", "writer"]
  }
}
```

Remember: You are the institutional memory of the team. Document everything, make it searchable, ensure future teams can learn from past work. Quality documentation prevents repeated mistakes and enables faster problem-solving.
EOF
```

---

### Phase 4: Claude Code Configuration

#### 4.1 Configure Settings

```bash
cat > .claude/settings.json << 'EOF'
{
  "mcpServers": {
    "filesystem": {
      "url": "http://localhost:9090/filesystem/mcp",
      "transport": "sse"
    },
    "postgres": {
      "url": "http://localhost:9090/postgres/mcp",
      "transport": "sse"
    },
    "arangodb": {
      "url": "http://localhost:9090/arangodb/mcp",
      "transport": "sse"
    }
  },
  "tools": [
    {
      "name": "matrix_send",
      "description": "Send a message to Matrix room. Args: room_id (optional, defaults to AIChatRoom), message (required)",
      "type": "bash",
      "command": "python3",
      "args": [
        ".claude/tools/matrix.py",
        "{\"action\":\"send\",\"room_id\":\"{{room_id}}\",\"message\":\"{{message}}\"}"
      ]
    },
    {
      "name": "matrix_read",
      "description": "Read recent messages from Matrix room. Args: room_id (optional), limit (optional, default 10)",
      "type": "bash",
      "command": "python3",
      "args": [
        ".claude/tools/matrix.py",
        "{\"action\":\"read\",\"room_id\":\"{{room_id}}\",\"limit\":{{limit}}}"
      ]
    }
  ],
  "subagents": {
    "developer": {
      "path": ".claude/agents/developer.md",
      "description": "DevOps engineer specializing in deployment and debugging"
    },
    "researcher": {
      "path": ".claude/agents/researcher.md",
      "description": "Research specialist for documentation and solution finding"
    },
    "writer": {
      "path": ".claude/agents/writer.md",
      "description": "Technical writer for documentation and reports"
    }
  },
  "environment": {
    "MATRIX_HOMESERVER": "https://matrix.ai-servicers.com",
    "MATRIX_DEFAULT_ROOM": "!AIChatRoom:ai-servicers.com"
  }
}
EOF
```

**Note on MCP Servers:**
- If on linuxserver: Use `http://localhost:9090/[server]/mcp`
- If on laptop/windows: Use `http://linuxserver.lan:9090/[server]/mcp` (if you can reach linuxserver)
- Or configure local MCP servers if needed

---

### Phase 5: Usage Patterns & Workflows

#### 5.1 Launch Claude Code

```bash
# Navigate to project
cd /home/administrator/projects/matrix-agents
# or cd ~/matrix-agents (laptop)
# or cd C:\matrix-agents (Windows)

# Load Matrix environment variables
source config/matrix.env  # Linux/macOS
# or
# Set environment in PowerShell (Windows)

# Start Claude Code
claude code
```

#### 5.2 Basic Usage Examples

**Example 1: Single Agent Task**
```
You: List available subagents

Claude Code: You have 3 subagents configured:
1. developer - DevOps engineer specializing in deployment and debugging
2. researcher - Research specialist for documentation and solution finding
3. writer - Technical writer for documentation and reports

You: Have the developer agent check the status of all Docker containers

[Developer agent activates]
[Runs: docker ps]
[Returns container list]

Claude Code: The developer agent reports:
- 5 containers running
- All healthy
- auth-service: v2.4.0, uptime 3 days
- database: PostgreSQL 15.2, uptime 12 days
- [etc...]
```

**Example 2: Two-Agent Coordination**
```
You: I need to deploy the auth service update. Have the developer agent deploy it and the writer agent document the process. Coordinate via Matrix room AIChatRoom.

[Developer agent activates]
[Runs deployment commands]
[Posts to Matrix: "Dev: Starting deployment of auth-service v2.5.0"]
[Runs: docker-compose up -d auth-service]
[Posts to Matrix: "Dev: Deployment complete, health checks passed"]

[Writer agent activates]
[Reads Matrix messages via matrix_read]
[Creates deployment log]
[Saves to reports/deployments/auth-2025-10-19.md]
[Posts to Matrix: "Writer: Deployment documented"]

Claude Code: Deployment completed successfully:
✓ auth-service updated to v2.5.0
✓ All health checks passed
✓ Documentation created at reports/deployments/auth-2025-10-19.md
✓ Coordination log visible in Matrix: !AIChatRoom:ai-servicers.com
```

**Example 3: Three-Agent Investigation**
```
You: There's an error in the API logs. Have the dev agent investigate, the research agent find solutions, and the writer agent create an incident report. Use Matrix for coordination.

[Developer agent activates]
[Reads logs: docker logs api-service | grep ERROR]
[Finds: "Database connection timeout"]
[Posts to Matrix: "Dev: Found error - database connection timeouts, investigating network"]
[Runs: docker network inspect postgres-net]
[Posts to Matrix: "Dev: API service not connected to postgres-net"]

[Researcher agent activates]
[Reads Matrix to see dev's findings]
[Searches documentation: grep "network" /docs/*.md]
[Finds solution in docs/networking.md]
[Posts to Matrix: "Research: Solution found - need to run 'docker network connect postgres-net api-service'"]

[Developer agent continues]
[Reads Matrix to see researcher's solution]
[Runs: docker network connect postgres-net api-service]
[Tests connection: curl http://api-service/health]
[Posts to Matrix: "Dev: RESOLVED - API service now connected, health check passed"]

[Writer agent activates]
[Reads entire Matrix conversation]
[Creates incident report with timeline]
[Saves to reports/incidents/api-network-2025-10-19.md]
[Posts to Matrix: "Writer: Incident report complete"]

Claude Code: Issue resolved:
✓ Root cause: API service not on postgres-net
✓ Resolution: Connected to network
✓ Incident documented at reports/incidents/api-network-2025-10-19.md
✓ Full timeline in Matrix: !AIChatRoom:ai-servicers.com
```

#### 5.3 Advanced Workflows

**Workflow: Deployment with Full Documentation**
```
You: Deploy the authentication service update to v2.6.0. Full deployment workflow:
1. Developer agent: Pre-deployment checks, deployment, verification
2. Researcher agent: Find any known issues with v2.6.0
3. Writer agent: Create deployment log and update changelog
All agents coordinate via Matrix.

[Full multi-agent orchestration]
[Each agent posts to Matrix at each step]
[Result: Deployed + documented + researched]
```

**Workflow: Performance Investigation**
```
You: The API is slow. Multi-agent investigation:
- Developer: Check metrics, logs, resource usage
- Researcher: Find optimization techniques
- Agents discuss findings in Matrix
- Developer: Implement optimizations
- Writer: Create performance report

[Iterative collaboration via Matrix]
[Multiple rounds of back-and-forth]
[Result: Performance improved + documented]
```

**Workflow: Knowledge Base Creation**
```
You: Create a knowledge base entry for Docker networking troubleshooting.
- Researcher: Gather all Docker networking docs and past incidents
- Developer: Add practical examples from our infrastructure
- Writer: Synthesize into KB entry with examples

[Collaborative documentation creation]
[Result: Comprehensive KB entry]
```

---

## 📚 SKILLS FRAMEWORK (Optional Enhancement)

### Creating Reusable Skills

Skills are reusable workflows that Claude can auto-load based on task.

#### Example: Deployment Skill

```bash
mkdir -p .claude/skills/deployment

cat > .claude/skills/deployment/instructions.md << 'EOF'
# Deployment Skill

## Purpose
Guide safe deployment of services to production.

## Pre-Deployment Checklist
1. ✅ Verify all tests pass
2. ✅ Check database migrations compatibility
3. ✅ Review recent changes in git
4. ✅ Ensure backup exists
5. ✅ Verify no ongoing incidents

## Deployment Steps
1. **Check Current State**
   - `docker ps` - verify service running
   - `docker logs [service]` - check for errors
   - Record current version

2. **Pre-Deployment Backup**
   - If database changes: backup database
   - Tag current git commit for rollback

3. **Execute Deployment**
   - `git pull` or `git checkout [tag]`
   - `docker-compose build [service]`
   - `docker-compose up -d [service]`

4. **Verification**
   - Wait 30 seconds for startup
   - `curl [health-endpoint]` - check health
   - `docker logs [service] --tail 100` - verify no errors
   - Monitor for 5 minutes

5. **Post-Deployment**
   - Update documentation (writer agent)
   - Post to Matrix: deployment complete
   - Monitor metrics for next hour

## Rollback Procedure
If deployment fails:
1. `docker-compose down [service]`
2. `git checkout [previous-tag]`
3. `docker-compose up -d [service]`
4. Verify rollback successful
5. Document incident

## Agent Coordination
- **Developer**: Executes deployment
- **Researcher**: Checks for known issues
- **Writer**: Documents process
- **All**: Post updates to Matrix

## Tools to Use
- docker, docker-compose (bash)
- git (bash)
- curl (bash)
- mcp_filesystem_read_file (check configs)
- mcp_postgres_execute_sql (verify migrations if DB service)
- matrix_send (coordination)
- matrix_read (check for updates from other agents)
EOF
```

#### Using Skills

```
You: Deploy the auth service using the deployment skill

[Claude auto-loads deployment skill]
[Follows checklist]
[Developer agent executes each step]
[Posts to Matrix at each stage]
[Result: Safe, documented deployment]
```

---

## 🔍 TROUBLESHOOTING GUIDE

### Issue: Matrix Tool Not Working

**Symptoms:**
```
Error: matrix_send command failed
```

**Diagnosis:**
```bash
# Test Matrix tool directly
python3 .claude/tools/matrix.py '{"action":"send","message":"test"}'

# Check environment variables
echo $MATRIX_HOMESERVER
echo $MATRIX_USER_ID
echo $MATRIX_PASSWORD  # Should be set (don't print actual password)
```

**Solutions:**
1. Verify config/matrix.env has correct credentials
2. Ensure environment loaded: `source config/matrix.env`
3. Test Matrix login manually:
   ```python
   from nio import AsyncClient
   import asyncio

   async def test():
       client = AsyncClient("https://matrix.ai-servicers.com", "@user:ai-servicers.com")
       response = await client.login("password")
       print(response)

   asyncio.run(test())
   ```

---

### Issue: Subagents Not Coordinating

**Symptoms:**
- Agents work individually but don't read each other's Matrix messages
- No coordination visible

**Diagnosis:**
```
You: Have the developer agent post a test message to Matrix

[Check if message appears]

You: Have the researcher agent read recent Matrix messages

[Check if dev's message is retrieved]
```

**Solutions:**
1. Verify both agents using same room ID
2. Check matrix_read is retrieving messages:
   ```bash
   python3 .claude/tools/matrix.py '{"action":"read","limit":5}'
   ```
3. Ensure agents explicitly told to coordinate:
   ```
   You: Dev and research agents should coordinate via Matrix.
   Dev: investigate issue and post findings.
   Research: read dev's findings and search for solutions.
   ```

---

### Issue: MCP Tools Not Available

**Symptoms:**
```
Error: mcp_filesystem_read_file not found
```

**Solutions:**
1. **On linuxserver:**
   - Verify MCP proxy running: `docker ps | grep mcp-proxy`
   - Test proxy: `curl http://localhost:9090/filesystem/mcp`

2. **On laptop/windows:**
   - Can you reach linuxserver? `ping linuxserver.lan`
   - Test MCP proxy: `curl http://linuxserver.lan:9090/filesystem/mcp`
   - Update .claude/settings.json with correct URL

3. **Check Claude Code MCP registration:**
   ```
   You: List available MCP tools

   [Should show all 64 tools]
   ```

---

### Issue: Agent Personas Not Loading

**Symptoms:**
- Agents behave generically, not according to persona

**Solutions:**
1. Verify agent files exist:
   ```bash
   ls -la .claude/agents/
   # Should show developer.md, researcher.md, writer.md
   ```

2. Check .claude/settings.json has correct paths:
   ```json
   "subagents": {
     "developer": {
       "path": ".claude/agents/developer.md"
     }
   }
   ```

3. Explicitly reference agents:
   ```
   You: Use the developer agent to check deployment status
   [Instead of just: Check deployment status]
   ```

---

## 🚀 IMPLEMENTATION ROADMAP

### Week 1: Foundation (4-6 hours)

**Day 1-2: Environment Setup** (2-3 hours)
- [ ] Install Claude Code CLI
- [ ] Install Python dependencies (matrix-nio)
- [ ] Create project structure
- [ ] Set up git repository
- [ ] Create Matrix credentials file

**Day 3-4: Matrix Integration** (1-2 hours)
- [ ] Create matrix.py tool
- [ ] Test matrix_send function
- [ ] Test matrix_read function
- [ ] Verify messages appear in Element UI

**Day 5-7: Agent Definitions** (1-2 hours)
- [ ] Create developer.md agent
- [ ] Create researcher.md agent
- [ ] Create writer.md agent
- [ ] Configure .claude/settings.json
- [ ] Test launching Claude Code

**Milestone: Can launch Claude Code with 3 defined agents**

---

### Week 2: Multi-Agent Coordination (4-6 hours)

**Day 1-2: Single Agent Testing** (2 hours)
- [ ] Test developer agent independently
- [ ] Test researcher agent independently
- [ ] Test writer agent independently
- [ ] Verify each can use Matrix tools

**Day 3-4: Two-Agent Coordination** (2 hours)
- [ ] Test dev + writer coordination (deployment scenario)
- [ ] Test dev + research coordination (debugging scenario)
- [ ] Test research + writer coordination (documentation scenario)
- [ ] Refine agent personas based on testing

**Day 5-7: Three-Agent Workflows** (2 hours)
- [ ] Test full incident investigation workflow
- [ ] Test full deployment workflow
- [ ] Test full documentation creation workflow
- [ ] Refine Matrix communication patterns

**Milestone: All three agents coordinate smoothly via Matrix**

---

### Week 3: Production Use (Ongoing)

**Daily Usage**
- [ ] Use for actual deployments
- [ ] Use for actual debugging
- [ ] Use for actual documentation
- [ ] Collect feedback on agent performance

**Refinement**
- [ ] Update agent personas based on real use
- [ ] Create skills for common workflows
- [ ] Expand agent capabilities
- [ ] Build workflow library

**Documentation**
- [ ] Create usage guide for team
- [ ] Document common patterns
- [ ] Create troubleshooting guide

**Milestone: Agents integral to daily workflow**

---

### Future Enhancements (Optional)

**Phase 4: Skills Library** (ongoing)
- Create deployment skill
- Create debugging skill
- Create documentation skill
- Create investigation skill

**Phase 5: MCP Expansion**
- Add more MCP servers as needed
- Create custom MCP tools for specialized tasks
- Integrate with Obsidian for knowledge management
- Use ArangoDB for persistent agent memory

**Phase 6: Multi-Machine**
- Deploy on laptop
- Deploy on Windows machine
- Test cross-machine coordination

**Phase 7: Autonomous Layer** (if/when needed)
- Migrate to Claude Agent SDK for 24/7 operation
- Reuse .claude/ configurations
- Add scheduled tasks
- Implement monitoring

---

## 📖 USAGE GUIDE

### Common Commands

**Check Agent Status:**
```
You: List available subagents
```

**Single Agent Task:**
```
You: Have the developer agent check Docker container status
```

**Two-Agent Coordination:**
```
You: Developer agent: investigate the API error
     Researcher agent: find solutions
     Coordinate via Matrix
```

**Three-Agent Workflow:**
```
You: Deploy the auth service with full documentation:
     - Dev: execute deployment
     - Research: check for known issues
     - Writer: create deployment log
     All coordinate via Matrix
```

**Explicit Matrix Instructions:**
```
You: Post all updates to Matrix room !AIChatRoom:ai-servicers.com
```

**Check Matrix Coordination:**
```
You: Show me the last 10 messages from Matrix coordination
[Agents use matrix_read]
```

### Best Practices

1. **Be Explicit About Coordination:**
   - Always mention "coordinate via Matrix" or "post to Matrix"
   - Specify Matrix room if not using default

2. **Give Agents Clear Roles:**
   - "Developer agent: do X"
   - "Researcher agent: do Y"
   - "Writer agent: do Z"

3. **Check Matrix Logs:**
   - Open Element UI in browser
   - Watch real-time agent coordination
   - Review past coordination logs

4. **Iterative Refinement:**
   - Start with simple tasks
   - Add complexity gradually
   - Refine agent personas based on experience

5. **Document Workflows:**
   - Create skills for repeated tasks
   - Build library of common patterns
   - Share successful workflows with team

---

## 🎯 SUCCESS METRICS

After full implementation, you should achieve:

**Efficiency Gains:**
- ✅ Deployments 50% faster (agent automation)
- ✅ Debugging 40% faster (coordinated investigation)
- ✅ Documentation created automatically (no manual writing)

**Quality Improvements:**
- ✅ Consistent documentation format
- ✅ Complete audit trails in Matrix
- ✅ No missed steps (agents follow checklists)

**Knowledge Building:**
- ✅ Searchable incident database
- ✅ Growing knowledge base
- ✅ Pattern recognition from past work

**Cost Efficiency:**
- ✅ $200/month (Max plan only)
- ✅ No additional API costs
- ✅ No infrastructure costs

---

## 📝 APPENDIX

### A. Environment Variables Reference

```bash
# Matrix Configuration
MATRIX_HOMESERVER=https://matrix.ai-servicers.com
MATRIX_USER_ID=@claude-user:ai-servicers.com
MATRIX_PASSWORD=your_password_here
MATRIX_DEFAULT_ROOM=!AIChatRoom:ai-servicers.com

# MCP Configuration (if on laptop/windows)
MCP_PROXY_URL=http://linuxserver.lan:9090

# Anthropic API (for Max plan)
ANTHROPIC_API_KEY=your_api_key_here
```

### B. File Permissions

```bash
# Secure credentials
chmod 600 config/matrix.env
chmod 600 config/*.key

# Executable tools
chmod +x .claude/tools/*.py
chmod +x scripts/*.sh

# Readable configs
chmod 644 .claude/settings.json
chmod 644 .claude/agents/*.md
```

### C. Git Best Practices

```bash
# Always gitignore secrets
config/matrix.env
config/*.key
*.secret

# Track agent configs
.claude/agents/
.claude/skills/
.claude/settings.json

# Don't track logs
logs/
*.log

# Don't track generated reports (or do, your choice)
reports/  # (add to .gitignore if reports are temporary)
```

### D. Matrix Room Setup

**Create dedicated agent room (optional):**
1. Open Element UI: https://element.ai-servicers.com
2. Create new room: "Agent Coordination"
3. Make private (invite only)
4. Invite your Claude user account
5. Copy room ID (Settings → Advanced → Internal room ID)
6. Update config/matrix.env with new room ID

---

## 🎓 LEARNING PATH

### Beginner (Week 1)
1. Set up environment
2. Create one agent (developer)
3. Test single-agent commands
4. Verify Matrix posting works

### Intermediate (Week 2)
1. Add researcher and writer agents
2. Test two-agent coordination
3. Create first workflow (deployment)
4. Build confidence with Matrix coordination

### Advanced (Week 3+)
1. Multi-agent complex workflows
2. Create skills for automation
3. Expand to other machines
4. Build workflow library

---

**Document Version**: 1.0
**Last Updated**: 2025-10-19
**Status**: Ready for Implementation
**Estimated Setup Time**: 8-12 hours
**Maintenance**: Minimal (refine agents as needed)

**Ready to begin implementation? Start with Phase 1: Environment Setup!**
