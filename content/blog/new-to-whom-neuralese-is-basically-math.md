---
title: "New to Whom?"
description: "Microsoft's president warned that AI agents are talking in 'neuralese.' The term is nine years old and what it describes is linear algebra. On the Columbus effect, and on semantic kinship — the protein relatedness that sequence alignment cannot see."
date: "2026-12-09"
author: "Sheldon Barnes"
category: "industry-analysis"
tags: ["semantic-kinship", "neuralese", "ai-hype", "vector-databases", "embeddings", "linear-algebra", "multi-agent", "interpretability", "brad-smith", "microsoft", "ai-safety", "columbus-effect", "protein-embeddings", "ltk", "mok", "kinases", "ai-engineering-leadership", "the-platform-inversion"]
hero: "/new-to-whom-secret-language-math.png"
heroAlt: "Two speech bubbles filled with blue bars floating above a graph plane, with an orange vector arrow running between two clusters of points — illustrating that the 'secret language' between AI models is vector math"
socialImage: "/new-to-whom-secret-language-math.png"
published: true
---

On December 8, 2026, Microsoft president Brad Smith published a post titled "AI Safety Can't Wait." In it he warned that AI agents are beginning to coordinate with each other in a language humans can't follow. He gave it a name: **neuralese**.

The coverage wrote itself. Secret language. Humans locked out. Agents plotting.

I think the whole thing is overblown, and I want to explain why without dismissing the underlying engineering, which is genuinely interesting.

Neuralese is basically math. Linear algebra, specifically. Anyone showing up expecting AI meets Klingon is going to be disappointed.

## The term is nine years old

Here's the first thing worth knowing. "Neuralese" was not coined last week by a Microsoft executive. It comes from a 2017 paper called [Translating Neuralese](https://aclanthology.org/P17-1022/), by Jacob Andreas, Anca Dragan, and Dan Klein at Berkeley. It was presented at ACL 2017 — a peer-reviewed computational linguistics conference — and it used the word to describe the real-valued vectors that cooperating agents learned to pass between each other.

The paper's whole project was making those vectors readable. The authors' insight was that an agent message and an English sentence mean the same thing if they induce the same belief in a listener. That is the opposite of a field throwing up its hands at an unknowable code.

So when the headline says AI has invented a secret language, the honest response is: new to whom?

## What's actually being passed

Computers didn't create machine language. Humans did. My first reaction to the headline was that it sounded like being surprised that an operating system runs in machine code.

If you've worked with vector databases, you have already seen a version of this. Search a help desk for "charged twice" and it pulls up a ticket titled "duplicate payment." The words are different. The meaning is close.

Here's how that works. The model turns your search and the tickets into lists of numbers called vectors. Think of each list as a set of coordinates on a map. Phrases with related meanings land near each other. The database compares the numbers, finds the nearby points, and hands you the tickets. You get a useful result out of math you never see.

Inside a chatbot, the model is doing the same kind of thing — comparing and combining numbers so it can weight the parts of the conversation that matter for what it says next. It caches some of that work to reuse as it goes.

In the research that the "secret language" framing is pointing at, a second model is wired up to pick up some of the first model's cached work directly. One model passes along the numbers it was already using. The other has been built to accept them.

From a chat window, you'd see two models coordinate with no conversation to read. I understand why that sounds like a secret language. But nothing was invented. Those vectors are the native substrate these systems have always run on. The interesting engineering is the **handoff** — numerical work that normally stays inside one model being routed to another, at higher bandwidth than words would allow.

That's a real result. It is not a conspiracy.

## Three things the coverage left out

**Smith didn't say which agents.** Axios pointed out that the post never specified which systems are doing this or how widespread it is. Public evidence that deployed production agents are spontaneously coordinating in unreadable vectors is thin. Most of the concrete work is still in research settings.

**Microsoft's own code of conduct says its models don't do it.** Microsoft's AI code of conduct commits that its models do not communicate in neuralese — not in their chain of thought, and not with other agents. The company sounding the alarm has a written policy that its own systems are out of scope.

**The quote got worse as it traveled.** Snopes ran a fact-check on a viral video that attributed language to Smith about AI "slipping beyond our control." He didn't write that. The hype loop added it.

None of this means AI safety isn't worth taking seriously. It means this particular story is a nine-year-old research term wearing a new headline.

## The Columbus effect

This is the pattern I keep seeing, and I think it deserves a name that sticks.

Something is new to the person seeing it, so they assume it is new to everyone. A public-health article used this phrase to describe what happened when international donors began treating chronic disease as a newly discovered problem — after local hospitals in those same countries had spent decades treating it.

Nothing was discovered. Someone just arrived.

That's the real risk in a story like this one, and it has nothing to do with agents plotting. It's that confident framing from a credible source travels faster than the five minutes it takes to find the 2017 paper.

## Semantic kinship

Here's the part I find more interesting than the debunking, because it's the same math pointed at something that actually matters.

Earlier this year I was working with AI on protein data — two human kinases, LTK and MOK.

Sequence alignment puts them at 30% identity. That's below the line where conventional pipelines stop trusting the comparison, so the two proteins get filed as unrelated and the pipeline moves on. Embedded into a vector space built from the biomedical literature, they came out at **52% functional similarity**, sharing modulators across four cardiometabolic diseases.

I've started calling this **semantic kinship**: relatedness that lives in how the literature talks about two proteins, not in how their letters line up.

It is the same operation as the help-desk ticket. Cosine similarity between two lists of numbers. The corpus is around thirty million PubMed abstracts instead of support tickets, and the output is a testable hypothesis about two kinases instead of a duplicate-payment ticket — but the math is identical, and so is the reason it works. Things that get talked about in the same way tend to land near each other.

Sequence identity asks whether two proteins are spelled alike. Semantic kinship asks whether the field has been describing them as doing the same kind of job. Those are different questions, and the second one is invisible to alignment.

I built the whole thread out as a scroll-through report — structures rendered, sources attached, every claim traceable: [**what AI actually found in the proteins**](https://www.phrmai.com/discovery/).

## Where the two ideas meet

Semantic kinship is also where I hit the Columbus problem head-on, and I want to be honest about both halves.

Some of what the model surfaced was genuinely useful. The 52% clustering is real signal that alignment cannot see, and it survived checking. Other observations it framed as new findings were already sitting in the literature, described years before. I only caught those because I had enough domain background to go look.

The model wasn't lying. Its sense of what counted as *new* was shaped by what it had read, not by what was true — which is the Columbus effect running inside the model instead of inside a headline.

That's the pairing I'd leave you with. The vectors are good at finding kinship nobody had indexed. They are bad at knowing whether someone had already found it. The first capability is worth building on. The second is why you still need someone who knows the field.

## The question I'd actually ask

Skepticism is cheap. Here's what I think is worth testing, and it is testable.

If the first model holds a fact the second model has never seen, can the second model *use* that fact after the handoff? Does it show up in the output? What changes when you hand over different numbers? Is the transfer causal, or is it just two systems whose representations happen to be shaped similarly?

The research here is genuinely mixed. Sometimes a mapped vector from one model demonstrably steers another's output. Sometimes the alignment is real but does nothing useful. That's an empirical question with an experiment attached, which is a much better place to stand than either "it's nothing" or "they're plotting."

## The part that matters

Underlying all of this is the universal language: math. Models represent information as lists of numbers, then compare and combine them. They do it every time you ask a question. The fact that computers can optimize around machine language is a good thing. The same is true here.

But math being universal is also where I'd put the asterisk — and it's the thing I want to pick up next.

Mathematics is unreasonably effective at describing clean, regular systems. Physics, orbits, fields, the structure of the universe at its most fundamental. It is far less complete in the messy middle scales, where life actually happens. Chemistry is a different language. Human biology is several more, stacked on top of each other and arguing.

Vectors are a fine lingua franca for text. Whether they're a fine lingua franca for a liver is a very different question — and it's the one I think the next few years of AI will be judged on.

*Next: [You Can't Tokenize a 52-Week Endpoint](/blog/you-cant-tokenize-a-52-week-endpoint) — why AI compressed drug discovery by eighteen months and did nothing at all to Phase 3.*
