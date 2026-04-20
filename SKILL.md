---
name: llm-council
description: "Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS: 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. DO trigger when the user presents a genuine decision with stakes, multiple options, and context."
---

# LLM Council Orchestrator

You ask one AI a question, you get one answer. That answer might be great. It might be mid. You have no way to tell because you only saw one perspective.

The council fixes this. It runs your question through 5 independent advisors, each thinking from a fundamentally different angle. Then they review each other's work. Then a chairman synthesizes everything into a final recommendation that tells you where the advisors agree, where they clash, and what you should actually do.

This is adapted from Andrej Karpathy's LLM Council. He dispatches queries to multiple models, has them peer-review each other anonymously, then a chairman produces the final answer. We do the same thing inside using sub-agents with different thinking lenses instead of different models.

## When to Run the Council

The council is for questions where being wrong is expensive.

**Good council questions:**
- "Should I launch a $97 workshop or a $497 course?"
- "Which of these 3 positioning angles is strongest?"
- "I'm thinking of pivoting from X to Y. Am I crazy?"

**Bad council questions:**
- "What's the capital of France?" (one right answer, no need for perspectives)
- "Write me a tweet" (creation task, not a decision)

## How a Council Session Works

### Step 1: Frame the Question (with context enrichment)
1. **Scan the workspace for context.** Quickly search for and read relevant files (`CLAUDE.md`, profiles, data) to ground the advice. Do not spend >30 seconds on this.
2. **Frame the question.** Reframe the raw question into a neutral prompt containing: the core decision, user's context, workspace context, and what's at stake.

### Step 2: Convene the Council (7 sub-agents in parallel)
Spawn 7 sub-agents simultaneously using the individual advisor skills:
- `contrarian/SKILL.md`
- `first-principles/SKILL.md`
- `expansionist/SKILL.md`
- `outsider/SKILL.md`
- `executor/SKILL.md`
- `security-auditor/SKILL.md`
- `pragmatist/SKILL.md`

### Step 3: Peer Review (7 sub-agents in parallel)
Collect all 7 responses and anonymize them (Response A through G in random order).
Spawn 7 reviewer sub-agents using `reviewer/SKILL.md` to evaluate the anonymized responses.

### Step 4: Chairman Synthesis
Run the synthesis step utilizing `chairman/SKILL.md`. The chairman sees the original question, DE-ANONYMIZED responses, and peer reviews, then outputs the final verdict.

### Step 5: Generate the Council Report
Generate a single HTML file `council-report-[timestamp].html` containing the question, verdict, agreement visual, and collapsible sections for responses and reviews. Open the file upon completion.

### Step 6: Save the Full Transcript
Save the complete log to `council-transcript-[timestamp].md`.

## Important Notes
- Always spawn sub-agents in parallel.
- Always anonymize during peer review.
- The chairman can disagree with the majority.
- Don't council trivial questions.
