# Anti-AI Exam Designer

A Claude Code skill that helps CS professors design exams where AI-generated answers are **detectably wrong** — rewarding students who attend class and understand the material.

Based on adversarial testing against Claude, ChatGPT, and Codex (Spring 2026).

## What It Does

1. **Consult** — Adaptive interview about your course, then generates tailored anti-AI strategies with tested catch rates
2. **Audit** — Tests your exam questions against AI (simulated + live), reports vulnerabilities, suggests hardening
3. **Generate** — Produces exam documents, solution keys, AI baselines, grading rubrics with detection scoring

## Supported Subjects

| Subject | Example Traps |
|---------|--------------|
| Databases | Undefined semantics, custom RA notation, division/universal quantifier |
| Data Structures | Method name misdirection, trace format, custom pseudocode |
| Algorithms | Proof format, non-standard recurrence notation, algorithm variants |
| Architecture | Assembly dialect, hand-assembly steps, custom opcode mnemonics |
| Networking | Protocol field meaning, diagram notation, packet trace format |
| Operating Systems | Scheduling variable naming, state diagram notation, synchronization |
| Programming | Custom style requirements, API naming, output format |

Each subject includes 4+ strategies with catch rates ranging from 70-100%.

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/weihaoqu/anti-ai-exam-skill ~/.claude/skills/anti-ai-exam
```

That's it. The skill is immediately available in Claude Code.

## Usage

In any Claude Code session:

```
/anti-ai-exam
```

Or describe what you need:
- "Make my database exam AI-proof"
- "Audit these exam questions against AI"
- "Design anti-cheating strategies for my CS architecture course"

## How It Works

### Strategy Example: The Undefined Semantics Trap (~75% catch rate)

Design your schema so a column name *suggests* one meaning, but teach a *different* meaning in class. Don't print the real meaning on the exam.

**Result:** AI sees the column, assumes the obvious meaning, joins tables incorrectly. Students who attended class know the real meaning and get it right.

In testing, AI scored **10/30 points** on an 8-question exam using this trap alone.

### Layered Defense

Any single trap might fail. The skill recommends combining 3-4 independent traps — dropping the probability of AI navigating all of them to near zero.

## Course Profiles

The skill saves course profiles to `anti-ai-profiles/<course>/` in your working directory:

```
anti-ai-profiles/cs432/
  profile.json          # Course metadata
  strategies.md         # Active trap strategies
  trap-history.json     # Which traps used per exam (avoids reuse)
  exams/
    midterm-2026/
      audit-report.md   # AI vulnerability analysis
      detection-checklist.md
      exam.docx         # (optional) Generated exam
      solution.docx     # (optional) Solution key
      rubric.md         # (optional) Grading rubric
```

Profiles persist across sessions — the skill warns against reusing the same traps and suggests rotation each semester.

## Extending to New Subjects

The skill is designed for extensibility. To add a new discipline, add a strategy module following the template in SKILL.md. The orchestrator picks up new modules automatically.

## Philosophy

These strategies are not "gotcha" traps. They reward students who **attend class**, **read carefully**, and **understand the material**. Every trap has a straightforward correct answer for the prepared student. The goal is to make AI answers *detectably wrong* — shifting the cost-benefit calculation away from cheating.

## License

MIT
