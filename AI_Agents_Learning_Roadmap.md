# AI Agents Learning Roadmap

From core concepts to a working, shippable agent — a 4-6 week free curriculum.

**Total estimated time:** ~20-30 hours of course content spread over 4-6 weeks, plus your ship-it project.
All course content is free; only optional certificates (e.g. Hugging Face) carry a cost and are not required.

| Step | Course | Time | Cost |
|---|---|---|---|
| 1 | Andrew Ng — Agentic AI (DeepLearning.AI) | ~3-5 hrs | Free (beta) |
| 2 | Google x Kaggle — 5-Day AI Agents Intensive | ~8-10 hrs / 5 days | Free |
| 3 | Hugging Face — AI Agents Course | ~3-6 hrs | Free to audit |
| 4 | DeepLearning.AI orchestration + short courses | ~2-4 hrs | Free |
| 5 | Ship-it project (your own build) | 1-2 weeks | Free |

---

## ☐ STEP 1: Andrew Ng's Agentic AI Course
**Timeline:** Week 1, Days 1-2 — ~3-5 hours total

**Goal:** Build the mental model before touching any framework. This course teaches the four design patterns that show up in nearly every agent system, so everything in the later steps clicks faster.

**What you'll cover**
- [ ] Reflection — how agents critique and improve their own output
- [ ] Tool Use — calling external functions/APIs to extend what the model can do
- [ ] Planning — breaking a goal into ordered steps
- [ ] Multi-Agent collaboration — multiple agents working together on a task (your first taste of orchestration, deepened later in Step 4)

**Action items**
- [ ] Find & enroll: search "Agentic AI DeepLearning.AI Andrew Ng" — course is free during beta
- [ ] Watch all modules once, then redo the hands-on notebooks yourself without copy-pasting
- [ ] Keep a short note/doc summarizing each of the 4 patterns in your own words

**✅ Done when:** you can explain all 4 patterns from memory, no notes.

---

## ☐ STEP 2: Google x Kaggle — 5-Day AI Agents Intensive
**Timeline:** Week 1-2, Days 3-7 — ~1-2 hrs/day, 5 days (or self-paced)

**Goal:** Hands-on, end-to-end build using Google's Gemini + ADK stack. You'll recognize the patterns from Step 1 as they get implemented for real, and finish with a portfolio-worthy capstone project.

**Curriculum**
- [ ] Day 1: Introduction to Agents & Vibe Coding — natural language as the programming interface
- [ ] Day 2: Agent Tools & Interoperability — APIs, code execution, agent-to-agent communication
- [ ] Day 3: Context Engineering — sessions, skills, and long-term memory
- [ ] Day 4: Quality & Security — testing, guardrails, threat protection
- [ ] Day 5: Prototype to Production — scaling and observability

**Action items**
- [ ] Register on Kaggle (verify phone number in profile settings) and create a Google AI Studio account
- [ ] Join live (Discord + daily YouTube AMAs) OR do it self-paced via the Kaggle Learn guide
- [ ] Complete the Kaggriculture capstone — build & deploy an agent to manage resources in the farming simulation
- [ ] Push your capstone code to a public GitHub repo with a short README

**✅ Done when:** capstone is submitted and the repo is public.

---

## ☐ STEP 3: Hugging Face — AI Agents Course
**Timeline:** Week 2-3 — ~3-6 hours

**Goal:** Broaden out from the one framework you've now seen deeply (Google's). This course walks the same core ideas through smolagents, LangGraph, and LlamaIndex side by side — this is where "framework-agnostic" understanding actually solidifies.

**What you'll cover**
- [ ] Unit 1: Agent fundamentals (recap/reinforce what you already know)
- [ ] Units 2-4: Deep dives into smolagents, LlamaIndex, and LangGraph
- [ ] Final unit: a small hands-on project combining what you've learned

**Action items**
- [ ] Audit the course for free (skip the paid certificate — it adds no extra content)
- [ ] For each framework section, rebuild one small example from Step 2's capstone idea using that framework
- [ ] Note down what felt easier/harder in each framework, and why

**✅ Done when:** you've rebuilt at least one mini-agent in 2 of the 3 frameworks covered.

---

## ☐ STEP 4: DeepLearning.AI Short Courses (incl. Orchestration deep-dive)
**Timeline:** Week 3-4 — ~2-4 hours

**Goal:** Targeted depth pass. Multi-agent orchestration — agents coordinating with sub-agents — gets only light coverage in Steps 1-3, so this step is where you should deliberately go deeper on it.

**Required (if orchestration is a goal — treat as mandatory)**
- [ ] "Multi-AI Agent Systems with CrewAI" — dedicated orchestration course: a researcher agent gathers data, an analyst agent interprets it, a writer agent produces the report
- [ ] Pay attention to: how a parent/manager agent delegates to sub-agents, how results get passed back up, and how failures in one sub-agent are handled

**Optional add-ons (pick 1 based on interest)**
- [ ] "Build an agent from scratch, then with LangGraph" — see exactly what a framework abstracts away (also models multi-agent state graphs explicitly)
- [ ] "Long-Term Agentic Memory with LangGraph" — agents that remember across sessions

**Action items**
- [ ] Complete the CrewAI orchestration course in full
- [ ] Rebuild its example with a different team of 2-3 sub-agents on a topic you care about
- [ ] Add 1 optional course based on what excited you most in Steps 1-3

**✅ Done when:** you can explain how a manager agent delegates to sub-agents and handles their results/failures.

---

## ☐ STEP 5: Ship-It Project — Build & Deploy Something Real
**Timeline:** Week 4-6 — 1-2 weeks

**Goal:** This is the step that turns "I understand agents" into "I built an AI app." Take a small real problem, wrap your agent in a usable interface, and actually deploy it somewhere live.

**Suggested build**
- [ ] Pick one real (small!) problem you actually want solved — not a toy tutorial example
- [ ] Design it as a small multi-agent system (e.g. a researcher agent + a writer agent) rather than one single agent — this cements orchestration skills better than any course
- [ ] Reuse the agent logic from your Kaggriculture capstone or HF mini-projects as the backend
- [ ] Add a simple UI: Streamlit or Gradio (20-30 lines of Python, no frontend experience needed)
- [ ] Deploy it somewhere live: Streamlit Community Cloud, Hugging Face Spaces, or Vercel/Cloud Run

**What you'll pick up naturally here**
- [ ] Basic error handling & rate limit management
- [ ] Cost awareness when calling LLM APIs repeatedly
- [ ] The gap between "works in a notebook" and "works when someone else clicks the link"

**✅ Done when:** you can send a working link to a friend and it works without you babysitting it.
