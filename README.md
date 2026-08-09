# Learning New Domain

A systematic approach for rapidly acquiring knowledge in any new field, technology, or domain.

## When to Use This Skill

Use this skill when:
- Asked to work with unfamiliar technology or framework
- Starting a project in an unknown domain
- Need to understand a new industry or business domain
- Learning a programming language or tool from scratch
- Onboarding onto a new codebase or architecture

## The Learning Path

### Phase 1: Orient (Establish the Map)

Before diving deep, build a mental model of the territory.

**Actions:**
1. **Find the canonical introduction** - Search for "X overview", "X tutorial for beginners", or "X getting started"
2. **Identify the core vocabulary** - List 10-20 key terms and their one-line definitions
3. **Understand the problem space** - What problem does this domain solve? What are its boundaries?
4. **Map the ecosystem** - Who are the main players? What are the dominant tools/frameworks?

**Questions to answer:**
- What is this domain's primary value proposition?
- What are the 3-5 most important concepts?
- What terminology keeps appearing?

### Phase 2: Establish Foundations (Build the Scaffold)

Gain enough knowledge to understand intermediate documentation.

**Actions:**
1. **Complete one authoritative tutorial** - Follow start-to-finish, not skipping sections
2. **Build a mini-project** - Apply concepts immediately: "Hello World" → small feature → real use case
3. **Learn the "golden path"** - Identify the recommended/idiomatic way to do things
4. **Study error messages** - Learn to recognize common error patterns

**Resource Priority:**
1. Official documentation (especially "Getting Started", "Tutorial", "Concepts")
2. Official examples or "sandboxes"
3. Highly-rated recent tutorials (post in last 1-2 years)
4. Source code of well-maintained open-source projects

### Phase 3: Deep Dive (Fill in the Gaps)

Fill structural gaps and build comprehensive understanding.

**Actions:**
1. **Study architecture docs** - How components interact, data flow, design patterns
2. **Read "advanced" topics** - Even if not immediately applicable, builds mental model
3. **Understand trade-offs** - Why does this approach work? What are alternatives?
4. **Learn the debugging toolkit** - What tools, logs, commands aid troubleshooting?

**Knowledge capture:**
- Document key findings in notes
- Create diagrams for complex concepts
- Build a personal FAQ from questions that arose

### Phase 4: Practical Proficiency (Achieve Autonomy)

Reach the point of self-sufficiency.

**Indicators:**
- Can implement features without constant reference to docs
- Can debug common issues independently
- Can read and understand most code in the domain
- Can evaluate third-party code for quality and fit

**Actions:**
1. **Solve real problems** - Work on actual tasks, not exercises
2. **Teach others** - Explaining consolidates understanding
3. **Contribute or review** - PRs, code reviews, or discussion forums
4. **Stay current** - Follow changelogs, release notes, emerging patterns

## Rapid Learning Techniques

### For Code/Technical Domains

1. **Read the tests** - Tests reveal expected behavior and edge cases
2. **Trace one request end-to-end** - Follow a single operation through entire system
3. **Make it break** - Intentionally cause errors to understand failure modes
4. **Compare implementations** - Study 2-3 approaches to same problem

### For Conceptual/Domain Knowledge

1. **Find the mental model/metaphor** - What is the core analogy?
2. **Trace a process end-to-end** - How does something actually happen?
3. **Interview experts** - Ask "why" not just "what"
4. **Practice retrieval** - Test yourself without looking at sources

## Learning Resources by Type

### Official Documentation

Best for: Foundational understanding, authoritative answers

- **Documentation sites** - Read "Getting Started", "Tutorial", "Concepts" sections first
- **API references** - Study method signatures, parameters, return types
- **Changelogs** - Understand evolution and breaking changes
- **Official blogs** - Deep dives on design decisions

### Video Courses

Best for: Structured learning, visual learners

- **Udemy/Coursera/edX** - Structured courses with projects
- **YouTube** - Specific topics, conference talks, tutorials
- **Platform-specific channels** - e.g., AWS re:Invent, Google I/O

### Interactive Sandboxes

Best for: Hands-on experimentation without setup

- **CodeSandbox/StackBlitz** - Frontend frameworks
- **Docker Playground** - Container concepts
- **Cloud sandboxes** - AWS, GCP, Azure free tiers
- **REPL.it** - Quick language experiments

### Practice Platforms

Best for: Skill consolidation, assessment

- **LeetCode/HackerRank** - Algorithms and data structures
- **Exercism** - Language-specific exercises with mentoring
- **Project Euler** - Mathematical/computational problems
- **Frontend Mentor** - Real-world UI challenges

### Community Resources

Best for: Real-world patterns, troubleshooting

- **Stack Overflow** - Problem solving, anti-patterns to avoid
- **Reddit communities** - r/learnprogramming, r/programming, domain-specific subs
- **Discord/Slack communities** - Real-time help, networking
- **GitHub discussions** - Library-specific questions

## Search Strategy by Resource Type

| Learning Goal | Search Pattern | Example |
|--------------|----------------|---------|
| Quick overview | "X overview" OR "X explained" | "Kubernetes overview" |
| Getting started | "X getting started" OR "X tutorial" | "React getting started" |
| Best practices | "X best practices 2024" | "Python best practices 2024" |
| Architecture | "X architecture" OR "X design patterns" | "Microservices architecture" |
| Comparison | "X vs Y" OR "X alternatives" | "React vs Vue" |
| Troubleshooting | "X error message" OR "X not working" | "npm ERR code ELIFECYCLE" |

## Common Pitfalls

| Pitfall | Avoidance |
|---------|-----------|
| Tutorial paralysis | Limit tutorial time; move to building after 1-2 |
| Premature optimization | Learn idiomatic patterns first, optimize later |
| Ignoring errors | Treat every error as a learning opportunity |
| Passive reading | Always code along, then extend |
| Isolation | Engage community (forums, Discord, GitHub) |

## Skill Output

When learning is complete, document:
1. **Domain summary** - 1 paragraph overview
2. **Key concepts** - The 5-10 essential ideas
3. **Mental model** - The core analogy or framework
4. **Next steps** - What to learn next / areas to deepen
5. **Resources** - Best materials for continued learning

---

## About This Skill

This skill is designed for AI assistants (like Claude Code) to help users learn any new domain systematically. It provides a 4-phase approach from orientation to practical proficiency.

### For AI Assistants

To use this skill with Claude Code, add it to your skills directory:

```bash
# Clone this repo to your skills directory
git clone https://github.com/ZBIGBEAR/learning-new-domain.git ~/.claude/skills/learning-new-domain
```

Then invoke it with `/learning-new-domain` or use the Skill tool.
