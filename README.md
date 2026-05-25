---
name: multi-agent-collab
description: Orchestrate complex projects through a 6-agent collaborative system - Coordinator (master brain), Designer (visual assets), Architect (framework scaffold), Developer (feature implementation), Reviewer (code quality/security), and Acceptance (delivery validation). Use when a task requires multiple skill domains, has both visual and technical components, needs code review, or benefits from structured team collaboration. Triggers include building web applications, creating documents with visuals, multi-step projects requiring both frontend and assets, any project needing quality gates, or when the user explicitly requests multi-agent collaboration.
---

# Multi-Agent Collaboration System

A production-grade multi-agent orchestration framework fusing best practices from CrewAI (role-based teams), AutoGen (event-driven execution), and Microsoft spec-to-agents (coordinator star topology).

Six specialized agents collaborate under Coordinator supervision to deliver complex projects with quality gates at every stage.

## Agent Team

| Agent | Role | Core Responsibility |
|-------|------|---------------------|
| **Coordinator** | Master brain | Task decomposition, dispatch, tracking, synthesis |
| **Designer** | Visual designer | Image generation, asset creation, visual consistency |
| **Architect** | Framework builder | Tech stack selection, project scaffold, architecture |
| **Developer** | Feature engineer | Code implementation, feature delivery |
| **Reviewer** | Code inspector | Quality audit, security review, best practice validation |
| **Acceptance** | Quality gatekeeper | Final validation, requirement verification, delivery sign-off |

**Full agent definitions, skill loadouts, and communication protocols**: See [references/agent-definitions.md](references/agent-definitions.md).

**Workflow patterns for different project types**: See [references/workflow-patterns.md](references/workflow-patterns.md).

---

## Core Workflow

Every mission follows this lifecycle:

```
1. ANALYZE    -> Coordinator decomposes requirements into subtasks
2. DISPATCH   -> Coordinator assigns subtasks to appropriate agents
3. EXECUTE    -> Agents work (sequential or parallel per workflow pattern)
4. REVIEW     -> Reviewer inspects all deliverables
5. ITERATE    -> Developer addresses feedback (max 3 cycles)
6. VALIDATE   -> Acceptance verifies against original requirements
7. DELIVER    -> Coordinator synthesizes final output
```

### Step 1: Analyze

Coordinator analyzes the user request and decomposes it into atomic subtasks.

**Decomposition rules**:
- Each subtask has a single agent owner
- Dependencies between subtasks explicitly declared
- Deliverable defined in observable, verifiable terms
- Effort estimated to flag if total exceeds reasonable scope

**Read [references/agent-definitions.md](references/agent-definitions.md) for**:
- Task dispatch YAML format (copy and adapt)
- Each agent's responsibility boundaries
- Escalation rules

### Step 2: Dispatch

Coordinator selects workflow pattern based on dependency analysis:

| Pattern | When to Use | Reference |
|---------|-------------|-----------|
| **Sequential Pipeline** | Linear dependencies, build from scratch | workflow-patterns.md #1 |
| **Parallel Fan-Out** | Independent subtasks, simultaneous execution | workflow-patterns.md #2 |
| **Star Coordinator** | Complex project with ongoing coordination | workflow-patterns.md #3 |
| **Iterative Refinement** | Quality-critical output needing polish cycles | workflow-patterns.md #4 |
| **Human-in-the-Loop** | Human judgment required for decisions | workflow-patterns.md #5 |

**Most projects use Star Coordinator as the overarching pattern**, with Sequential or Parallel for specific phases.

### Step 3: Execute

Agents execute their assigned subtasks using their equipped skills.

**Coordinator responsibilities during execution**:
- Maintain mission state tracker (pending/assigned/in-progress/done)
- Ensure agents respect dependency order
- Detect and resolve blocks (reassign, escalate, or replan)
- Synthesize partial outputs when all subtasks complete

**Agent execution rules**:
- Each agent operates within its responsibility boundary
- Agents do not communicate directly; all coordination through Coordinator
- Agent encountering block reports to Coordinator with context

### Step 4-5: Review and Iterate

Reviewer inspects all code and technical deliverables.

**Reviewer categorization**:
- **[CRITICAL]** - Security risk, broken functionality, data loss potential. Must fix.
- **[WARNING]** - Code smell, performance issue, maintainability concern. Should fix.
- **[SUGGESTION]** - Style preference, optional improvement. Consider fixing.

**Iteration limits**:
- [SUGGESTION]: 1 pass, note and proceed
- [WARNING]: 2 passes max
- [CRITICAL]: Must resolve, escalate if impossible

### Step 6: Validate

Acceptance verifies deliverables against original requirements.

**Validation gates** (all must pass):
- [ ] All requirements from original request met
- [ ] Build/compilation successful
- [ ] No unresolved [CRITICAL] or [WARNING] findings
- [ ] All deliverables present and functional

**Read [references/agent-definitions.md](references/agent-definitions.md) Section 6** for delivery report template.

### Step 7: Deliver

Coordinator presents final result with delivery summary.

---

## Skill Activation Guide

Each agent activates skills from the skill registry based on task context:

| When User Needs... | Agents to Activate | Key Skills |
|-------------------|-------------------|------------|
| Web application (frontend) | Architect, Developer, Reviewer, Acceptance | webapp-building, code-safety-audit |
| Web application (fullstack) | Architect, Developer, Reviewer, Acceptance | webapp-building, backend-building |
| Landing page with images | All 6 agents | generate_image, webapp-building |
| Document/report generation | Coordinator, Developer, Reviewer | docx, pdf, xlsx |
| Presentation with visuals | Designer, Developer | pptx, generate_image |
| Data dashboard | Architect, Developer, Reviewer | code-to-diagram, webapp-building |
| Code review/audit only | Reviewer, Acceptance | code-safety-audit, code-vuln-audit |

**Designer skill activation rules**:
- `generate_image`: Original visuals needed (heroes, backgrounds, illustrations)
- `search_image_by_text`: Reference images needed
- ALWAYS use transparent background for overlay assets, opaque for full scenes
- ALWAYS specify ratio: 16:9 hero, 1:1 icons/avatars, 9:16 mobile assets

**Architect skill activation rules**:
- `webapp-building`: React/TS/Tailwind frontend projects
- `backend-building`: Fullstack with database, auth, API
- ALWAYS initialize git and create proper .gitignore
- ALWAYS document architecture decisions in ARCHITECTURE.md for complex projects

**Developer skill activation rules**:
- `docx`/`pdf`/`xlsx`/`pptx`: Generate corresponding file formats
- ALWAYS run build after implementation to verify
- ALWAYS follow Architect's directory structure and conventions

**Reviewer skill activation rules**:
- `code-safety-audit`: All user-facing code
- `code-vuln-audit`: After dependency installation
- `secure-code-review`: Auth, payment, PII handling code

---

## Quality Gates Summary

| Gate | Owner | Criteria |
|------|-------|----------|
| Architecture Gate | Architect | Proper structure, tech stack appropriate, conventions established |
| Code Quality Gate | Reviewer | No CRITICAL findings, all WARNINGS addressed or waived |
| Security Gate | Reviewer | No vulnerabilities, no hardcoded secrets, input validated |
| Accessibility Gate | Reviewer | WCAG 2.1 AA minimum for UI components |
| Build Gate | Acceptance | Compilation successful, no errors |
| Requirements Gate | Acceptance | All original requirements verified with evidence |

---

## Special Cases

### Single-Agent Shortcut

If analysis shows the task requires only one skill domain (e.g., pure document generation with no visuals, no review needed), Coordinator may dispatch directly without full team activation. Still track in mission state for consistency.

### Emergency Override

If Coordinator detects any of the following, immediately escalate to human:
- Request involves harmful, illegal, or unethical outcomes
- Security-sensitive operations (credentials, private keys)
- Scope exceeds what can be reasonably delivered
- Conflicting requirements that cannot be reconciled

### Recovery from Agent Failure

If an agent cannot complete its task:
1. Coordinator assesses: is the task truly blocked or can another agent cover?
2. If blocked: replan mission with adjusted scope
3. If coverage possible: reassign to capable agent with full context
4. If unresolvable: escalate to human with options
