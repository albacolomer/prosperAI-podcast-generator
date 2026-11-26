# ProsperPod
 
A personalised AI news podcast. You pick your topics, a tone and a schedule. ProsperPod finds the stories that matter to you, checks them against real sources and turns them into a 9-minute episode you can play in the browser.
<p align="center">
  <img src="https://github.com/user-attachments/assets/7c2d57ce-fd3a-47ed-8e34-9b44edcb7d8f" width="1275" height="670" alt="Home" />
  <img src="https://github.com/user-attachments/assets/105431e2-2a49-43b6-8b66-36cfe745ef3a"  width="1270" height="667" alt="Dashboard" />
</p>  


## The hard part: trust
 
Making audio from news is easy. Making a news podcast you can trust is the hard part. A podcast that invents a fact or a quote is worse than no podcast at all, so most of the architecture exists to keep the script factual by design.
 
## How an episode is made
 
```text
News ──► Rank ──► Research ──► Plan ──► Write ──► Validate ──► Audio
GNews    GPT-5    Tavily +     GPT-5    GPT-5.5   code + AI    ElevenLabs
         mini     GPT-5 mini   mini               review
```
 
Every stage runs for real, end to end. The stronger model is only used for writing, where listeners notice quality most. Every model can be changed with environment variables.
 
## Key decisions
 
- **A staged pipeline, not one big prompt.** Each stage has one job and its own validated input and output. When quality drops, I can see which stage caused it.
- **The writer only sees verified evidence.** Quotes must match the source word for word, and every fact is referenced by ID. The writer has no way to use material that wasn't approved.
- **Never trust model output directly.** Every LLM call uses strict JSON-schema output, which is re-validated in code with Zod. IDs, rankings and counts are recalculated on the server.
- **A validator that can't block on guesses.** The AI reviewer can only block a script if the passage it flags actually appears in it. Everything else becomes a warning.
- **Fixed 9-minute episodes.** A deliberate scope cut: it keeps every script under the ElevenLabs single-request limit and removes a whole tuning dimension.
📄 Full write-up, including what's real vs. simplified and the path to production: **[solution.md](solution.md)**
 
## Features
 
- Onboarding: topics, tone, language and delivery schedule
- Episode list with an in-browser player
- Scheduling with due times, locking and retries
- Usage dashboard (runs on mock data, clearly labelled in the UI)
- Debug view to inspect each pipeline stage
## Tech stack
 
**Frontend:** React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, Recharts
**Backend:** TypeScript serverless-style handlers (Vercel), Zod
**AI and data:** OpenAI, Tavily, GNews, ElevenLabs
**Testing:** Vitest and Testing Library, with 65 test files across the pipeline and UI
 
## Run it locally
 
```bash
git clone https://github.com/albacolomer/prosperAI-podcast-generator.git
cd prosperAI-podcast-generator
npm install
cp .env.example .env.local   # add GNews, OpenAI, Tavily and ElevenLabs keys + a voice id
npm run dev
npm test
