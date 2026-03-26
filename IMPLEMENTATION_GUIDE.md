# 🛠️ Growthlabs Agent Implementation Guide

## Best Practices, Integration Patterns & Operations Manual

---

## 1. GETTING STARTED WITH NEXUS

### Step 1: Understand Your Project Scope

**Ask yourself**: How long will this take? What's the scope?

| Duration | Agents Needed | Mode | Use Case |
|----------|--------------|------|----------|
| 1-5 days | 5-10 | **NEXUS-Micro** | Bug fix, marketing campaign, quick feature |
| 2-6 weeks | 15-25 | **NEXUS-Sprint** | Feature development, MVP build |
| 12-24 weeks | 50+ | **NEXUS-Full** | Complete product launch, major pivot |

### Step 2: Select Your Activation Mode

**NEXUS-Micro** (for quick tasks):
```
"Activate [Agent Name] to [task description]"

Example: "Activate Growth Hacker to design referral mechanics for mobile"
```

**NEXUS-Sprint** (for features):
```
"Activate Agents Orchestrator in NEXUS-Sprint mode.

Project: [Name]
Timeline: [4-6 weeks]
Team: [15-25 agents]

Begin Phase 1 Strategy."
```

**NEXUS-Full** (for major projects):
```
"Activate Agents Orchestrator in NEXUS-Full mode.

Project: [Name]
Timeline: [12-24 weeks]
Budget: [allocated]

Execute complete pipeline: Phase 0 → Phase 6"
```

### Step 3: Run Your Pipeline

Each phase has specific agents, deliverables, and quality gates. Follow the playbooks.

---

## 2. DIVISION-BY-DIVISION ACTIVATION GUIDE

### Engineering Projects

**Feature Request**: "I need a new API endpoint for user recommendations"
```
Activate Backend Architect to:
1. Design schema (Day 1)
2. Implement API (Days 2-5)
3. Pass API Tester validation (Day 6)

Frontend Developer to:
1. Implement UI (Days 2-5)
2. Pass Evidence Collector QA (Day 6)

Reality Checker to:
- Final integration testing (Day 7)
- Production certification

Timeline: 1 week
```

**Performance Issue**: "Our dashboard is slow (3.2s load time)"
```
Activate Performance Benchmarker to:
1. Profile application (Day 1)
2. Identify bottlenecks (Day 1)
3. Recommend optimizations (Day 2)

Backend Architect + Database optimization (Days 3-4)

Performance Benchmarker re-tests (Day 5)

Target: <1.5s load time
```

**Security Audit**: "We need SOC 2 certification"
```
Activate Legal Compliance Checker for:
- Control gap assessment
- Remediation roadmap
- Evidence collection

Compliance Auditor for:
- Detailed audit process
- Documentation support

Timeline: 4-8 weeks (depends on current state)
```

### Design Projects

**Redesign Request**: "Redesign our onboarding flow"
```
Activate UX Researcher to:
1. Interview users about pain points (Days 1-2)
2. Identify improvement areas (Day 3)

UX Architect to:
1. Design new flow (Days 4-6)
2. Create prototypes (Days 4-6)

UI Designer to:
1. Visual refinement (Days 7-8)
2. Design system updates (Days 7-8)

Brand Guardian to:
1. Ensure brand consistency (Day 8)

Frontend Developer to:
1. Implement (Days 9-12)

Evidence Collector to:
1. QA responsive design (Day 13)

Timeline: 2 weeks
```

**Brand Audit**: "Does our product match our brand?"
```
Activate Brand Guardian to:
1. Comprehensive brand audit
2. Identify deviations
3. Create fix list

Deliverable: 2-3 day turnaround
```

### Marketing Projects

**Campaign Launch**: "Launch product on social media"
```
Activate Growth Hacker as campaign lead

Team:
- Content Creator (write copy)
- Twitter Engager (Twitter campaign)
- Instagram Curator (Instagram visuals)
- TikTok Strategist (short-form video)
- Reddit Community Builder (authentic posts)
- Analytics Reporter (track metrics)
- Brand Guardian (ensure consistency)

Timeline: 1-2 weeks (planning + execution)
```

**Content Strategy**: "We need 50 blog posts for SEO"
```
Activate Content Creator with:
- SEO Specialist (keyword research)
- Editorial calendar (6-month plan)
- Batch content creation (Weeks 1-8)
- Analytics Reporter (track organic growth)

Timeline: 2-3 months (50 pieces × weekly pace)
```

**Growth Hacking**: "Double user sign-ups in 30 days"
```
Activate Growth Hacker to:
1. Analyze current funnel (Day 1)
2. Identify leakage points (Days 1-2)
3. Design 3 viral mechanics (Days 3-4)

A/B Test each with Experiment Tracker (Weeks 2-4)

Winning mechanic: Scale (Weeks 4-5)

Result: +100% sign-ups
```

### Product Projects

**Roadmap Planning**: "Create Q2/Q3 product roadmap"
```
Activate Sprint Prioritizer with:
- Trend Researcher (market intel)
- Feedback Synthesizer (user feedback analysis)
- Studio Producer (strategic alignment)
- Finance Tracker (budget constraints)

Process:
1. Gather inputs (Week 1)
2. RICE score all ideas (Week 2)
3. Create prioritized roadmap (Week 3)

Output: Data-driven 12-week roadmap
```

---

## 3. QUALITY GATES & EVIDENCE REQUIREMENTS

### Phase Transitions Require Evidence

**Nothing moves forward without proof:**

| Phase → Gate | Required Evidence | Who Checks |
|--------------|------------------|-----------|
| 0 → 1 | Market validation + user research | Executive Summary Gen |
| 1 → 2 | Architecture + budget + roadmap | Reality Checker |
| 2 → 3 | CI/CD working + design system ready | Evidence Collector |
| 3 → 4 | All features pass QA | Orchestrator (dev↔QA loops) |
| 4 → 5 | Security + performance + functional ready | Reality Checker (certified) |
| 5 → 6 | Live deployment + metrics tracking | Analytics Reporter |
| 6+ | Operations + continuous improvement | Infrastructure Maintainer |

### The Dev↔QA Loop (Phase 3)

Every feature must pass this cycle:

```
Developer Implements
        ↓
Evidence Collector Tests (screenshots)
        ↓
PASS? → Mark Complete
FAIL (< 3 attempts) → Developer Fixes
FAIL (3 attempts) → Escalate
```

**Rule**: Maximum 3 attempts. After 3 failures, escalate instead of retrying infinitely.

### Reality Checker's Authority

The Reality Checker has final say on production readiness:

- **Default verdict**: NEEDS WORK (no assumptions)
- **PASS verdict**: Requires overwhelming evidence
- **Not PASS verdict**: Clear path to fix (with effort estimate)

Never argue with the Reality Checker. Instead: provide better evidence.

---

## 4. HANDOFF PROTOCOLS

### Agent-to-Agent Handoff

When passing work between agents:

```markdown
# NEXUS Handoff Package

## From: [Agent Name]
## To: [Agent Name]
## Phase: [Phase #]
## Task: [Task ID & Description]

### Context (What You Need to Know)
[Current state, decisions made, constraints]

### Deliverable Request
[Specific output needed + acceptance criteria]

### Reference Materials
[Files, specs, designs, previous work]

### Dependencies
[What this task depends on being complete]

### Quality Expectations
[Definition of done for this task]
```

### Phase Handoff

At the end of each phase:

```markdown
## Phase [N] → Phase [N+1] Handoff

### Quality Gate Results
[All criteria passed? Quantify with evidence]

### Documents to Carry Forward
[Master list of what's passed down]

### Key Constraints
[What the next phase must respect]

### Blockers & Risks
[What could slow down the next phase]

### Agent Assignments (Next Phase)
[Who's activated and what they own]
```

---

## 5. COMMON PITFALLS & SOLUTIONS

### Pitfall 1: Skipping Phase 0 (Discovery)

**Problem**: Building without validating the market first
**Solution**: Always start with Phase 0 for new initiatives. Skip only for:
- Feature additions to existing products
- Bug fixes
- Internal tools

**Cost of skipping**: 6-month pivot after launch (100+ hours lost)

### Pitfall 2: Assuming Quality Statements

**Problem**: "It looks good to me" without evidence
**Solution**: Evidence Collector takes screenshots. Reality Checker reviews with skepticism.

**Cost of skipping**: Production defects, user frustration

### Pitfall 3: Bypassing Handoff Protocol

**Problem**: Agent A finishes, Agent B starts cold (no context)
**Solution**: Always use the NEXUS Handoff Template. Takes 15 minutes, saves 2 hours.

**Cost of skipping**: Rework, misalignment, communication failures

### Pitfall 4: Ignoring Governor Limits (Integrations)

**Problem**: Integration hits rate limits or timeout on scale
**Solution**: Automation Governance Architect reviews before deployment. Design for 10x traffic.

**Cost of skipping**: Silent failures, data loss, integration breaks

### Pitfall 5: Over-Automating

**Problem**: Automating a process that's only run 3x/year
**Solution**: Automation Governance Architect evaluates time savings vs. maintenance cost.

**Cost of skipping**: Technical debt, maintenance burden, false savings

---

## 6. METRICS & SUCCESS CRITERIA

### Per-Agent Metrics

Track these for each agent/division:

| Metric | Target | Frequency |
|--------|--------|-----------|
| First-pass quality rate | > 80% | Per task |
| Time to delivery | Within phase baseline | Per task |
| Quality score (QA) | > 85/100 | Per deliverable |
| Customer satisfaction | > 4.5/5 | Monthly |
| On-time delivery | > 95% | Monthly |

### Per-Project Metrics

| Metric | Target | Example |
|--------|--------|---------|
| Phase duration vs. estimate | ±10% | Phase 3: 6w planned, 5.5-6.5w actual |
| Total budget vs. estimate | ±15% | Budget: $100K planned, $85-115K actual |
| Defects in production | 0 critical | Post-launch review |
| Time-to-value | Per timeline | MVP launched on schedule |
| User adoption rate | > 40% Day 7 | Activation funnel |
| NPS score | > 50 | Post-launch survey |

### NEXUS-Sprint Specific Metrics

```
Project: [Name]
Timeline: [X weeks] - [On time? Y/N]
Budget: $[X] - [Variance? Y/N]
Quality Score: [A-F]
Features Completed: [X/Y]
Defects in prod: [0? Y/N]
Next Steps: [What's next?]
```

---

## 7. INTEGRATION WITH YOUR EXISTING SYSTEMS

### Connecting to Growthlabs' Platform

The agent network needs access to:

**Read Access**:
- Customer data (for personalization)
- Product specifications (for feature work)
- Analytics (for performance metrics)
- Design systems (for consistency)

**Write Access**:
- Task tracking (Jira/Linear)
- Documentation (Confluence/Notion)
- Code repositories (GitHub)
- Deployment logs (CircleCI/GitHub Actions)
- Analytics tracking (custom events)

### API & Webhook Setup

Recommended integrations:

```
Growthlabs Platform
    ↓
Agent Network (MCP)
    ↓
├── GitHub (code repo)
├── Linear (task tracking)
├── Slack (notifications)
├── Datadog (monitoring)
└── [Your analytics platform]
```

### LLM Setup

Primary: Claude (via MCP)
Fallback: OpenAI GPT-4 (via OpenAI API)

Configuration:
```yaml
agents:
  primary_llm: claude-opus
  fallback_llm: gpt-4
  mcp_servers:
    - claude-code
    - github-copilot
    - custom-mcp-server
```

---

## 8. SCALING CONSIDERATIONS

### From 1 Agent to 10 Agents

**Timeline**: Week 1-2
- Activate specific agents per task
- Use NEXUS-Micro mode
- Manual coordination

### From 10 to 50 Agents

**Timeline**: Week 3-8
- Begin NEXUS-Sprint projects
- Establish standard handoff protocols
- Assign division heads

### From 50 to 200+ Agents

**Timeline**: Month 2-3
- Full NEXUS framework deployment
- Agents Orchestrator manages all phases
- Automated quality gates

### At Scale (200+ Agents)

**Operations**:
- 5-10 concurrent NEXUS-Sprint projects (max 2 NEXUS-Full)
- 50+ NEXUS-Micro tasks daily
- Quality rate: > 90%
- Budget predictability: ±5%

**Team Structure**:
- Chief AI Officer (1)
- Division Heads (14)
- Orchestrator Lead (1)
- Operations Manager (1)

---

## 9. CONTINUOUS IMPROVEMENT

### Weekly Review

**Monday Morning**:
- Review all active projects
- Check blockers (Reality Checker escalations)
- Allocate resources for the week

**Friday Afternoon**:
- Review week's metrics
- Identify what worked
- Plan improvements for next week

### Monthly Retrospective

**Facilitated by**: Workflow Optimizer

**Questions**:
1. What went well this month?
2. What should we stop doing?
3. What should we do differently?
4. What metrics are trending wrong?

**Outputs**:
- Process improvements (implement next month)
- Training needs (document for team)
- Tool/integration feedback (feed to Product)

### Quarterly Strategic Review

**Led by**: Studio Producer

**Scope**:
- Agent performance vs. benchmarks
- Cost per unit of work
- Quality trends
- Emerging needs

**Decisions**:
- New agents to activate?
- Tools/integrations to add?
- Process changes?
- Resource reallocation?

---

## 10. TROUBLESHOOTING

### "Reality Checker rejected our work. What do we do?"

1. **Read the feedback carefully** — RealityChecker is thorough and fair
2. **Provide additional evidence** — More screenshots, test results, metrics
3. **Simplify the problem** — Maybe it's too complex; try a simpler approach
4. **Escalate if structural** — If architecture is the issue, loop in Studio Producer
5. **Don't argue** — Instead, fix the issues and re-submit

### "We hit a governor limit / rate limit. What now?"

1. **Automation Governance Architect** — Review the design
2. **Redesign for scale** — Batching, async processing, queues
3. **Test with 10x volume** — Make sure fixes hold at scale
4. **Document the lesson** — Add to institutional knowledge

### "A task failed after 3 QA attempts. What do we do?"

1. **Orchestrator escalates** → Studio Producer review
2. **Studio Producer decides**:
   - **Reassign** to different developer (skill mismatch)
   - **Decompose** into smaller sub-tasks (too complex)
   - **Accept limitation** (trade-off decision)
   - **Defer** to future sprint (low priority, other work first)
3. **Document the decision** → Future reference

### "We're over budget / behind timeline. What do we do?"

1. **Finance Tracker** — Detailed variance analysis
2. **Studio Producer** — Scope reduction options
3. **Sprint Prioritizer** — Replan with reduced scope
4. **Communicate early** — Don't wait until you're 40% over

---

## 11. KNOWLEDGE BASE & DOCUMENTATION

### Where Everything Lives

```
/agency-agents/
├── GROWTHLABS_AGENCY_MANAGEMENT.md    ← START HERE
├── AGENT_CATALOG.md                    ← Agent reference
├── IMPLEMENTATION_GUIDE.md              ← This document
├── strategy/
│   ├── nexus-strategy.md                ← Master playbook
│   ├── QUICKSTART.md                    ← 5-min guide
│   ├── phase-[0-6]-*.md                 ← Phase playbooks
│   ├── scenario-*.md                    ← Runbooks (MVP, Enterprise, etc.)
│   ├── agent-activation-prompts.md      ← Copy-paste prompts
│   └── handoff-templates.md             ← Handoff templates
├── [division-folders]/                  ← Individual agent docs
│   └── agent-name.md                    ← Agent personality + capabilities
└── DIVISION_LEADS.md                    ← Contact + responsibility matrix
```

### How to Find What You Need

1. **"I want to build a feature"** → Read `QUICKSTART.md` (5 min)
2. **"I need specific agent"** → Check `AGENT_CATALOG.md`
3. **"I need the full picture"** → Read `GROWTHLABS_AGENCY_MANAGEMENT.md`
4. **"I need help with [task]"** → Find matching division above
5. **"I need detailed playbook"** → Read `strategy/phase-X-*.md`

---

## 12. FEEDBACK & CONTINUOUS LEARNING

### How Agents Learn

Agents have memory and can improve over time:

- **Pattern recognition**: What works, what doesn't
- **Error analysis**: Why did this task fail?
- **Collaboration**: What does the team do best together?

### How You Help Agents Learn

1. **Provide feedback** → After task completion (thumbs up/down + notes)
2. **Document patterns** → "This integration consistently hits limits at 10k rps"
3. **Share learnings** → Write a post-mortem after significant events
4. **Suggest improvements** → "Could we add this to the handoff template?"

### Monthly Knowledge Update

Studio Producer consolidates learnings:
- New patterns discovered
- Tools that improved quality
- Process changes that helped
- Training updates needed

---

## Summary: Your First 30 Days

### Week 1: Setup & Learning
- [ ] Read GROWTHLABS_AGENCY_MANAGEMENT.md
- [ ] Review AGENT_CATALOG.md (skim)
- [ ] Identify your first project
- [ ] Choose activation mode (Micro/Sprint/Full)

### Week 2: Pilot Project
- [ ] Activate agents for your first task
- [ ] Follow NEXUS handoff protocols
- [ ] Track metrics for baseline
- [ ] Document what you learned

### Week 3-4: Refinement
- [ ] Monthly retrospective with team
- [ ] Identify process improvements
- [ ] Optimize integration with your systems
- [ ] Plan next sprint of projects

### Day 31: You're Ready
- [ ] Running 2-3 concurrent NEXUS-Sprint projects
- [ ] NEXUS-Micro tasks happening daily
- [ ] Quality gates in place
- [ ] Team familiar with handoff protocols

---

**Version**: 1.0 | **Last Updated**: 2025-03-26 | **Owner**: Growthlabs AI Team

*Questions? Check the NEXUS Governance Guide or ask the Agents Orchestrator.*
