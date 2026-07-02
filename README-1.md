# Task 1: Writing Better Prompts

**Domain:** Prompt Engineering
**Objective:** Learn the basics of prompt engineering by experimenting with clarity, specificity, and tone. Three vague/ineffective prompts are rewritten into improved versions, and the outputs are compared to understand how prompt design affects LLM behavior.

---

## Table of Contents
1. [Introduction](#introduction)
2. [Example 1: Explaining a Concept](#example-1-explaining-a-concept)
3. [Example 2: Creative Writing](#example-2-creative-writing)
4. [Example 3: Practical Advice](#example-3-practical-advice)
5. [Comparative Analysis](#comparative-analysis)
6. [Key Learnings](#key-learnings)

---

## Introduction

A **vague prompt** gives the model no constraints, so it has to guess the audience, format, length, and tone — usually defaulting to a generic, "safe" answer. A **well-engineered prompt** removes that guesswork by specifying:

- **Clarity** – exactly what task the model should perform
- **Specificity** – audience, length, format, scope
- **Tone** – the voice/style the output should be written in

Below are three vague prompts, each rewritten into a stronger version, with actual LLM outputs for both so the difference is visible rather than theoretical.

---

## Example 1: Explaining a Concept

### ❌ Vague Prompt
```
Explain how the internet works.
```

**Output:**
> The internet is a global network of interconnected computers that communicate using standardized protocols. When you access a website, your device sends a request through your Internet Service Provider (ISP), which routes it through a series of routers and switches across physical infrastructure such as fiber-optic cables and satellites. Data is broken into small packets, each following the Internet Protocol (IP), and reassembled at the destination. Domain Name System (DNS) servers translate human-readable domain names into IP addresses. Once the request reaches the destination server, the server processes it and sends the requested data back through the same packet-based system, allowing your browser to display the webpage.

**Problems with this output:**
- Heavy technical jargon (protocols, packets, DNS, IP) with no audience in mind
- Long, dense paragraph that's hard to skim
- No indication of who this explanation is meant for or how long it should be
- Reads like a textbook definition rather than a tailored explanation

### ✅ Improved Prompt
```
Explain how the internet works in 3 simple bullet points for a
10-year-old who has never heard the word "network" before.
```

**Output:**
> - **Your computer sends a message.** When you open a website, your device asks to "talk" to another computer far away, kind of like mailing a letter with an address on it.
> - **The message travels through cables and wires.** It hops between many machines called routers — think of them as mail sorting stations — until it reaches the right computer.
> - **That computer sends the website back to you.** It's like getting a reply letter, except it happens in a split second so the page just appears on your screen.

**Why it's better:**
- Matches the age and background knowledge of the intended reader (no prior term "network" assumed)
- Bullet format is scannable and easy to remember
- Uses a relatable analogy (mail/letters) instead of technical jargon
- Length is tightly controlled, avoiding information overload

---

## Example 2: Creative Writing

### ❌ Vague Prompt
```
Write about a dog.
```

**Output:**
> Dogs are loyal companions that have been by humans' side for thousands of years. They come in many breeds, sizes, and personalities, from tiny chihuahuas to large great danes. Dogs are known for their loyalty, playfulness, and ability to form strong bonds with their owners. They require regular exercise, proper nutrition, and companionship to thrive. Many people consider dogs to be a part of the family.

**Problems with this output:**
- The model defaulted to an informational paragraph, not a story
- No character, plot, setting, or emotional arc
- No sense of length or genre — could have been a poem, story, or essay

### ✅ Improved Prompt
```
Write a 100-word short story about a loyal dog who saves its owner
during a house fire. Use a warm, emotional tone.
```

**Output:**
> Rex woke to the smell of smoke curling under the bedroom door. He barked once, twice — no response. Racing to the bed, he tugged at the blanket until Mia stirred, coughing, confused. He barked again, louder, pulling her sleeve toward the hallway now glowing orange at its edges. She grabbed her phone and followed him, stumbling through smoke that stung her eyes. Outside, gasping in the cold night air, Mia collapsed to her knees and wrapped her arms around him. "You saved me," she whispered into his fur. Rex just leaned into her, tail wagging weakly, exhausted — but home was safe.

**Why it's better:**
- Delivers an actual narrative with tension, action, and resolution
- Hits the requested word count and emotional register
- Specific format (short story) removed all ambiguity about output type

---

## Example 3: Practical Advice

### ❌ Vague Prompt
```
Give me tips for interviews.
```

**Output:**
> 1. Research the company beforehand.
> 2. Practice common interview questions.
> 3. Dress appropriately.
> 4. Arrive on time.
> 5. Ask questions at the end.
> 6. Follow up with a thank-you note.
> 7. Be confident and stay calm.

**Problems with this output:**
- Extremely generic — could apply to any job, any candidate, any industry
- No depth or reasoning behind each tip
- Doesn't say *why* these tips matter or how to execute them

### ✅ Improved Prompt
```
List 5 actionable tips for a software engineering candidate preparing
for a technical interview at a startup. Format as a numbered list with
a one-sentence explanation for each tip.
```

**Output:**
> 1. **Practice explaining your thinking out loud** — startups care as much about how you approach a problem as whether you solve it, so narrate your reasoning during coding exercises.
> 2. **Review the company's actual tech stack** — startups often ask questions tied to the tools they use in production, so brushing up on their specific languages/frameworks pays off.
> 3. **Prepare one strong "impact" story** — have a concise example ready of a time you shipped something that measurably improved a product or process, since startups value ownership.
> 4. **Practice on a whiteboard or shared doc, not just an IDE** — many startups skip auto-complete tools to see how you reason without assistance.
> 5. **Ask about team structure and deployment process** — asking thoughtful questions about how the small team ships code shows you understand startup pace and are evaluating fit both ways.

**Why it's better:**
- Tailored to a specific role (software engineering) and context (startup)
- Each tip includes reasoning, not just a command
- Structured format makes it immediately usable/actionable

---

## Comparative Analysis

| Aspect | Vague Prompts | Improved Prompts |
|---|---|---|
| **Audience** | Undefined — model guesses a generic adult reader | Explicitly defined (e.g., 10-year-old, startup candidate) |
| **Format** | Model chooses default format (usually a paragraph) | Format is specified (bullets, story, numbered list) |
| **Length** | Uncontrolled, often too long or too short | Constrained (e.g., "3 bullet points," "100 words") |
| **Tone** | Neutral/textbook by default | Matches intended emotional register (warm, playful, professional) |
| **Usefulness** | Generic, one-size-fits-all, needs heavy editing | Ready to use with little to no editing |
| **Relevance** | Broad and shallow | Specific and directly applicable to the stated context |

## Key Learnings

1. **Clarity removes guesswork.** When a prompt doesn't specify the task type (explanation vs. story vs. list), the model defaults to the most generic interpretation.
2. **Specificity drives relevance.** Naming the audience, length, and scope (e.g., "12-year-old," "100 words," "startup interview") forces the model to tailor content instead of generalizing.
3. **Tone shapes voice.** Explicitly requesting a tone (warm, emotional, professional) changes word choice, sentence rhythm, and structure — not just the topic.
4. **Format instructions save editing time.** Asking for bullet points, numbered lists, or word counts produces output that's usable immediately, rather than requiring manual reformatting.
5. **Good prompts read like a brief, not a question.** The most effective prompts specify *who* the output is for, *what* form it should take, and *how* it should sound — much like a creative or content brief given to a human writer.

---

### Repository Structure
```
task1-prompt-engineering/
├── README.md   # This file — full write-up, prompts, outputs, and analysis
```
