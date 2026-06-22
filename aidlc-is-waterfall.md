# AIDLC is Waterfall

A couple of months ago, Amazon employees visited my workplace to present the AI-Driven Development Life Cycle — AIDLC. The pitch: a structured methodology for working with AI coding agents at scale. They showed us a maturity model, walked us through the workflow, and then we spent a day and a half in a hackathon trying to apply it. Fifty engineers, mostly seniors, broken into teams.

I went in curious. I came out realising I'd just done waterfall with a chatbot.

## The methodology

AIDLC prescribes a three-phase lifecycle: Inception, Construction, and Operations. Each phase contains multiple stages. Each stage produces mandatory documentation artifacts. Between stages: phase gates requiring explicit human sign-off before the agent can proceed.

The agent's own workflow rules say things like "PREREQUISITE: Step 6 gate must be passed" and "Stage MUST NOT present 'Continue to Next Stage' option until all blocking findings are resolved." Backward movement is explicitly penalised — modifying a completed stage triggers "significant rework" cascading through all downstream artifacts.

Sequential phases. Mandatory documentation. Gates between stages. Expensive backward movement. This isn't a new paradigm. It's stage-gate methodology from the 1970s with an LLM in the loop.

## The numbers

My team chose to use AIDLC for reimplementing a 150-line Python Lambda function in Rust. Here's what the methodology produced:

- **~2,400 lines** of methodology documentation (plans, specs, design artifacts across 23 files)
- **~5,400 lines** of workflow rules and process definitions fed into the agent's context
- **~700 lines** of agent instructions (CLAUDE.md, README)
- **~700 lines** of actual Rust code (including tests)

That's a 12:1 documentation-to-code ratio. To reimplement 150 lines of Python in Rust.

Worse: the agent wrote working Rust implementations *inside* the design documents as "samples," then copy-pasted them verbatim into the actual source files. It did the same work two or three times. We were using Claude Opus 4.7, and the model was forced to compact context during session. Twice.

## What's actually wrong

**It doesn't leverage what agents are good at.** LLMs perform best with small, focused contexts and rapid iteration. There's plenty of evidence for this. When I work with an agent, I keep the main session tight — if I hit a question, I break out to a new session, iterate quickly, and feed the answer back. AIDLC does the opposite: cram everything into one enormous context and hope for the best.

**It amplifies agents' weaknesses.** Agents struggle with large contexts, lose coherence over long sessions, and hallucinate more when overwhelmed with information. AIDLC's response to this is to generate *more* documentation and *more* context. Which only makes the problem worse.

**It assumes perfect upfront reasoning.** The entire methodology depends on getting requirements, architecture, and design right before writing code. We've known since the 1980s that this assumption is flawed. You learn what you're building by building it.

**Tests come after code.** TDD has been standard practice in software engineering since the 90's. Writing the tests first provides a contract for the code to follow and forces us to state our assumptions clearly in the tests. AIDLC has completely abandoned this.

**Phase gate reviews are exhausting.** Humans should review LLM output — nobody disputes that. But if humans must review everything, the output should be dense and appropriately sized. AIDLC generates 12x more material than necessary, then demands human sign-off at every stage. Fifty senior engineers spent a day and a half on this and almost every team complained about some aspect of the workflow.

## Things people said

When I asked one person from Amazon "this feels like a very heavyweight workflow — when would I use it?", they didn't appear to understand the question. There was no concept of proportionality. This was *the* workflow.

A colleague mentioned Extreme Programming. The presenter had genuinely never heard of it. They've reinvented waterfall without knowing the history of why it was abandoned.

There appeared to be a genuine belief among the Amazon employees present that what they'd built was novel. It isn't. It's waterfall with an LLM telling me what to do instead of a PM.

During the hackathon debrief, someone from another team said "all of this context will mean we can go faster next time." This completely misses the point. What blew the context window the first time will blow it again next time. The bloat is the process, not a first-run cost.

One of my teammates said "I quite like waterfall because it forces you to gather requirements and write documentation" — as though the Agile Manifesto says anything about not doing those things.

## The maturity model fallacy

The presenters showed this maturity model:

| Level | Name | Developer Role |
|-------|------|---------------|
| L0 | Manual | You write every character |
| L1 | Assisted | Offload discrete tasks to AI |
| L2 | Semi-Autonomous | Pair with AI like a colleague |
| L3 | Autonomous Workflows | Manager/reviewer; AI codes |
| L4 | System-Centric | You're a PM — write specs, walk away |
| L5 | Dark Factory | Specs → software. Humans neither needed nor welcome |

AIDLC positions itself at L4. The implicit argument: higher levels are more mature. L5 is the destination. The presenter described L5 as "aspirational" — implying that is where we want to be.

This conflates automation with maturity. More automation is not better by default. L2 might produce better outcomes than L4 for complex work — because tight feedback loops catch errors early and human judgment stays engaged. Removing the human isn't progress if it produces worse software slower.

Real maturity is understanding how to use agents at different levels of automation, and knowing which one to choose for the given task. Sometimes L4 is right — for boilerplate, migrations, mechanical transforms. Sometimes L2 is right — for anything requiring design judgment. The mature practitioner moves fluidly between levels. They don't climb a ladder.

## The bigger picture

This entire process appears to have been designed by someone very good at prompt engineering who doesn't understand the limits of context windows. It also appears that the team behind it has entered the business of selling engineering methodologies without having read the prior art from the last 40 years. Anyone who has ever read The Phoenix Project would break into cold sweats looking at this workflow.

What's genuinely shocking is that AWS has for a long time been the model for how to do agile at scale, thanks to their Service Teams approach. The company that solved agile at large companies is now encouraging customers to abandon it for a practice that was thrown out when I was in middle school.

I'll leave readers to speculate on why a cloud provider would encourage a methodology that maximises token consumption.

## Conclusion

AIDLC is compliance theatre dressed up as a new methodology. It optimises for audit trails and documentation coverage at the expense of the thing that actually matters: working software, built efficiently, with appropriate human oversight.

If you're curious, the workflow definitions are public: [github.com/awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows). Read them and tell me that isn't waterfall.
