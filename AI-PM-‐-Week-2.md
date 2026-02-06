# Fine Tuning

# Fine-Tuning: When Prompting Isn't Enough

You've learned about prompting. You've learned about RAG. Both are powerful. But sometimes they're not enough.

Fine-tuning is the third lever you have as a PM. It's often misunderstood, frequently overused, and genuinely valuable in specific situations. This pre-read will make it concrete.

# **What Is Fine-Tuning?**

**Fine-tuning means taking a pre-trained model and training it further on your specific data.** The model's weights actually change. It learns new patterns from your examples.

Think of it this way. A base model like GPT-4 or Claude is like hiring a brilliant generalist. They can do almost anything, but they don't know *your* business, *your* terminology, or *your* way of doing things.

Here's the analogy that makes it click:

| Prompting | Giving the generalist detailed instructions for each task. "Here's how we write emails. Here's our tone. Here's what to include." |
| :---- | :---- |
| **RAG** | Giving them access to a reference library. "Before you answer, look up the facts you need in these documents." |
| **Fine-Tuning** | Sending them to specialized training. They come back fundamentally better at a specific type of task. They don't need the detailed instructions anymore — they've internalized the patterns. |

# **A Concrete Example: Legal Tech Startup**

Let's make this real. You're building a legal document analysis product using an OpenAI model.

## **What the base model can do**

Out of the box, GPT-4 understands legal concepts. It can read a contract and explain what it means. It knows general legal terminology.

But it doesn't know:

* Your law firm's specific contract templates and their quirks

* The particular way your firm categorizes risk levels (High/Medium/Low with specific criteria)

* Industry-specific terminology that differs from standard legal language

* Your firm's preferred format for flagging issues

## **What prompting alone can do**

You could write a detailed system prompt:

```
"You are a legal analyst at Morrison & Partners. When reviewing contracts, categorize risks as High/Medium/Low based on these criteria... Use this exact format for your output... Pay special attention to indemnification clauses because our clients in healthcare have specific concerns about..."
```

This works. But:

* Your prompts get very long (2,000+ tokens just for instructions \= expensive, slow)

* You're re-explaining the same context every single request

* The model sometimes forgets parts of the instructions mid-response

* Consistency varies — sometimes it follows your format perfectly, sometimes it drifts

## **What RAG can do**

RAG solves a different problem. If a user asks "What does our standard NDA say about non-solicitation?" — you need RAG to retrieve the actual NDA text. The model wasn't trained on your documents.

RAG gives the model *access to information*. But it doesn't change *how the model behaves*.

## **What fine-tuning can do**

Now imagine you fine-tune the model on 10,000 examples of:

* Contracts your firm has analyzed

* The risk assessments your lawyers actually made

* The specific format and language your firm uses

* Edge cases and how they were handled

After fine-tuning, the model:

* Naturally uses your risk categories without being told

* Outputs in your preferred format by default

* Recognizes patterns specific to your client's industry

* Requires much shorter prompts because behavior is baked in

**The model has internalized your firm's way of working.**

# **Fine-Tuning vs RAG: They Solve Different Problems**

This is where people get confused. Fine-tuning and RAG are not alternatives. They solve different problems and often work together.

![][image1]

|  | RAG | Fine-Tuning |
| :---- | :---- | :---- |
| What it changes | What the model knows (information) | How the model behaves (patterns) |
| The problem it solves | Model doesn't have access to your data | Model doesn't follow your style/format |
| When it updates | Every request (retrieves fresh) | Once (during training) |
| Cost structure | Per-request (retrieval \+ extra tokens) | Upfront (training) \+ lower inference cost |
| Good for | Facts, documents, current data | Style, format, behavior, specialized tasks |

# **The key insight**

**RAG \= "What information should the model use?"**

**Fine-tuning \= "How should the model behave?"**

Back to our legal example:

* **RAG** retrieves the specific contract clause the user is asking about

* **Fine-tuning** ensures the model analyzes that clause in your firm's specific way

**You often need both. RAG gets the right information. Fine-tuning ensures the right behavior.**

# **When Should You Fine-Tune?**

Fine-tuning is expensive and time-consuming. Don't do it unless you have a clear reason.

## **Fine-tune when:**

**1\. You have consistent, repeatable behavior you want to encode.** If your company has a specific way of doing something — a format, a style, a classification system — and you're re-explaining it in every prompt, that's a candidate.

**2\. Your prompts are getting too long.** If you're spending 2,000 tokens on instructions every request just to get consistent output, fine-tuning might be more efficient. You're trading prompt tokens for training.

**3\. You need specialized domain performance.** Legal, medical, financial — domains with specific terminology and reasoning patterns often benefit from fine-tuning on domain-specific examples.

**4\. You have high-quality training data.** This is the blocker for most teams. You need thousands of good input→output examples. If you don't have them, fine-tuning won't help.

## **Don't fine-tune when:**

**1\. You need access to current information.** Fine-tuning doesn't update the model's knowledge. It changes behavior, not facts. If you need current data, you need RAG.

**2\. A good prompt can solve it.** Always try prompting first. It's faster, cheaper, and more flexible. Only fine-tune when prompting clearly isn't enough.

**3\. Your requirements change frequently.** Fine-tuning bakes behavior in. If your format or style needs to change often, prompting is more flexible.

**4\. You don't have enough quality data.** Garbage in, garbage out. Fine-tuning on bad examples makes the model worse, not better.

# **How Fine-Tuning Works (PM-Level)**

You don't need to understand the math. But you should understand the process:

**Step 1: Prepare training data.** You create examples in the format: input → desired output. For legal analysis: contract clause → risk assessment in your format.

**Step 2: Upload and train.** You send your data to OpenAI (or another provider). They train a new version of the model on your examples. This takes hours to days.

**Step 3: Get a custom model endpoint.** You receive an API endpoint for your fine-tuned model. It works just like the base model but behaves according to your training.

**Step 4: Use and iterate.** You use the model, collect feedback, and potentially fine-tune again with more or better data.

# **Cost reality check**

Fine-tuning has two costs:

* **Training cost:** One-time cost to train. Depends on data size. Can range from $50 to $10,000+.

* **Inference cost:** Cost per request. Fine-tuned models cost more per token, but you use fewer tokens (shorter prompts).

**The math:** If your current prompts are 3,000 tokens and fine-tuning gets you to 500 tokens with the same quality, fine-tuning might be cheaper at scale even with higher per-token costs.

# **Putting It All Together**

Here's how our legal tech startup might architect their complete system:

| Layer | What It Does | Example |
| :---- | :---- | :---- |
| Base Model | General language understanding | GPT-4 understands legal concepts |
| Fine-Tuning | Specialized behavior for your context | Model outputs in firm's format automatically |
| RAG | Access to specific documents | Retrieves relevant contract clauses |
| Prompting | Task-specific instructions | "Focus on indemnification clauses" |

*User asks: "What are the key risks in this vendor contract?"*

**1\. RAG** retrieves the uploaded vendor contract

**2\. Fine-tuned model** analyzes it using the firm's risk framework

**3\. Prompt** specifies any task-specific requirements

**4\. Output** is a risk assessment in the exact format lawyers expect

**Each layer solves a different problem. Remove any one, and the system breaks down.**

# **Key Takeaways**

**1\. Fine-tuning changes how the model behaves, not what it knows.** Use it for style, format, and specialized reasoning patterns — not for adding information.

**2\. RAG and fine-tuning are complementary, not competing.** RAG adds information. Fine-tuning adds behavior. Most production systems need both.

**3\. Try prompting first.** Fine-tuning is expensive and slow to iterate. Only do it when prompting clearly isn't enough.

**4\. Quality data is the bottleneck.** You need thousands of good examples. If you don't have them, focus on prompting and RAG first.

**5\. Think in layers.** Base model → Fine-tuning → RAG → Prompting. Each layer solves a different problem. Your job as PM is to know which lever to pull.

# Prompt Engineering

# Prompt Engineering: How to Write Prompts That Actually Work

Here's a truth most AI teams learn the hard way: a better prompt beats a better model.  
Teams spend months evaluating models, running benchmarks, negotiating enterprise contracts. Then they write lazy prompts and wonder why the output is generic. The prompt is the product. Get it right and every single interaction improves.

# **Two Types of Prompts**

Before we get into how to write good prompts, you need to understand that there are two fundamentally different prompts in every AI product:

| System Prompt | User Prompt |
| :---- | :---- |
| You control | User controls |
| Set once, runs every time | Changes every message |
| Defines personality, rules, format | The actual question or request |
| Hidden from the user | Visible to the user |

**The system prompt is your product.** You don't control what users ask. You control how the model responds to everything they ask. That's the system prompt. 

**It's the single highest-leverage thing you can improve.**

Think of it this way: the system prompt is like training a new hire. You explain who they are, how they should behave, what rules to follow, what tone to use. You do this once. Then every customer interaction is shaped by that training.

# **The 5 Elements of a Good Prompt**

This framework comes from Anthropic, OpenAI, and Google's official prompting guides. They all converge on the same five elements. Most bad prompts are missing at least three of them.

| Element | What It Does | Why It Matters | Example |
| :---- | :---- | :---- | :---- |
| **1\. ROLE** | Sets perspective and expertise | Changes how the model approaches the problem | "You are a Customer Success Manager at a fintech startup." |
| **2\. CONTEXT** | Background info the model needs | Without context, the model guesses. Guessing \= generic. | "A long-time customer ($50k ARR) is frustrated about our slow API." |
| **3\. TASK** | What specifically to do | Vague tasks get vague results | "Write a reply email." |
| **4\. CONSTRAINTS** | Boundaries and requirements | Focuses the model, prevents drift | "Under 100 words, professional, mention the 15% credit." |
| **5\. EXAMPLES** | What good output looks like | Showing beats telling. Most powerful technique. | "For tone: 'Thanks for flagging this. You're right...'" |

Let's break each one down.

## **1\. ROLE — Who is the AI acting as?**

Role isn't just a label. It changes how the model thinks. A "Senior Product Marketing Manager" approaches a problem differently than a "Junior Content Writer." The model has absorbed patterns of how different roles communicate, what they prioritize, what expertise they bring.

**Why it matters for PMs:** Your system prompt should define the role once. Every user interaction inherits that perspective. If you're building a customer support bot, the role might be: "You are a patient, knowledgeable support agent for Acme Corp. You're friendly but efficient. You never guess — if you don't know, you say so and escalate."

## **2\. CONTEXT — What background does the model need?**

The model can't read your mind. Without context, it fills in the blanks with generic assumptions. This is why people say "AI gives generic answers" — it's not the model's fault. It's the prompt.

Good context includes: who the audience is, what happened so far, what's been tried, relevant constraints, anything you'd tell a smart colleague before asking for help.

**Bad:** *"Write a message about the bug fix."*

**Good:** *"The Export to PDF feature on Windows has been broken for a week. Users were frustrated. Engineering just deployed a fix. Write an in-app notification."*

**Same task. Completely different output. The difference is context.**

## **3\. TASK — What specifically should it do?**

Vague tasks get vague results. "Help me with this email" could mean summariee it, reply to it, forward it, or fix the grammar. Be specific about the action.

**Bad:** *"Help with our meeting."*

**Good:** *"Create a 3-bullet summary of the key decisions from this meeting transcript for people who didn't attend."*

## **4\. CONSTRAINTS — What are the boundaries?**

Constraints are how you prevent the model from drifting. Without them, the model does whatever it thinks is best — which might be a 500-word essay when you want a Slack message.

Useful constraints:

* **Length:** "Under 60 words." "2-3 paragraphs." "One sentence."  
* **Tone:** "Professional but empathetic." "Casual, like a Slack message."  
* **Format:** "Bullet points." "JSON." "Email with subject line."  
* **What NOT to do:** "Don't apologize excessively." "Never make up information."  
* **Must include:** "Mention the 15% credit." "Include a call-to-action."

## **5\. EXAMPLES — What does good look like?**

**This is the most powerful and most underused element.** Anthropic, OpenAI, and Google all emphasize this in their guides. Showing the model what you want is more effective than describing it.

This is called "few-shot prompting" — giving the model a few examples of the input→output pattern you expect. The model picks up the pattern and applies it to new inputs.

**Why it's so effective:** If you tell the model "be empathetic but not over-apologizing," it has to interpret what that means. If you show it an example — "Thanks for flagging this. You're right — our response times weren't where they should be" — it knows exactly the tone you want.

# **Seeing All 5 Elements Together**

Here's a complete prompt with all five elements labeled. This is what good looks like:

**\[1. ROLE\]** You are a Customer Success Manager at a fintech startup. You're helpful, clear, and never defensive.

**\[2. CONTEXT\]** A long-time customer (3 years, $50k ARR) emailed frustrated that our API has been slow for a week. They're considering switching providers. Engineering confirmed the issue and deployed a fix yesterday. We're giving affected customers 15% credit on next month's bill.

**\[3. TASK\]** Write a reply email.

**\[4. CONSTRAINTS\]** Acknowledge their frustration without over-apologizing. Explain what happened (high-level, no jargon), confirm it's fixed, and mention the credit. Under 100 words. Offer a call at the end.

**\[5. EXAMPLES\]** For tone, match this: "Thanks for flagging this. You're right — our response times weren't where they should be. Here's what happened and what we've done about it."

Compare that to: "Write a message about the bug fix."

**Same scenario. The first prompt gives you a usable email. The second gives you something you'd rewrite from scratch. The difference isn't the model. It's the prompt.**

# **Why This Matters for PMs**

As a PM, you're not writing one-off prompts for yourself. You're writing system prompts that run thousands of times for your users. A 10% improvement in your system prompt is a 10% improvement across every interaction.

This means:

* **Your system prompt IS your product spec.** It defines what the AI does, how it behaves, and what it refuses to do. Write it with the same rigor you'd write a PRD.  
* **Prompt iteration is faster than model iteration.** You can test a new prompt in minutes. Switching models takes weeks. Always exhaust prompt improvements first.  
* **Bad prompts are invisible.** Users blame the AI, not the prompt. They say "the AI is dumb" when the real problem is the system prompt is missing context, constraints, or examples.

# **Key Takeaways**

**1\. A better prompt beats a better model.** Always exhaust prompt improvements before switching models.

**2\. System prompt \= your product.** You set it once, it runs every time, it shapes every interaction.

**3\. Use all 5 elements: Role, Context, Task, Constraints, Examples.** Most bad prompts are missing at least three.

**4\. Examples are the most powerful element.** Showing beats telling. One good example replaces a paragraph of description.

**5\. Iterate on prompts like you iterate on product.** Test, observe, refine. The prompt is never done.

# Context Engineering

# Context Engineering: The Real Skill Behind AI Products

The best AI products don't just prompt well. They build systems that give the model the right information, at the right time, in the right format. This is context engineering, and it's the skill that separates AI demos from AI products.

# **The Core Problem**

**The model doesn't know what you don't give it.**

LLMs are stateless. Every request starts from zero. The model doesn't remember your last conversation. It doesn't know your company. It doesn't know the user's history. It doesn't know what's in your database. It only knows what's in the current context window — the text it can see right now.

This is why the same model can give brilliant answers in one product and terrible answers in another. The difference isn't the model. It's the context.

**Example:** A customer asks a support bot "Why was I charged twice?"

* **Without context:** The model gives a generic answer about billing disputes. Useless.  
* **With context:** The system retrieves the customer's billing history, sees the duplicate charge, checks if a refund is already processing, and generates a specific response with their actual amounts and dates.

Same model. Same prompt. Completely different result. The difference is what was in the context.

# **Prompt Engineering vs Context Engineering**

These are not the same thing, and the distinction matters.

| Prompt Engineering | Context Engineering |
| :---- | :---- |
| Writing good instructions | Building the system that assembles the full input |
| Linear: Prompt → LLM → Output | Orchestrated: Multiple sources → LLM → Better Output |
| One skill | A system design problem |
| "How do I ask the model?" | "What should the model see when it answers?" |
| Could be inaccurate (model guesses) | More accurate and reliable (model works with real data) |

Prompt engineering is one input into context engineering. It's the instructions. But context engineering is the whole system — instructions plus information plus memory plus tools.

Think of it this way: prompt engineering is writing a great brief for a freelancer. Context engineering is building the entire workspace — the brief, the reference materials, the past project files, access to the tools they need, and the feedback loop.

# **The Six Components of Context**

**Context \= everything the model can see when generating a response.** There are six types of context you can provide:

| Component | What It Is | Example |
| :---- | :---- | :---- |
| 1\. System Prompts | Who the model is and how it behaves | "You are a legal assistant. Be precise. Never speculate." |
| 2\. Custom Instructions | User preferences and company rules | "This user prefers concise answers. Our company uses metric units." |
| 3\. Structured Data | Formatted information the model can use | User profile JSON, product catalog, pricing tables |
| 4\. Data Sources | Your documents and knowledge bases (RAG) | Internal docs, FAQ database, policy documents |
| 5\. Memory | Conversation history and past sessions | "User asked about pricing yesterday and was quoted $800" |
| 6\. APIs / Tools | Real-time data and ability to take actions | Check inventory, look up order status, send email |

## **1\. System Prompts**

This is where prompt engineering lives. It defines the model's identity, behavior rules, and default approach. You learned this in the prompt engineering pre-read. In the context engineering frame, the system prompt is just one of six inputs.

## **2\. Custom Instructions**

These are user-level or organization-level overrides. Maybe your enterprise client requires all responses in formal English. Maybe a specific user has indicated they're an expert and doesn't need beginner explanations. These get injected into context dynamically based on who's asking.

## **3\. Structured Data**

Raw data the model can reference: user profiles, product specs, pricing tables, org charts. The key is *formatting* — well-structured JSON or tables are easier for the model to use than unstructured text dumps.

## **4\. Data Sources (RAG)**

This is where RAG fits into the picture. Your documents, knowledge bases, FAQ databases, policy docs — information the model wasn't trained on but needs access to. RAG retrieves the relevant pieces and injects them into context at query time.

## **5\. Memory**

LLMs are stateless — they don't remember anything between requests. Memory is something *you build*. You store conversation history, summarize past sessions, track user preferences over time, and inject relevant history into context. Without memory, every conversation starts cold.

## **6\. APIs / Tools**

The model can't check your database or call your API on its own. But you can give it the ability to. Tool use means the model can request real-time information ("check if this item is in stock") or take actions ("send this email"). This is what separates chatbots from agents.

# **The PM's Job in Context Engineering**

As a PM, you don't need to build the retrieval system or write the orchestration code. But you need to make five critical decisions:

**1\. What information exists?** Map out all the data sources that could help the model answer better. Customer data, product docs, conversation history, real-time APIs. Most teams underestimate how much useful context they already have.

**2\. What does THIS request need?** Not every request needs every piece of context. A simple FAQ question might just need the knowledge base. A billing complaint needs the customer's account history, recent transactions, and support ticket history. The context should match the query.

**3\. How do you get it there?** This is the system design question. Do you pre-load context? Retrieve dynamically? Use RAG? Call APIs in real-time? Each approach has tradeoffs in latency, cost, and accuracy.

**4\. How do you fit it in the token limit?** Context windows are large but not infinite. If you dump everything in, you'll hit token limits and the model will lose focus. You need to prioritize: what's most relevant to this specific request? This is why RAG matters — it retrieves only the relevant pieces instead of everything.

**5\. How do you keep it accurate?** Context can be stale, wrong, or misleading. If your knowledge base hasn't been updated in 6 months, the model will confidently give outdated answers. Context quality is your responsibility.

# **What This Looks Like in Practice**

Let's say you're building a customer support AI for an e-commerce company. A customer writes: "Where's my order? I ordered 3 days ago and it still hasn't shipped."

Here's how context engineering works for this single request:

| Context Source | What Gets Injected | How It Helps |
| :---- | :---- | :---- |
| System Prompt | "You are a friendly support agent. Be empathetic. Never make promises about delivery dates." | Sets tone and guardrails |
| Custom Instructions | "This customer is a VIP (5+ orders). Prioritize retention." | Adjusts approach for customer tier |
| Structured Data | Order \#4821: placed Jan 28, status: processing, expected ship: Jan 31 | Gives specific facts about THIS order |
| Data Sources (RAG) | Shipping policy: "Orders ship within 2-3 business days" | Grounds response in actual policy |
| Memory | "Customer contacted us last month about a late order too" | Flags this as a repeat issue |
| APIs / Tools | Real-time tracking check: package is at fulfillment center | Provides live status, not stale data |

Now the model has everything it needs to generate a specific, accurate, empathetic response — with the customer's actual order number, real shipping status, and awareness that this is a VIP with a history of shipping frustrations.

Without context engineering, the model would say: "Your order typically ships in 2-3 business days. Please check your email for tracking information." Technically correct. Completely useless.

# **The Mistake Most Teams Make**

They focus on the model and ignore the context.

"The AI gives generic answers" — probably a context problem, not a model problem.

"The AI hallucinated" — probably didn't have the right information in context.

"The AI forgot what I told it" — probably a memory problem. There is no memory unless you build one.

"The AI can't do anything useful" — probably has no tools. It can only generate text unless you give it the ability to take actions.

**The model is only as good as the context you give it.** This is the PM's problem to solve, and it's where the real product differentiation happens.

# **Key Takeaways**

**1\. Context \= everything the model can see.** If it's not in the context, the model can't use it. Period.

**2\. Prompt engineering is one component of context engineering.** It's the instructions. But context engineering includes information, memory, data, and tools.

**3\. Six components: system prompts, custom instructions, structured data, data sources, memory, APIs/tools.** Each solves a different part of the problem.

**4\. Same model \+ better context \= better product.** Before switching models, ask: "Are we giving this model everything it needs?"

**5\. Context engineering is a system design problem.** The PM's job is deciding what information exists, what each request needs, how to get it there, and how to keep it accurate.

# Challenges of AI PM

# The 4 Challenges of AI Product Management

Most AI products that fail don't fail because the model was bad. They fail because the PM didn't anticipate one of four challenges that are unique to AI products.

This document walks through each challenge with a real-world case study. 

# **Challenge \#1: Hammer Looking for a Nail**

| CASE STUDY: DPD (January 2024\) DPD, the UK parcel delivery company, rolled out an AI chatbot to handle customer service. A customer named Ashley Beauchamp couldn't track his parcel. The chatbot couldn't help. So he tested its limits. He asked it to write a poem about itself. The chatbot wrote a limerick calling itself "useless" and saying "it couldn't track parcels." He asked it to swear, and it did. He asked it to criticize DPD, and it obliged. The post went viral — 1.3 million views. DPD disabled the AI within 24 hours. |
| :---- |

## **The Problem**

Building AI because everyone else is — not because users need it.

DPD saw competitors launching AI chatbots and jumped in. But they never answered the fundamental question: *does this actually solve a customer problem better than what we already have?*

The chatbot couldn't access order data. It couldn't actually track parcels. It couldn't transfer to a human agent. It could do exactly one thing: give generic answers from a help page. Customers could have just... read the help page.

## **The Impact**

You ship something that has AI but solves nothing. Users ignore it, or worse, it backfires publicly. Time, money, and credibility gone.

DPD's chatbot didn't just fail to help — it actively damaged the brand. The virality of the failure meant millions of potential customers now associated DPD with an incompetent AI that trash-talked its own company.

## **The PM Lesson**

**Start with user pain, not technology.** Before you write a single spec, answer this question: **"What problem are we solving?"** before **"Should we use AI?"**

If the answer to "what problem are we solving?" is "we need to look innovative" or "our competitors have one," stop. That's a hammer looking for a nail. AI should be the answer to a user problem, not a solution in search of one.

# **Challenge \#2: Data & the "Silent Regression"**

| CASE STUDY: Zillow Offers (2018–2021) In 2018, Zillow launched Zillow Offers — an AI that predicted home values and bought houses directly from sellers. The model worked well. Zillow scaled aggressively, buying thousands of homes. In 2021, the housing market shifted. Prices started cooling in some regions. The AI didn't notice. It kept overestimating home values. Zillow kept buying. By the time leadership caught on, Zillow was sitting on 7,000 homes it overpaid for. In November 2021, Zillow shut down the entire business unit. $500+ million write-down. 2,000 employees laid off. |
| :---- |

## **The Problem**

AI products degrade quietly. The model that worked at launch slowly stops working — and no one notices until it's too late.

Traditional software breaks loudly. When code has a bug, it crashes, throws an error, or produces obviously wrong output. Users complain immediately. You know something is broken.

AI models don't crash. They quietly get worse. The predictions that were 95% accurate at launch drift to 85%, then 75%, then 60%. But every prediction still looks like a normal output. There's no error message. No crash. Just slowly degrading quality that's invisible until you measure it.

This is called **model drift** or **silent regression**. It happens because the real world changes but the model doesn't. Zillow's model was trained on a rising market. When the market cooled, the model kept predicting based on old patterns.

## **The Impact**

You're making decisions based on a model that's no longer accurate. By the time it's visible, the damage is done — bad user experiences, lost revenue, or in Zillow's case, half a billion dollars.

## **The PM Lesson**

**Monitor constantly. Define what "good" looks like with metrics. Build alerts for when performance drifts. Assume the model is degrading — because it probably is.**

As a PM, this means your launch is not the finish line — it's the starting line. You need a monitoring plan that includes:

* **Accuracy metrics** tracked weekly (not just at launch)  
* **Automated alerts** when key metrics drop below thresholds  
* **Regular retraining schedules** with fresh data  
* **Human review samples** to catch issues metrics might miss

**Pro Tip:** Think of model monitoring like checking tire pressure. You don't wait for a blowout. You check regularly, and you replace the tires before they fail. Build this mindset into your product from day one.

# **Challenge \#3: Trust and Ethics**

| CASE STUDY: Amazon's Hiring AI (2014–2018) In 2014, Amazon built an AI to screen resumes and find top engineering talent. The model was trained on 10 years of hiring data — resumes of people Amazon had previously hired. In 2015, the team noticed a pattern. The AI was penalizing resumes that included the word "women's" — as in "women's chess club captain." It was rating graduates from all-women's colleges lower. The reason: Amazon's engineering hires over the past decade were predominantly men. The AI learned that "male" patterns predicted success. Engineers tried to fix it. They removed gender as an input. But the bias kept showing up in proxies — word choices, school names, activities. Amazon scrapped the project entirely. The bias couldn't be removed. |
| :---- |

## **The Problem**

AI learns from historical data. If that data reflects bias, the AI will too — and often in ways that are invisible until the damage is done.

This is not a technical problem that engineers can solve on their own. Bias in AI is a **data problem**. The model did exactly what it was told to do: find patterns in past hiring data that predict success. The problem was that the data itself encoded decades of biased human decisions.

And here's the really insidious part: removing the obvious signal (gender) didn't work. The bias showed up in proxies. Word choices on resumes, school names, extracurricular activities — these all correlated with gender because of real-world patterns. The AI found them all.

## **The Impact**

You're scaling discrimination. What used to be one biased hiring manager is now an algorithm rejecting thousands of candidates. And when it's discovered, the reputational damage is massive.

## **The PM Lesson**

#### *Assume bias exists — then prove it doesn't.*

As a PM, you can't leave this to engineering. You need to proactively build bias checks into your process:

* **Audit your training data** for historical bias before you start building  
* **Test outputs across different populations** before launch  
* **Monitor for disparate impact** in production (are certain groups getting different outcomes?)  
* **Ask the hard question:** "If this model's decisions were made public, would we be proud of them?"

**Pro Tip:** Bias isn't always about protected classes. An AI product that recommends restaurants based on past orders might keep showing expensive options to users in wealthy zip codes and cheaper options to everyone else. The PM's job is to think about fairness broadly, not just legally.

# **Challenge \#4: Communication and Alignment**

| CASE STUDY: The Chatbot Miscommunication A company launches an AI chatbot trained on their help docs. Product tells Sales: "It answers questions using our help articles." Sales tells a prospect: "It can answer any question about how our product works." The prospect signs up. They ask the chatbot: "Why was I charged $500 last month?" The AI makes up an answer. It can only answer generic questions — not anything specific to the customer's account. The customer complains. Sales blames Product: "You said it answers questions." Product says: "We said it uses help articles — not customer data." Same sentence. Two different meanings. No one caught the gap. |
| :---- |

## **The Problem**

**Every team has a different mental model of what AI can do.** Sales thinks ChatGPT. Support thinks Siri. Execs think magic. You're all talking about different things.

This happens because of several compounding factors:

**AI limitations aren't intuitive.** "It answers questions" sounds complete. No one assumes there's a list of things it can't do. With traditional software, limitations are obvious — there are buttons and menus that define what's possible. With AI, the interface (a text box) implies infinite capability.

**AI fails differently.** Traditional software crashes or shows an error. AI confidently gives a wrong answer. That's harder to explain — and harder to believe until you've seen it.

**Demos lie.** AI looks amazing on 10 handpicked examples. It falls apart on the 11th. Stakeholders see the demo. They don't see the edge cases.

**The line between "can" and "can't" is blurry.** AI "works 80% of the time, fails unpredictably on the rest." That's a hard message to pass down the chain.

## **How to Fix It**

**1\. Show the failures, not just the wins.** Don't demo the 10 questions it gets right. Show the 1 it gets confidently wrong. Once people see a hallucination, they stop assuming.

**2\. Lead with what it can't do.** Not "it answers questions from help docs." But "it cannot see customer data — no billing, no account info, ever." Limitations first. Capabilities second.

**3\. Give them a one-liner they can repeat.** "It knows our policies. It doesn't know your account." If they can't say it in one sentence, they'll make up their own version.

**4\. Replace percentages with examples.** Don't say "80% accuracy." Say "If 10 customers ask questions, 2 will get a wrong answer." That lands differently.

**5\. Test their understanding.** Ask Sales: "A customer asks why they were charged $500. Can the AI answer?" If they say yes, you haven't explained it yet.

**6\. Create a "Can / Can't / Ask PM / FAQ" cheat sheet.** Common customer questions sorted into each column. Give this to every customer-facing team.

**Pro Tip:** The communication challenge never goes away. Every feature update, every model change, every capability addition requires a new round of alignment. Build this into your launch process, not as an afterthought.

## **Summary: The 4 Challenges at a Glance**

| Challenge | The Trap | What Goes Wrong | PM's Job |
| ----- | ----- | ----- | ----- |
| **Hammer Looking for a Nail** | Building AI because competitors have it | Ship a product that solves no real user problem | Start with user pain, not technology |
| **Silent Regression** | Assuming the model stays accurate after launch | Performance degrades invisibly until it's a crisis | Monitor constantly, build alerts, plan for retraining |
| **Trust and Ethics** | Training on biased historical data | Scale discrimination that's invisible until discovered | Audit data, test across populations, assume bias exists |
| **Communication and Alignment** | Assuming stakeholders understand AI limitations | Over-promising to customers, blame games internally | Lead with limitations, give repeatable one-liners |

# **The Thread That Connects All Four**

**None of these failures are model failures.** The DPD chatbot didn't fail because GPT is bad. Zillow didn't fail because the prediction model was stupid. Amazon didn't fail because the AI was malicious.

They failed because the PM decisions around the model were wrong: wrong problem (DPD), wrong monitoring (Zillow), wrong data (Amazon), wrong communication (the chatbot).

**That's why AI PM is a real skill. The model is the easy part. Everything around it is where products succeed or fail.**

# AI Strategy

# AI Strategy for Product Managers

**Before you ask "how do we build this?" — ask "should we, and where does it fit?"**

# **Why AI Strategy Matters**

Here's an uncomfortable truth about AI in the enterprise: most of it doesn't work.

Not because the technology is bad — but because the strategy is missing.

## **THE NUMBERS**

* 70% of AI's success comes from people and process, not algorithms  
* Only 4–8% of companies create real value from AI  
* The gap is rarely technical — it's strategic

What does that mean for you as a PM? It means the most important decisions you'll make about AI aren't technical. They're strategic. Which problems to solve. How aggressively to invest. Where AI fits in your product and where it doesn't.

The companies in that 4–8% didn't win because they had better models. They won because they answered the right questions before they started building.

# **The 3 Strategic Questions**

Before you start executing on any AI initiative, you need to answer three questions. Get these wrong, and it doesn't matter how good your model is.

## **Question 1: Where Do You Play?**

Not every AI product is the same kind of bet. There are three fundamentally different approaches, and they require different strategies, different teams, and different risk tolerances.

| Approach | What It Means | Example | Risk Level |
| ----- | ----- | ----- | ----- |
| **Pioneer** | Creating entirely new markets that didn't exist before | Cursor (AI-native code editor), Lovable (AI app builder) | Highest. You're betting on a market that doesn't exist yet. If you're right, you win big. If you're wrong, there's no fallback. |
| **Disruptor** | Reimagining existing workflows 10x — not incremental improvements, complete rethinks | Perplexity (reimagining search), Harvey (reimagining legal research) | High. You're competing with incumbents who have distribution advantages. Your 10x improvement needs to be obvious. |
| **Enhancer** | Strengthening an existing product with AI capabilities | Notion AI (adds AI to existing docs), Adobe Firefly (adds AI to Creative Suite) | Lowest. You have an existing product and users. AI makes it better, but the core product works without it. |

**Why this matters:** If you're an Enhancer trying to act like a Pioneer, you'll over-invest and confuse your existing users. If you're a Pioneer trying to act like an Enhancer, you'll under-invest and lose to someone bolder.

Most of you reading this will be Enhancers. That's not a lesser category. It's where the most reliable value creation happens. But you need to be honest about which game you're playing, because the playbook is different for each one.

## **Question 2: Is It Transformative or Decorative?**

This is the question that separates AI that matters from AI that's marketing fluff.

| Decorative AI | Transformative AI |
| ----- | ----- |
| AI bolted on to an existing experience | AI fundamentally changes how users achieve their goal |
| The core workflow is the same; AI is a nice-to-have on the side | Users can't imagine going back to the old way |
| If you removed the AI, users would barely notice | If you removed the AI, the product would feel broken |
| Example: An "AI insights" tab no one opens | Example: Gmail's smart compose (changes how you write emails) |

**The test is simple: if you removed the AI feature, would users notice?**

Decorative AI isn't always bad. Sometimes it's the right starting point — a low-risk way to learn. But if your 12-month roadmap is full of decorative AI, you're investing heavily in things that don't change user behavior. That's a strategy problem.

## **Question 3: Are You Ready? (or How ready are you?)**

AI maturity isn't binary. It's a spectrum, and your strategy should match where you actually are — not where you wish you were.

| Stage | What It Looks Like | What You Should Be Doing |
| ----- | ----- | ----- |
| **Crawl** | Off-the-shelf LLMs, basic prompts, small experiments. Maybe one or two people who "know AI." No dedicated infrastructure. | Run experiments. Try off-the-shelf tools. Build intuition for what AI can and can't do. Don't over-invest in custom solutions yet. |
| **Walk** | RAG systems, fine-tuning, emerging governance practices, expanding pilot programs. A small team with AI expertise. | Build foundational infrastructure. Establish evaluation frameworks. Create governance policies. Scale what's working from Crawl. |
| **Run** | Custom models, multi-agent systems, enterprise-wide deployment. Dedicated AI platform team. Robust monitoring and evaluation. | Optimize and scale. Build differentiating AI capabilities. Invest in custom models where the ROI justifies it. |

**The danger of mismatching:** If you're at Crawl and you try to build custom models (Run), you'll waste time and money building something you don't have the infrastructure to maintain. If you're at Walk and you're still doing basic prompt experiments (Crawl), you're leaving value on the table.

Be honest about where your organization is today. Build your roadmap from there, not from where a conference keynote told you to be.

# **Why AI Prioritization Is Different**

If you've been a PM for more than a year, you have a prioritization framework. RICE, ICE, weighted scoring, opportunity sizing — pick your flavor. They all share a common assumption: *you can estimate the cost of building something with reasonable confidence.*

**With AI, that assumption breaks.**

## **Traditional Software vs. AI Development**

| Traditional Software | AI / ML Development |
| ----- | ----- |
| Predictable timelines | Uncertain — experiments may fail |
| Clear requirements | "Good enough" is a real decision |
| Build once, ship and done | Ship, monitor, retrain, adapt — continuously |
| 95% → 99% is linear effort | 95% → 99% costs 10x more |

That last row is the one that trips up most PMs. In traditional software, if your feature is 95% done, the last 5% is usually just polish and bug fixes. In AI, the last 5% of accuracy can require fundamentally different approaches, more data, better models, or custom training that costs orders of magnitude more.

# **What Changes in Your Prioritization**

On top of whatever prioritization framework you already use, AI features require you to think about three additional factors:

**1\. Data quality and availability.** The best model in the world can't help you if you don't have the data to feed it. Before you prioritize an AI feature, ask: do we have the data? Is it clean? Is it representative? Is it accessible? If the answer to any of these is "no," your first priority is the data pipeline, not the model.

**2\. Model training and tuning costs.** AI features have ongoing costs that traditional features don't. API calls to LLMs, compute for fine-tuning, storage for embeddings, infrastructure for RAG. These costs scale with usage, which means your cost model looks more like a cloud bill than a one-time engineering investment.

**3\. Monitoring, retraining, and drift detection.** An AI feature isn't done when it ships. It needs continuous monitoring (is performance degrading?), periodic retraining (are patterns changing?), and drift detection (is the real world diverging from the training data?). This is ongoing investment that doesn't exist for traditional features.

# **The New Prioritization Formula**

Most PMs use some version of ROI: **Return / Investment**. That's fine for traditional features.

For AI features, the formula changes:

**Traditional: R / I**

**AI Features: R / (I \+ 0.5AI)**

Where **R** \= Return (same as before), **I** \= Initial Investment (same as before), and **AI** \= the Additional Investment unique to AI: ongoing model costs, monitoring infrastructure, retraining cycles, and data maintenance.

The 0.5 multiplier is a rough heuristic — in practice, it depends on how mature your AI infrastructure is (a Crawl-stage company will have a higher multiplier because everything is net new; a Run-stage company will have a lower one because they've built shared infrastructure).

The point isn't the exact number — it's the mindset shift. AI features have a higher ongoing cost than traditional features. If you don't account for that in your prioritization, you'll systematically over-prioritize AI features and under-deliver.

# **Putting It All Together**

Before you build any AI feature, run it through this checklist:

| Question | If You Can't Answer This... |
| ----- | ----- |
| What user problem does this solve? | Stop. You're a hammer looking for a nail. |
| Are we a Pioneer, Disruptor, or Enhancer? | You don't know what game you're playing. |
| Is this transformative or decorative? | You might be investing in something nobody will use. |
| Are we at Crawl, Walk, or Run? | You risk building something you can't maintain. |
| Do we have the data we need? | Fix the data first. The model is not the bottleneck. |
| What's the ongoing cost (not just build cost)? | You'll over-prioritize and under-deliver. |
| How will we monitor performance after launch? | You won't notice when the model degrades. |

# **The Bottom Line**

**AI strategy is product strategy.** The questions above aren't AI-specific jargon — they're the same questions a great PM asks about any feature. "What problem are we solving?" "Can we maintain this?" "What does the data say?"

The difference is that with AI, the cost of getting these questions wrong is higher. Traditional software that fails is just a bad feature. AI that fails can actively harm users, damage trust, and cost millions — as DPD, Zillow, and Amazon all learned.

**That's why AI strategy isn't optional. It's the foundation everything else is built on.**

# Embeddings

# How Embeddings Work (in The Email Agent Demo)

This document helps you understand what embeddings are and how they are used in a practical sense. This is explained with the Email AI Agent Demo. You can access the demo [here](https://email-agent-demo.vercel.app/), and the prompts for the demo [here](https://docs.google.com/document/d/1Eu3vFdXJKf-sImeW8v1waO1ISvyeKrR5QnckQAw2ZTs/edit?tab=t.0).

# **What Are Embeddings?**

Think of embeddings as **coordinates in meaning-space**.

Just like you can represent a location on Earth with latitude and longitude (2 numbers), you can represent the **meaning** of a sentence with a list of 1,536 numbers.

**Example:**

* "What is the course price?" → \[0.234, \-0.891, 0.456, ..., 0.123\] (1,536 numbers total)  
* "How much does it cost?" → \[0.229, \-0.887, 0.461, ..., 0.119\] (very similar numbers\!)  
* "When does it start?" → \[-0.512, 0.234, \-0.789, ..., 0.891\] (different numbers)

The two pricing questions have **similar number patterns** even though they use different words. The schedule question has **different number patterns** because it means something different.

---

## **Why This Matters for AI**

### **Traditional Keyword Search (What We DON'T Use)**

**Problem:** Only finds exact word matches

```
Email: "What's the tuition fee?"
Course docs: "The price is $3,499"

Result: NO MATCH ❌
Why: No shared words (tuition ≠ price, fee ≠ $3,499)
```

### **Semantic Search with Embeddings (What We DO Use)**

**Solution:** Finds meaning matches

```
Email: "What's the tuition fee?"
→ Embedding: [0.234, -0.891, 0.456, ...]

Course docs: "The price is $3,499"
→ Embedding: [0.229, -0.887, 0.461, ...]

Result: MATCH! ✅ (similarity: 0.92 out of 1.0)
Why: Similar meaning → similar number patterns
```

---

## **How It Works in Our Email Agent**

### **Step 1: Pre-Computing Course Document Embeddings (Done Once)**

We have 15 chunks of course information in data/course-docs.json:

1. **Chunk: Course Pricing**

   * Text: "The AI PM Accelerator is $2,999 for early bird or $3,499 regular..."  
   * We send this text to OpenAI's embedding model  
   * OpenAI returns: \[0.012, \-0.234, 0.567, ..., 0.891\] (1,536 numbers)  
   * We save this embedding in the JSON file  
2. **Chunk: Payment Plans**

   * Text: "We offer two payment plan options: 3-month ($1,250/month) and 6-month ($625/month)..."  
   * OpenAI returns: \[0.019, \-0.229, 0.571, ..., 0.887\]  
   * Save embedding  
3. **Chunk: Module 2 \- AI Fundamentals**

   * Text: "Module 2 covers RAG, embeddings, vector databases, and semantic search..."  
   * OpenAI returns: \[-0.234, 0.512, \-0.891, ..., 0.234\]  
   * Save embedding

...and so on for all 15 chunks.

**Key Point:** We only do this ONCE when we create the course documents. The embeddings are saved in the JSON file so we don't pay OpenAI to compute them every time.

---

### **Step 2: When an Email Arrives (Happens Every Time)**

**Incoming Email:**

```
Subject: Course cost?
Body: Hi, how much does the AI PM course cost? Do you offer payment plans?
```

**What the agent does:**

1. **Generate Email Embedding**

   * Combine subject \+ body: "Course cost? Hi, how much does the AI PM course cost? Do you offer payment plans?"  
   * Send to OpenAI embedding model  
   * Get back: \[0.015, \-0.231, 0.569, ..., 0.889\] (1,536 numbers representing this email's meaning)  
2. **Compare with All 15 Course Chunks**

    For each chunk, calculate **cosine similarity** (how close the number patterns are):

```
Email embedding:        [0.015, -0.231, 0.569, ..., 0.889]
Chunk 1 (Pricing):      [0.012, -0.234, 0.567, ..., 0.891]
→ Similarity: 0.94 (very similar!)

Email embedding:        [0.015, -0.231, 0.569, ..., 0.889]
Chunk 2 (Payment Plans): [0.019, -0.229, 0.571, ..., 0.887]
→ Similarity: 0.89 (still very similar!)

Email embedding:        [0.015, -0.231, 0.569, ..., 0.889]
Chunk 3 (Module 2):     [-0.234, 0.512, -0.891, ..., 0.234]
→ Similarity: 0.32 (not similar - different topic)
```

3.   
   **Pick Top 3 Most Similar Chunks**

   * Chunk 1 (Pricing): 0.94 similarity  
   * Chunk 2 (Payment Plans): 0.89 similarity  
   * Chunk 7 (Application Process): 0.67 similarity  
4. **Feed These to Response Generator**

   * Claude Opus 4.5 sees: "The user asked about pricing. Here's what we know about pricing, payment plans, and application..."  
   * Claude writes: "Early bird pricing ($2,999) ended on January 15th. The current price is $3,499. \[1\] We offer two payment plan options..."

---

## **What Is Cosine Similarity?**

**Cosine similarity** measures how "aligned" two sets of numbers are. It ranges from 0.0 to 1.0:

* **1.0** \= Identical meaning (same number patterns)  
* **0.7-0.9** \= Very similar meaning (great match\!)  
* **0.5-0.7** \= Somewhat related (okay match)  
* **0.0-0.5** \= Different meaning (poor match)

### **Visualizing It**

Imagine each embedding as an arrow pointing in 1,536-dimensional space:

```
If two arrows point in the same direction → high similarity
If two arrows point in different directions → low similarity
```

**Math (simplified):**

```
similarity = dot_product(email_vector, chunk_vector) / (length(email_vector) * length(chunk_vector))
```

Don't worry about the formula \- just know that similar meanings → similar numbers → high similarity score.

---

## **Real Example from Our System**

### **Email: "Do you teach RAG and embeddings in depth?"**

**Step-by-step:**

1. **Generate email embedding**

```
Text: "Do you teach RAG and embeddings in depth?"
OpenAI API → [0.123, -0.456, 0.789, ..., -0.234] (1,536 numbers)
```

2.   
   **Compare with course chunks**

| Chunk | Content Preview | Similarity |
| ----- | ----- | ----- |
| Module 2 \- AI Fundamentals | "covers RAG, embeddings, vector databases..." | **0.91** ✅ |
| Week 4 Project | "build a production RAG system..." | **0.87** ✅ |
| Course Overview | "8-week intensive covering RAG, LLMs..." | **0.78** ✅ |
| Pricing | "early bird $2,999..." | **0.34** ❌ |
| Payment Plans | "3-month and 6-month options..." | **0.29** ❌ |

3.   
   **Select top 3 chunks**

   * Module 2 (0.91)  
   * Week 4 Project (0.87)  
   * Course Overview (0.78)  
4. **Generate response using these chunks**

```
Yes, we go deep on RAG and embeddings. Module 2 covers how RAG, vector
databases, and semantic search work together. [1] In Week 4, you'll build
a production RAG system hands-on. [2]
```

**Notice:** The system found the RIGHT information even though the email didn't use exact phrases like "Module 2" or "Week 4" \- it understood the MEANING.

---

## **Why We Use OpenAI for Embeddings**

**Model:** text-embedding-3-small

**Why this model:**

* **Industry standard** \- proven to work well for semantic search  
* **1,536 dimensions** \- good balance of accuracy and size  
* **Cheap** \- $0.0001 per email (1/10th of a penny)  
* **Fast** \- returns in \~200ms

**Alternatives we didn't use:**

* OpenAI text-embedding-3-large (3,072 dimensions) \- more expensive, not much better for our use case  
* Claude embeddings \- not available yet  
* Open source models \- require hosting our own infrastructure

---

## **The Complete Flow (Putting It All Together)**

```
┌─────────────────────────────────────────────────────────────┐
│ ONE-TIME SETUP: Create Course Document Embeddings          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Course Chunk 1: "The price is $3,499..."                  │
│     ↓ (send to OpenAI)                                     │
│  Embedding 1: [0.012, -0.234, 0.567, ..., 0.891]          │
│                                                             │
│  Course Chunk 2: "We offer payment plans..."               │
│     ↓ (send to OpenAI)                                     │
│  Embedding 2: [0.019, -0.229, 0.571, ..., 0.887]          │
│                                                             │
│  ... (repeat for all 15 chunks)                            │
│                                                             │
│  Save all embeddings to data/course-docs.json              │
└─────────────────────────────────────────────────────────────┘
              ↓
              ↓ (embeddings saved, only need to do this once)
              ↓
┌─────────────────────────────────────────────────────────────┐
│ EVERY TIME: Process Incoming Email                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. INCOMING EMAIL                                          │
│     "How much does the course cost?"                        │
│                                                             │
│  2. GENERATE EMAIL EMBEDDING                                │
│     ↓ (send to OpenAI)                                     │
│     [0.015, -0.231, 0.569, ..., 0.889]                     │
│                                                             │
│  3. CALCULATE SIMILARITY WITH ALL CHUNKS                    │
│     Email [0.015, -0.231, 0.569, ...] vs.                  │
│     Chunk 1 [0.012, -0.234, 0.567, ...] → 0.94 ✅          │
│     Chunk 2 [0.019, -0.229, 0.571, ...] → 0.89 ✅          │
│     Chunk 3 [-0.234, 0.512, -0.891, ...] → 0.32 ❌         │
│     ... (compare with all 15)                               │
│                                                             │
│  4. SORT BY SIMILARITY, PICK TOP 3                          │
│     - Chunk 1 (Pricing): 0.94                              │
│     - Chunk 2 (Payment Plans): 0.89                        │
│     - Chunk 7 (Application): 0.67                          │
│                                                             │
│  5. SEND TO CLAUDE OPUS 4.5                                 │
│     Prompt: "Here's an email about pricing. Use ONLY       │
│     these chunks to answer: [Chunk 1 text], [Chunk 2       │
│     text], [Chunk 7 text]"                                 │
│                                                             │
│  6. CLAUDE GENERATES RESPONSE                               │
│     "The current price is $3,499. [1] We offer payment     │
│     plans starting at $625/month. [2]"                     │
└─────────────────────────────────────────────────────────────┘
```

---

## **Key Insights**

### **1\. Embeddings Capture Meaning, Not Just Words**

Traditional search: "tuition" doesn't match "price"  
Embeddings: "tuition" and "price" have similar meaning → similar vectors

### **2\. Pre-Computation Saves Money**

* We compute course chunk embeddings ONCE  
* Cost: 15 chunks × $0.0001 \= $0.0015 (less than a penny)  
* Without pre-computation: 15 chunks × every email × $0.0001 \= expensive\!

### **3\. Similarity Threshold Matters**

In our system:

* We ALWAYS take top 3 results (even if similarity is low)  
* In production, you might filter: "only use chunks with similarity \> 0.6"

### **4\. Dimension Count is a Trade-off**

* **More dimensions** (3,072): More accurate, more expensive, slower  
* **Fewer dimensions** (384): Faster, cheaper, less accurate  
* **1,536 dimensions**: Sweet spot for most use cases

### **5\. This is How ChatGPT Custom GPTs Work**

When you upload documents to a Custom GPT:

1. OpenAI generates embeddings for your documents  
2. When you ask a question, it finds similar chunks  
3. Feeds those chunks to GPT-4 for response

**You just built the same thing\!**

---

## **Common Questions**

### **Q: Why 1,536 dimensions? Why not 10 or 100?**

**A:** Language is complex. You need many dimensions to capture nuance.

* 10 dimensions: Can barely capture basic topics (sports vs. food)  
* 100 dimensions: Can capture general concepts (pricing vs. schedule)  
* 1,536 dimensions: Can capture subtle differences ("early bird pricing ending soon" vs. "regular pricing applies")

OpenAI tested many sizes and found 1,536 works well for most tasks.

---

### **Q: How does OpenAI create these embeddings?**

**A:** They trained a massive neural network on billions of sentences:

1. Show the model: "The cat sat on the mat" and "A feline rested on the rug"  
2. Teach it: "These mean the same thing → give them similar numbers"  
3. Show the model: "The cat sat on the mat" and "The dog ran in the park"  
4. Teach it: "These are different → give them different numbers"  
5. Repeat billions of times with all kinds of text

After training, the model learned to convert ANY text into numbers that capture meaning.

---

### **Q: Can I see the actual embeddings?**

**A:** Yes\! Open data/course-docs.json and look at any chunk's embedding field.

You'll see:

```json
"embedding": [
  0.012304682,
  -0.23456789,
  0.56789012,
  -0.34567890,
  ...
  0.89012345
]
```

**1,536 numbers\!** Each one is between \-1.0 and 1.0.

---

### **Q: What if two chunks have the same similarity score?**

**A:** We return them in the order they appear in the file. But this rarely happens \- similarity scores are decimal numbers like 0.8234719, so exact ties are uncommon.

---

### **Q: Could we use a different embedding model?**

**A:** Yes\! Options:

* **OpenAI text-embedding-3-large** (3,072 dimensions) \- more accurate, 2x cost  
* **Cohere embed-v3** \- good multilingual support  
* **Open source models** (Sentence-BERT, etc.) \- free but you host them

We chose OpenAI's text-embedding-3-small because it's the industry standard, cheap, and we're already using OpenRouter for other models.

---

### **Q: Why cosine similarity and not just subtraction?**

**A:** Cosine similarity measures **direction**, not distance.

Example:

```
Vector A: [1, 2, 3]      → points northeast
Vector B: [2, 4, 6]      → points northeast (same direction, longer)
Vector C: [-1, -2, -3]   → points southwest (opposite direction)

Cosine(A, B) = 1.0 (same direction = same meaning)
Cosine(A, C) = -1.0 (opposite direction = opposite meaning)
```

This works better for meaning because "The course is expensive" and "The course is VERY expensive" point in the same direction (both about price being high) even though one is stronger.

---

## **Try It Yourself\!**

### **Experiment 1: See Embeddings in Action**

1. Open the email agent  
2. Paste this email: "What's the tuition fee?"  
3. Watch Step 2: RAG Retrieval  
4. See which chunks scored highest (probably "Pricing" and "Payment Plans")  
5. Notice: No shared words with the chunks, but meaning matched\!

### **Experiment 2: Compare Similarity Scores**

Try these emails and compare the top 3 chunks:

**Email A:** "How much does it cost?"

* Expect: Pricing (0.9+), Payment Plans (0.8+)

**Email B:** "Do you teach RAG in depth?"

* Expect: Module 2 (0.9+), Week 4 Project (0.8+)

**Email C:** "When's the next cohort?"

* Expect: Schedule/Dates chunks (0.9+)

**Notice:** Each email retrieves DIFFERENT chunks even though you never told the system "pricing questions go with pricing chunks." The embeddings figured it out\!

---

## **Summary: The Magic of Embeddings**

**Without embeddings (keyword search):**

```
Email: "What's the tuition fee?"
Docs: "The price is $3,499"
Match: ❌ (no shared words)
```

**With embeddings (semantic search):**

```
Email: "What's the tuition fee?"
   ↓ [0.015, -0.231, 0.569, ...]

Docs: "The price is $3,499"
   ↓ [0.012, -0.234, 0.567, ...]

Similarity: 0.94 ✅
Match: YES! (similar meaning = similar numbers)
```

**This is RAG (Retrieval Augmented Generation):**

1. **Retrieval:** Use embeddings to find relevant chunks  
2. **Augmented:** Add those chunks to the prompt  
3. **Generation:** Claude writes response using ONLY those chunks

**Result:** Accurate, grounded responses that don't hallucinate.

---

**That's how embeddings power this email agent\!** 🚀

Any questions? Try experimenting with different emails and watch the similarity scores change in real-time.

[image1]: <data:image/png;base64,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>