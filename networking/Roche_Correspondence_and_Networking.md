# Roche: emails, visa position and networking (Nov 2026)

Role: **AI & Digitalisation Intern/Graduate PSD**, ref 202610-127162, Welwyn (hybrid), 12 months, ~30-50% FTE (about 12-20 hours a week), temporary contract, no visa sponsorship.
Job link: https://careers.roche.com/global/en/job/202610-127162/AI-Digitalisation-Intern-Graduate-PSD (the /cn/zh/ version also worked).

## Status (29 Nov 2026)
- CV + cover letter submitted (cvs/Sara_Qureishi_CV_Roche_AIDigitalisation.md, cvs/Sara_Qureishi_CoverLetter_Roche_AIDigitalisation.md).
- 26 Nov: invited to the video assessment, due 30 Nov 11:59 PM CET. **Submitted.** 3 questions, 180 s each (see Roche_VideoInterview_Prep.md for the questions asked and the answers).
- 26 Nov: recruiter Márta Plochmann-Rónyai (recruiting@jobalerts.gene.com) asked for visa type and expiry, because the visa must cover the whole internship. **Sara replied about 29 Nov** (text below). No answer yet. Follow up if nothing by about Thu 3 Dec.
- Main risk: a 12-month contract starting around Jan 2027 runs past the Student visa end (27 Aug 2027). The Graduate route can only be applied for after the course, so Roche may say no.
- Next stage if successful: in-person assessment centre at Welwyn with prework on an AI test case. Planned idea: an agentic support assistant for PSD's internal tool support teams (see Q10 in the prep file).

## Reply sent to Márta (final version, with suggested fixes applied)
> Dear Márta,
>
> Thank you for your email, and I apologise for my late reply.
>
> I am currently on a Student visa, which expires on 27 August 2027. I am studying for an MSc in Artificial Intelligence at Brunel University London. I finish my taught modules in January 2027 and then work on my dissertation until my course ends on 27 April 2027. My university has confirmed I can work up to 20 hours a week during term time, which fits the 30-50% FTE of this role.
> After my course I will be eligible to apply for the Graduate route, which allows 18 months of work in the UK and does not need employer sponsorship.
>
> I would really like to be part of Roche. I want to use AI where it makes a real difference to patients and science, and this role matches what I enjoy most: finding slow, manual tasks and building tools that fix them.
>
> I bring relevant experience:
> RAG and LLMs: I built a retrieval-augmented generation proof-of-concept on AWS Bedrock that answers questions from documents, and I have worked with prompt engineering and LLM integration in my MSc.
> Data and SQL: I spent about 15 months as an SAP analytics consultant at Pythian, working with business users on their data and reporting needs. I was promoted within four months.
> Machine learning: In my MSc group project I built and compared machine learning and deep learning models on environmental and public health data, using explainable AI to show what drove the predictions.
> Research in a related field: I have started work on my dissertation, which is with researchers from Brunel and the University of Southampton, the team behind BARMIE, a published pipeline that screens how chemicals interact with steroid hormone receptors. My focus will be the AI side, making chemical toxicity screening faster and easier to use.
>
> Thank you for your time and consideration.
>
> Best Regards,
> Sara Qureishi

(Sara's own draft dropped the start-date question. If Márta replies, ask for the planned start date.)

## Brunel immigration advice (written, 26 Nov 2026)
From Tania Bogdanovic, Immigration Officer, immigration@brunel.ac.uk:
- Full-time work is allowed only **after the expected course end date**, once all elements are complete, the dissertation submission is logged, and eVision shows **ECOMP** (Completed, pending award recommendation).
- Then Sara can self-serve a Confirmation of Enrolment letter from eVision to show employers she is out of term time.
- Brunel won't write a letter saying "can work full time". The employer checks this through a Right to Work check: 20 h/week in term time, full time in official vacations.
- Still on a Student visa after ECOMP: **no self-employment, no professional sport, no permanent full-time job** (no end date). Permanent roles only after switching to the Graduate route.
- Visit note (Student Hub, 26 Nov): she **cannot work full time while doing the dissertation**. Early submission usually doesn't change status, because the Assessment Office doesn't update until the dissertation deadline passes. Ask the Hub Advisers if needed, but don't plan on it.

**Use on forms:** "Available full time from late April 2027, up to 20 hours a week before that." Before 27 Apr 2027, only part-time (max 20 h) or fixed-term roles fit. Full-time January starts (e.g. Easyfairs) are not possible.

## Dissertation (for applications and interviews)
- With researchers from Brunel and the University of Southampton, the team behind **BARMIE**: Calahorro, F., Fouladi, P., Pandini, A., Khushi, M., Gaihre, Y. and Bury, N.R. (2026) "Binding Affinity Ranking at the Molecular Initiating Event (BARMIE)...", *PLOS ONE* 21(7). https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0353622 . Supervisor is a co-author.
- BARMIE is accurate but slow and compute-heavy. Sara's part is the AI side: ML/DL models for faster predictions, comparing methods, and an app. The exact topic isn't fixed yet.
- A senior's earlier dissertation in the same group: https://github.com/laksh-choithani/ToxLLM . It fine-tunes open-source LLMs (Qwen, LLaMA, Mistral, BioMistral etc., LoRA/QLoRA) to screen papers for **AHR toxicology** relevance, with a Streamlit app. Best model Qwen 2.5 7B: F1 74%, accuracy 83.5%. 166 training and 200 test papers. Its README does not mention BARMIE.
- **Honesty:** say "I've started background reading / work on my dissertation" and "my senior built X, I'm building on it". Don't claim results or "I built" until it's done.
- Improvement ideas to talk about (as plans): favour recall plus human review, show the evidence sentence for each label, active learning, smaller models.

## Rebecca Pope (UK Head of Data, Digitalisation & AI, Roche)
- 2nd connection. Mutual: Tarek. Shared group: Data Science Community.
- Probably **not** on the PSD hiring panel (PSD is a global Pharma Development team; she leads Roche UK).
- Background: PhD Clinical Neuroscience (UCL), then IBM, KPMG (Director Data Science & AI), Roche since 2021. Led the 5-year Roche and Great Ormond Street Hospital (GOSH) partnership: Clinical Insights Unit, hundreds of beds freed each month, a genomic-reports AI tool, the PICTURE cohort tool, a kidney failure prediction model, open source.
- Recent post: "the hardest part isn't the AI, it's the data engineering... more funding the plumbing".
- GOSH-Roche learnings paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC11387268/ . NLP models ran on NHS laptops for more than 2 days or crashed, genomic reports were loaded by hand, they set up an on-prem Linux sandbox, genomic data went into FHIR format, and cloud uptake and governance were hard.
- Video: "Moving from code to clinic: The GOSH-Roche data science partnership" (GOSH YouTube, QoRN49aBKIk).
- No evidence Roche uses Palantir. The NHS uses it. Don't link the two.

**InMail (final draft, send or sent by Sara):**
Subject: I'd love to help build the plumbing
> Hi Rebecca,
>
> Your post about funding "the plumbing" stayed with me. I'm doing an MSc in AI at Brunel, and I've learned the same thing from the other side: the models are the easy part. Making messy data AI-ready is the real work.
>
> That's the part I enjoy. At Pythian I worked on migrating 600+ calculation views to SAP HANA Cloud and validating them afterwards, and I'm now learning Snowflake hands-on.
>
> I've applied for the AI & Digitalisation Graduate role in PSD, and I'll be honest: I'd love to work with you and your team on exactly this kind of work, taking messy data and turning it into AI that people can trust and use. If you're open to it, I'd really value 15 minutes to hear how your team works, or any advice on where someone like me could contribute most.
>
> Thank you for sharing the GOSH journey so openly.
>
> Sara

Don't mention the visa or attach the CV. If there's no reply in 7-10 days, send one short follow-up, then stop.

**If she offers a call (15 min):** thank her, give a 30-second intro, then let her talk. Questions to pick from: data vs clinician trust at GOSH; what fixed the compute problem; which AI-lifecycle skills are missing; what to learn first in regulated AI; her move from research into industry; how the UK team works with global PSD; and last, any advice before the next stage. Close by asking who else to speak to. Send a thank-you within 24 hours.

## Pronunciation
Roche = "Rosh" (rhymes with gosh). GxP = "jee-ex-pee".
