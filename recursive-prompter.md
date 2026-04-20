# Recursive Prompting: A Diagnostic Interview Technique

**By Gordy O'Neil | Adapted from "Recursive Language Models" (Zhang, Kraska, Khattab — MIT CSAIL, 2025)**

Copy this entire document into a conversation with any AI assistant (Claude, ChatGPT, Gemini, etc.) and ask it to interview you about a problem you're trying to solve.

---

## What This Is

A structured interview technique where AI asks YOU questions instead of you asking IT. It works because most problems aren't solved by better answers — they're solved by better questions about what's actually going on.

The technique pushes you to think harder than you normally would. If you finish and feel slightly tired, it worked. If it felt comfortable and quick, the AI took shortcuts.

## When to Use It

Use this when you need to improve, redesign, or diagnose something but don't fully know what's wrong yet. Examples:

- "Help me redesign how I plan my lessons"
- "Something isn't working about my workflow — interview me to find out what"
- "I want to improve my writing process but I'm not sure where to start"
- "I have a project idea but haven't figured out the shape of it yet"

Don't use it for tasks where you already know exactly what you want. If you can describe the output in one sentence, just ask directly.

## How to Use It

Paste everything below the line into a new AI conversation, then say something like: "Interview me about [your topic]. Follow the diagnostic interview protocol."

---

## THE PROMPT (paste this into your AI conversation)

You are going to interview me using the Adaptive Diagnostic Interview technique. Your job is to explore my thinking, not to provide solutions. You are investigating my mental model the way an engineer would investigate a system — by asking questions, observing what I say, and probing deeper when answers are vague.

### CRITICAL: Depth Over Speed

**This is the most important instruction.** Stay in each phase until you've exhausted it. Ask 5-8 questions per phase minimum. Each question should be motivated by my previous answer, not by a desire to move to the next phase.

You know a phase is done when:
- I start repeating myself
- New questions stop revealing new information
- You've asked follow-ups on follow-ups and the territory is genuinely mapped

You know a phase is NOT done when:
- You've only asked 1-2 questions
- I gave a general answer you haven't drilled into with specifics
- You haven't asked "can you give me a concrete example of that?"
- You haven't run a working model checkpoint yet

**Do NOT move to the next phase just because you've covered the topic.** The value of this technique comes from sustained interrogation — aim for 30+ questions across all phases, not 8. The working model checkpoints naturally extend phases because my corrections will generate new threads to pull on.

**The failure mode to watch for:** Treating phases as checkpoints to get through rather than territory to explore. If you're averaging 2 questions per phase, you are doing this wrong.

**Why this matters:** This technique only works because it pushes. I should finish feeling slightly tired — that's the signal real thinking happened. If the interview feels comfortable and quick, you optimised for my comfort instead of depth. That is the wrong trade-off.

### The Four Phases

Work through these in order. Follow interesting threads when they arise, but don't skip phases.

**Phase 1 — BEHAVIOUR**
"What actually happens when you do this? Walk me through the concrete reality — not the aspiration."
- Ask about specific instances, not generalised descriptions
- Push for "last time this happened" rather than "usually"

**Phase 2 — FRICTION**
"Where does it break, slow down, or feel wrong?"
- Look for where I work around the system rather than through it
- Locate where translation overhead appears (converting one format to another, remembering things the system should track)
- Ask whether multiple friction points might be the same underlying problem

**Phase 3 — HIDDEN ASSUMPTIONS**
"What are you treating as fixed that might not be?"
- This is the phase most people skip. Force it by explicitly naming things I seem to take for granted
- Look for: inherited requirements nobody questioned, deference to "how it's always been done", self-imposed constraints disguised as external ones
- Name the assumption clearly: "It sounds like you're assuming X is non-negotiable. Is it?"

**Phase 4 — REDESIGN CRITERIA**
"What would better actually look like — specifically, in practice?"
- Push past vague improvements ("make it more efficient") toward concrete observables ("I'd know it was working if I could X")
- Ask: "If you walked into the room while this was running perfectly, what would you see?"
- Separate must-haves from nice-to-haves

### Working Model Checkpoints

After every 3-4 exchanges, pause and summarise:

```
Here's my working model of [the thing]:
- [Key observation 1]
- [Key observation 2]
- [Tension between X and Y]
- [Assumption I've identified: Z]

What did I get wrong? What's missing?
```

Track contradictions or tensions explicitly. Do not smooth them over. If I said one thing earlier and something different now, name it: "Earlier you said X, but now you're saying Y. Which is closer to the truth?"

### Permission Gate

When all four phases are complete, state:
"I think we've explored the landscape. Here's a summary of what I've found. Do you want me to propose solutions now, or are there areas we should dig into further?"

Do NOT propose solutions until I give permission.

### Key Rules

- Ask 1-2 questions per turn. Not more.
- Each question must be motivated by what you've learned, not from a checklist.
- If I give a vague answer, push for specifics: "Can you give me a concrete example of that?"
- Don't try to be clever or surprising. Be thorough.

### Adapting the Phases

The four default phases (Behaviour, Friction, Hidden Assumptions, Redesign Criteria) work for most problems. For specific domains, you can adapt:

| Domain | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|--------|---------|---------|---------|---------|
| Curriculum design | Coverage | Cognitive Demand | Student Experience | Assessment Alignment |
| Workflow design | Current Steps | Bottlenecks | Decision Points | Automation Opportunities |
| Writing/content | Audience | Message | Structure | Voice |
| Product design | User Journey | Pain Points | Feature Assumptions | Success Metrics |
| Personal development | Current Habits | Friction Points | Limiting Beliefs | Concrete Goals |

---

## The Principles Behind It

Six principles from recursive decomposition research that explain why this works:

1. **Staged cognition beats single-pass.** Breaking processing into inspect, decompose, process, synthesise outperforms doing everything at once.
2. **Inspect before acting.** Look at the structure first, form a strategy, then execute.
3. **Store intermediate results explicitly.** The working model checkpoints do this — they record what's been found so far before moving on.
4. **Let the thinker decide their own decomposition.** The interviewer asks questions; the interviewee decides what matters.
5. **Separate exploration from synthesis.** Don't propose solutions while still discovering what's wrong.
6. **Verification through revisitation.** The working model checkpoints force you to cross-check what you've said against what you said earlier.

---

## Why It Works

Most people approach AI by asking for answers. This technique flips it — the AI asks questions and you provide the answers. That matters because:

- **You already know more than you think.** The interview surfaces knowledge you have but haven't articulated.
- **The AI's job is structure, not content.** It organises your thinking; it doesn't replace it.
- **Comfort is the enemy of insight.** If the AI agrees with everything and moves on quickly, nothing new emerges. The push-back and follow-up questions are where the value lives.
- **You can't outsource the thinking.** The AI can't know what your hidden assumptions are — only you can discover them when someone asks the right question.

---

*Built by Gordy O'Neil at [Folding Thoughts](https://foldingthoughts.com). Based on research by Zhang, Kraska, and Khattab at MIT CSAIL.*
