# Roche – AI & Digitalisation Intern/Graduate PSD
## Video interview practice pack

**Deadline:** Monday 30 Nov 2026, 11:59 PM CET
**Format (reported, not confirmed):** 2–5 questions, about 30–90 s prep, about 2–3 min to answer, sometimes retakes. Aim for **about 90 seconds per answer**.
**Roche values:** Integrity, Courage, Passion. Show one per answer where it fits naturally.

> **Rules for every answer**
> - Only say what is true and what you can explain if they ask a follow-up.
> - Call the RAG project a **proof of concept**.
> - Don't mention Teqbit.
> - Say "I" for your part and "we" for the team. Credit teammates' models to them.
> - Fill in every **[bracket]** with your real detail, or drop that line.
> - Practise from keywords, not from the script. Read each answer twice, then say it in your own words.

---

## 0. Quick facts to have ready

| Topic | Your answer |
|---|---|
| Visa | Student visa until **27 Aug 2027**. After my course I'll be eligible to apply for the **Graduate route** (18 months, no sponsorship needed). |
| Course | MSc Artificial Intelligence, Brunel University London. Taught modules end Jan 2027, dissertation to **27 Apr 2027**. |
| Hours | **Up to 20 hours a week** in term time (about 50% FTE). |
| Days | [e.g. 2–3 days a week. Pick days that don't clash with your timetable.] |
| Start | [As soon as offered / January 2027. Check with Márta.] |
| Time zones | Happy to take late-afternoon or evening calls with Pacific-time colleagues (PST is 8 hours behind the UK). |
| Travel | Happy to travel up to a week once or twice a year to US/European sites. [Check whether your visa or travel documents need anything first.] |
| Office | Happy to come into Welwyn for onboarding and key office days. |

---

## 1. Tell me about yourself *(most likely first question)*

**Keywords:** MSc AI → Pythian 15 months, migration, promoted → RAG POC + ML project → BARMIE dissertation → this role

> "Hi, I'm Sara. I'm studying for an MSc in Artificial Intelligence at Brunel University London, finishing in April 2027.
> Before my Master's I spent about 15 months as an SAP analytics consultant at Pythian. I supported a migration of more than 600 calculation views to SAP HANA Cloud, with testing and validation afterwards, improved ETL processes to cut processing time by 28%, and worked directly with clients on their requirements. I was promoted within four months.
> In my MSc I've focused on applied and generative AI. I built a RAG proof-of-concept on AWS Bedrock over unstructured documents, with an evaluation loop to check answer quality, and in a group project I built and explained machine learning and deep learning models on environmental and public health data.
> My dissertation is with the Brunel and Southampton team behind BARMIE, a tool that screens how chemicals interact with hormone receptors, and I'm working on the AI side.
> This role brings all of that together: understanding what slows people down, getting data AI-ready, and building AI tools responsibly in a regulated setting. And because it's designed to fit around study, the timing works well for me."

**Don't:** read your CV in order, tell a life story, or end on "so yeah". End on the role.

---

## 2. What do you know about Roche?

**Keywords:** patients + science → AI investment (NVIDIA, investor day) → values → PSD

> "Roche is one of the biggest healthcare companies in the world, in both pharmaceuticals and diagnostics, and its medicines reach millions of patients.
> What stood out to me is how seriously Roche is investing in AI. In March 2026 it announced an AI factory with more than 3,500 NVIDIA Blackwell GPUs. At its pharma investor day in September it said around 40% of recent pipeline decisions had an AI or computational contribution, and it talked about moving towards autonomous AI labs.
> AI in discovery gets the headlines, but I like that this role works on the development side: giving PD teams time back from manual reporting and searching so medicines move faster. And the values of integrity, courage and passion matter to me, especially integrity in a regulated field."

**Sources:** [Roche, 16 Mar 2026](https://www.roche.com/media/releases/med-cor-2026-03-16) · [NVIDIA blog](https://blogs.nvidia.com/blog/roche-ai-factories-omniverse/) · [Reuters via KSL, 28 Sept 2026](https://www.ksl.com/article/51629410/roche-outlines-plans-to-move-towards-autonomous-ai-labs)
**Avoid:** quoting "80% by end-2026", because I couldn't confirm it from a strong source.

---

## 3. Why Roche, and why this role?

**Keywords:** purpose → consultant + builder → production, not demos → responsible AI → dissertation link

> "Two reasons.
> First, purpose. I want my AI work to make a real difference, and at Roche it ends up helping patients.
> Second, the role itself. It isn't only coding. It's talking to users, finding the pain points, judging what's worth building, and then building it properly. That's what I enjoyed most at Pythian, working with clients to understand what they needed. I also like that the goal is real use, with use cases going into production, not just demos.
> And I want to learn responsible AI in a regulated industry early in my career. My dissertation is in chemical toxicity screening, which is close to drug safety, so I already understand why accuracy and traceability matter."

---

## 4. Why you? What will you bring?

**Keywords:** business + technical → proof for each → learn fast → honest about limits

> "I bring a mix that fits this role.
> On the technical side, I've built a RAG proof-of-concept on AWS Bedrock, I work with SQL and Python, and I've built and explained ML and deep learning models.
> On the business side, at Pythian I worked directly with clients to turn their needs into priorities, and I supported a large migration to SAP HANA Cloud with validation afterwards. The role specifically mentions moving data from legacy systems to AI-ready architecture, and that's real experience I have.
> I learn fast: I was promoted within four months. And I'm honest about limits. If something isn't ready to scale, I'll say so, which I think matters a lot in pharma."

| They want | Your proof |
|---|---|
| RAG / LLMs | Bedrock RAG proof-of-concept, evaluation loop |
| Agent-style / conversational | Amazon Lex + Lambda chatbot (self-driven project) |
| SQL, legacy → modern data | Pythian: 600+ calculation views to SAP HANA Cloud, ETL 28% faster |
| Internal consultant | Daily client contact, requirements into priorities |
| Responsible AI | BlueDot AI Safety Fundamentals, AI Safety Collab Special Recognition |
| AWS | AWS Certified AI Practitioner, Bedrock, Lex, Lambda |

---

## 5. Walk us through an AI or ML project you built end to end

**Keywords:** problem → my parts → EDA finding → 2 models + numbers → SHAP insight → what beat me and why

> "In my MSc, a group of five of us predicted weekly respiratory infection rates in England, combining flu, RSV, hMPV and adenovirus, from air quality, weather and traffic data from 2021 to 2025.
> My parts were the data cleaning, the exploratory analysis, two models, and the interpretability.
> In the analysis I used PCA and K-means and found that seasonal patterns dominated while traffic contributed very little, which shaped our features and models.
> I built a KNN model, tuned across 48 configurations, and a 1D CNN in PyTorch. The CNN reached an R² of about 0.76 on the test set, against 0.65 for KNN.
> Then I used SHAP to explain the CNN. Winter and month mattered most, and sulphur dioxide ranked surprisingly high. I suggested it might be a stand-in for home heating in the coldest weeks, but I was clear it's a hypothesis, not proof.
> A teammate's temporal model scored higher, about 0.84, because it looked at the previous four weeks instead of one. Next time I'd build in time windows from the start."

**Follow-ups to be ready for:**
- *Why KNN?* The analysis showed seasonal clusters, so finding similar past weeks made sense. Scaling was essential because vehicle counts are around 10⁸ while SO₂ is 1–30.
- *Why a CNN on non-sequence data?* It treats the 11 features as a sequence, so filters spot features that rise together, like the pollution group in winter.
- *How did you stop leakage?* All environmental predictors were lagged one week, and the data was split by time: 182 training, 39 validation and 39 test weeks, with the test set untouched. (A teammate built the lagging. Say so.)
- *Why GradientExplainer?* The CNN uses BatchNorm, which is unstable with DeepExplainer, so I wrote a small wrapper to reshape inputs for SHAP.
- *Where did your model rank?* 7th of 9. The best was the TFT (0.94) and the TCN came third (0.84). Be open about this.
- *Did you handle missing data?* Know your own cleaning process. Say what you actually did, region by region, without overstating it.

---

## 6. Walk us through your RAG project

**Keywords:** problem → data → how it works → evaluation → what went wrong first → next step

> "I built a RAG proof-of-concept on AWS Bedrock. The idea was [what it answered questions about].
> It works in three steps: documents are split into chunks and turned into embeddings, the most relevant chunks are retrieved for a question, and the LLM answers using only those chunks.
> I added an evaluation loop to check whether answers were relevant and reliable. [How you measured the ~95% relevance on your CV: number of test questions, who judged them, what 'relevant' meant.]
> The first version [what went wrong, e.g. chunks too large or irrelevant passages retrieved], so I [what you changed].
> For a production version I'd add source citations in every answer, permission-aware retrieval, and a larger test set of real user questions."

**Fill in the brackets before Monday.** If you can't explain the 95%, say "it reached high relevance on my test questions" instead.

---

## 7. Explain RAG or AI agents to a non-technical manager *(under 60 seconds)*

> "**RAG:** Think of an open-book exam. A normal chatbot answers from memory, which can be out of date or made up. A RAG system first looks up the right pages in your own documents, then answers using those pages, and can show you where the answer came from. That makes it easier to trust and check."

> "**Agent:** A normal AI answers one question. An agent can take steps to finish a task: look something up, fill in a form, draft an email. For anything important it stops and asks a person to approve before acting."

---

## 8. Teamwork or handling disagreement

**Keywords:** five people, different topics, stuck → shared doc of pros/cons → meeting + vote → decision, smooth project → lesson

> "In my MSc group project there were five of us from different countries, and we couldn't agree on a topic. One person wanted a TfL transport project, another wanted quantum physics, and early on people weren't really talking, so we got stuck.
> I decided to get us to a decision everyone could back. Instead of arguing, I made a shared document where each person wrote the pros and cons of their idea: feasibility, available data, and what we'd learn. Then I set up a meeting to talk it through, and we voted.
> That broke the deadlock. We chose a predictive project on environmental data and public health, and because we agreed early, the project ran smoothly.
> I learned that when people disagree, making the trade-offs visible, and giving quieter people a structured way to contribute, gets a group to a good decision calmly."

---

## 9. When did you challenge something you thought wasn't right? *(Courage / Integrity)*

**Option A: the KNN result (strongest, fully backed by your report)**
> "My KNN model scored a decent 0.65 R² on the test set. But when I ran time-series cross-validation on the training data, the average R² was minus 0.7, so on earlier periods it did worse than just predicting the average.
> I could have reported only the good number. Instead I put the instability front and centre in my report, explained that the model breaks down at seasonal changes, and said the test score shouldn't be read alone.
> In pharma, a model that looks good once but isn't stable could mislead decisions, so I'd always check that before trusting a result."

**Option B: accuracy vs understanding (use only if it really happened)**
> "Some of the team focused on getting the highest score. I felt our question also asked us to explain what drives infections. [What you did: e.g. raised it, checked with the tutor.] For my models I used SHAP and permutation importance to show what they relied on, and we used that in our group comparison. I learned that the best model isn't always the one with the best number, and in pharma people need to trust and check what a model does."

---

## 10. A failure or mistake, and what you learned *(Integrity)*

Use **Q9 Option A** (KNN instability) framed as a lesson, or a RAG story if true:
> "[Early version of my RAG bot retrieved the wrong passages → I noticed because… → I changed… → lesson: test on real questions early.]"

Structure: own it in one sentence, then how you found it, what you fixed, and what you do differently now.

---

## 11. Toughest challenge / how did you get promoted?

**Keywords:** youngest, fresher, not taken seriously → reliability → prepared, clear, delivered → more responsibility, promoted in 4 months

> "When I joined Pythian I was the youngest person on the team, straight out of university, and at first I felt I wasn't taken seriously.
> I wanted to earn credibility with colleagues and clients. So I focused on being reliable: I prepared carefully, asked good questions, delivered what I promised, and communicated clearly, especially with clients.
> Over a few months that built trust. I was given more responsibility, [one example: e.g. more direct client contact or work on the HANA Cloud migration], and I was promoted within four months.
> I learned that trust is earned through consistency. How you show up every day matters more than where you start."

---

## 12. A time you worked out what users really needed before building

> "At Pythian, a client asked for [request]. Before building, I [asked what decision it was for / looked at how they used the current report]. It turned out they really needed [actual need]. So we [what you delivered], which [result]. That's how I'd approach PSD: interview users first, then build."

**You still need to fill this one in.** Use a real Pythian requirements example.

---

## 13. Something tedious you automated or improved

> "At Pythian I worked on ETL processes that were slow. [What was slow: e.g. a nightly load or a repeated transformation.] I [what you changed: e.g. pushed logic into the database, removed duplicate steps, restructured the calculation views], and processing time dropped by 28%. That freed [who] to [what]. It's the same mindset as this role: find the slow, repetitive step and fix it."

---

## 14. A time you had to prioritise competing requests

> "[Pythian example: two requests clashed → how you compared urgency, impact and effort → who you checked with → what you did first and why → outcome.]"

Method to show: urgency, impact and effort, agreeing priorities with the stakeholder, and keeping everyone informed.
**Still to write. This is the only story you're missing.**

---

## 15. Weakness when working in a team

Pick one that's real and fixable:
> "I sometimes take on too much myself instead of asking for help, because I want things done properly. In my group project I noticed I was [example]. Now I agree who owns what at the start and check in early, so problems surface sooner."

or

> "I used to be quiet in meetings when I was new, as I was at Pythian. Now I prepare one or two points beforehand so I always contribute."

---

## 16. How would you make an AI tool safe in pharma? *(Responsible AI)*

> "I'd build it in layers.
> First, Human-in-the-Loop: the AI drafts or suggests, and a person approves anything that goes into a decision or a regulated document.
> Second, transparency: answers link back to their source document, so they can be checked and audited, which matters for GxP.
> Third, the tool should know when it's unsure. In an MSc research proposal I looked at conformal prediction, which gives a measured confidence level so uncertain cases go to a human instead of being guessed.
> Fourth, security basics: approved tools only, no confidential data in public chatbots, credentials kept out of code, and access limited to what's needed.
> I've done BlueDot's AI Safety Fundamentals course, and our AI Safety Collab governance project received a Special Recognition. I also read Goodfire's work on an Alzheimer's detection model: they looked inside the model, found it relied on DNA fragment length, and turned that into a testable biomarker hypothesis. That's the kind of AI I'd want in pharma: tools people can check, not black boxes."

**Follow-ups:**
- *Conformal prediction:* gives predictions with a guaranteed coverage rate, e.g. right about 90% of the time on average.
- *Sparse autoencoders:* break a model's internal signals into features people can understand.
- *Goodfire:* model called Pleiades; signal was cfDNA fragment length; a simple model on that feature alone reached AUROC 0.78. ([Goodfire](https://www.goodfire.com/research/interpretability-for-alzheimers-detection))
- *AI Safety Collab project:* [one line: topic, what you built, who you presented to].
- *The proposal:* call it "a research proposal for my MSc module", not your dissertation.

---

## 17. How would you find a task worth automating?

> "1. Talk to the people doing the work, and measure how long the task takes today and how often errors happen.
> 2. Score each idea on value versus effort to build and maintain.
> 3. Build a small proof-of-concept on one high-value, low-effort task, using approved tools.
> 4. Measure it against the starting point.
> 5. Only then scale, with documentation and testing so others can run and maintain it."

**Example ideas** (present them as "the kind of thing I'd look for", not as known Roche projects):

| Pain point | AI idea | Human check |
|---|---|---|
| Collating status updates for leadership | Agent pulls from trackers, drafts the summary, flags missing updates | Programme lead reviews before sending |
| Meeting minutes and actions | Draft minutes from notes, log actions with owners and dates | Chair approves; owners confirm |
| Finding answers in SOPs and past decisions | RAG assistant that cites the source document | User checks the source; not used for GxP decisions |
| Requests by email in different formats | Classify, route, pre-fill the right form | Team member approves |
| Messy legacy spreadsheets | LLM-assisted mapping to a standard schema | Data owner signs off |

---

## 18. How will you fit this role around your studies?

> "My taught modules finish in January, then I'm on my dissertation until April, so I have structured time. I can commit up to 20 hours a week, [days], which fits the 30–50% FTE. I'm comfortable with some late-afternoon calls with Pacific-time colleagues, and I plan my week in advance so deadlines don't clash."

---

## 19. Where do you see yourself in 5 years?

> "Working in an AI solutions or AI product role in healthcare, someone who understands both the users and the technology, and who's taken real tools into production. This role is the right start for that, because it's exactly that mix, in a regulated industry where doing it properly matters."

---

## 20. Something not on your CV

> "I go out of my way to learn from people working in AI, not just from courses. Recently I attended an AWS hands-on workshop on connecting AI chat agents to company data, and the Quantum + AI event in London, where I spoke to people building real products. I'm also in touch with people from the European AI safety community I met through the AI Safety Collab. Those conversations show me what's actually being used in industry, and I bring it back into my projects."
> *(Optional: "I also speak French." Only add this if you're happy to be asked something in French.)*

---

## 21. Your dissertation / research (if asked)

> "I'll be working with researchers from Brunel and the University of Southampton, the team behind BARMIE, a published pipeline that screens how chemicals interact with steroid hormone receptors across many species. BARMIE is accurate but slow and compute-heavy. My focus is the AI side: making toxicity screening faster and easier to use. A previous student in the group built a pipeline that fine-tunes open-source LLMs to screen toxicology papers; his best model reached 74% F1. I've started background reading and I'll be building on that work."

**Improvement ideas to mention (as plans):**
- Favour recall, so fewer relevant papers are missed, and have a human review what's flagged.
- Have the model show the evidence sentence for each label, which makes it auditable.
- Use active learning, so experts label the papers the model is least sure about.
- Smaller models are cheaper and faster. His 7B model beat the 26–32B ones.

**Don't say** "I built" any of this yet. BARMIE paper: Calahorro et al. (2026), *PLOS ONE* 21(7).

---

## 22. Technical questions (live round or Phase III, possibly one in the video)

| Question | Points to cover |
|---|---|
| **Build an assistant over PSD documents and SOPs?** | Chunk documents with metadata, embeddings, hybrid search plus reranking, answers cite sources, respects document permissions, evaluated on real user questions |
| **What makes a workflow agentic? When not to use an agent?** | The LLM plans and calls tools in a loop. Use plain automation when the steps are fixed. Add step limits, guardrails, and human approval before anything is written or sent |
| **What is MCP?** | Model Context Protocol: an open standard for connecting AI apps to tools and data. Build a connector once and reuse it. Use service accounts with least privilege. *Honest line: "I haven't built with MCP yet. It's the next thing I'm learning."* |
| **Agent pulling data from Snowflake safely?** | Read-only service account, parameterised queries, only the columns needed, no credentials in code (vault or environment variables), log queries |
| **How do you know your LLM tool works?** | A test set of real examples, checks for accuracy and faithfulness to the source, human review, re-test whenever the prompt or model changes |
| **Prepare messy spreadsheets and PDFs for AI?** | Standard schema, clean and de-duplicate, a data dictionary, keep each record traceable to its source (like the validation after the HANA migration) |
| **Paste internal data into a public chatbot?** | No. Approved tools only, human-in-the-loop, flag the risk and escalate |
| **What is GxP?** | Good Practice rules (GMP, GCP, GLP). Regulated systems need validation, audit trails and data integrity (ALCOA+: attributable, legible, contemporaneous, original, accurate). Keep early tools out of GxP decisions until validated |
| **Personal or confidential data?** | GDPR basics. Anonymisation (can't be reversed) vs pseudonymisation (can be with a key). Access controls, secrets never in Git |
| **AI coding tools (Copilot, Claude Code)?** | Generate, then read every line, test it, commit with Git and clear documentation. *Your group report declares Copilot use, so that's a true example.* |
| **JavaScript / Apps Script / Snowflake?** | Be honest: "My strongest are Python and SQL. I've done hands-on Snowflake work [only if true], and Apps Script is next. The logic carries over." |

---

## 23. Pharma R&D in two minutes

- **Stages:** discovery, then preclinical, then **Phase I** (safety), **Phase II** (dose and early efficacy), **Phase III** (large confirmatory trials), then regulatory submission and launch.
- **PD (Pharma Development)** is Roche's development side, covering the later stages.
- **Typical functions:** clinical operations, regulatory affairs, safety, technical development, portfolio and programme management.
- All of them produce heavy reporting, document and coordination work, which is what PSD wants to automate.

---

## 24. Questions to ask them (live round; pick 2–3)

- What would success look like at 6 and 12 months? Which use cases are top of the list?
- How is the PSD AI Squad organised, and who would I work with day to day?
- Which platforms are approved for building agentic tools, and how does a proof-of-concept move into production at Roche?
- How do you measure the value of an automation: time saved, quality, adoption?
- How does the team work across time zones, especially with US Pacific colleagues?

---

## 25. Checklist

**Before recording**
- [ ] Fill every [bracket], especially Q6 (RAG), Q12, Q13 and Q14
- [ ] Say Q1, Q3, Q5 and Q16 out loud and time them at about 90 s
- [ ] Record one practice answer on your phone and watch it back
- [ ] Do the platform's practice question; test camera, mic and internet
- [ ] Re-read the job description and your cover letter

**Setup**
- [ ] Quiet room, light in front of you, plain background
- [ ] Camera at eye level, laptop plugged in, notifications off, phone silent
- [ ] Teal top, black blazer, beige hijab
- [ ] Sticky note of keywords under the camera. Never read a script
- [ ] Water nearby

**Delivery**
- [ ] Use the prep time to jot three words: point, example, result
- [ ] Look at the lens, not your face
- [ ] Pause before starting, speak a little slower, smile at the start and end
- [ ] Save retakes for a real stumble

**After**
- [ ] Write down every question asked, for the next rounds
- [ ] Start thinking about a Phase III AI test case (see the ideas in Q17)
