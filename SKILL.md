---
name: ai-resume-matcher
description: Screen and rank PDF resumes against a job description for recruiters and hiring managers, and produce a shortlist of the best candidates with strengths, gaps, and interview questions. Also works for job seekers: score one resume against job openings found with Agensi job-search tools. Combines the agent's own reading of each resume with bundled Python scorers (sentence-embedding cosine similarity, TF-IDF keywords, optional Groq Llama 3.1, weighted hybrid). Use this skill whenever the user shares resumes or CVs, wants to rank, shortlist, screen or compare candidates for a role, asks how well a resume fits a job description, or wants jobs matched to a resume, even if they do not mention scoring.
---

# AI Resume Matcher

## 1. Overview

This skill pairs **the agent's reading and reasoning** with a **bundled Python scoring engine**. It has two modes:

| Mode | Question it answers | Inputs |
|---|---|---|
| **Recruiter (primary)** | "Which of these candidates best fits this job?" | Many PDF resumes + one job description |
| **Job seeker** | "Which jobs fit this resume, and what am I missing?" | One PDF resume + a job description, or jobs found with Agensi tools |

| Job | Done by |
|---|---|
| Read each resume; extract skills, experience, education | The agent (from raw PDF text) |
| Judge fit 0-100 with a fixed rubric | The agent |
| Compute similarity, keyword, and experience components; blend and rank | `scripts/score_resume.py`, which calls the unmodified matchers in `app/` |
| Strengths, gaps, interview questions, final report | The agent |
| (Job-seeker mode only) Find openings | Agensi job-data tools |

The Python code scores only. It does not extract names or skills, search for jobs, or write reports. Do not claim it does.

```mermaid
flowchart TD
    A([User request]) --> M{Mode}

    M -->|Recruiter| R1[Collect JD + resume PDFs]
    R1 --> R2[Read all resumes<br/>--resumes folder --extract-only]
    R2 --> R3[Agent rates each candidate 0-100<br/>writes gpt.json]
    R3 --> R4[score_resume.py --resumes ... --jd ...<br/>--method hybrid --gpt-scores gpt.json]
    R4 --> R5[Ranked shortlist<br/>optional ZIP of top N PDFs]
    R5 --> R6[Report: strengths, gaps,<br/>interview questions]

    M -->|Job seeker| J1[Read the resume]
    J1 --> J2{Job descriptions<br/>supplied?}
    J2 -->|no| J3[quote_tool then run_tool<br/>Agensi job tools -> jobs.json]
    J2 -->|yes| J4
    J3 --> J4[Agent rates each job 0-100<br/>score_resume.py --jobs]
    J4 --> J5[Ranked jobs + skill gaps<br/>+ resume advice]
```

## 2. Requirements

- Python 3.11+ (the repo pins 3.11.4) and `pip install -r requirements.txt`. The install is large because `sentence-transformers` pulls in PyTorch; warn the user before installing.
- `cosine` and `hybrid` download the `sentence-transformers/all-mpnet-base-v2` model (about 420 MB) from Hugging Face on first use and need internet access. Tell the user.
- **No Groq key is needed in the default workflow.** The LLM-judgment component is supplied by the agent via `--gpt-scores` or `--gpt-score`. A `GROQ_API_KEY` in `.env` is needed only if the user explicitly chooses the legacy `gpt` method, or `hybrid` without agent scores.
- Job-seeker mode with job search also needs the agent connected to Agensi's MCP server and a balance that covers tool calls (section 9). Recruiter mode needs no paid tools.
- `spacy` is in `requirements.txt` but unused by the code; skip the spaCy model download. Node and `package.json` are not needed.

## 3. Installation

```bash
pip install -r requirements.txt
```

Only if the user opts into Groq scoring: `cp .env.example .env` and set `GROQ_API_KEY=...` (free key at https://console.groq.com). Never print, log, or commit an API key.

## 4. Input

**Recruiter mode**
1. **Job description**: pasted text or a `.txt`/`.pdf`/`.docx` file. If it lacks must-have requirements, minimum years, or education needs, ask once.
2. **Resumes**: a folder of PDFs or a list of PDF files. Text-based PDFs only; DOCX resumes are not supported.
3. **Shortlist size** (default 5) and whether the user wants a ZIP of the top PDFs.

**Job-seeker mode**
1. One text-based PDF resume.
2. A job description, or search preferences: target title, location, experience level, remote or onsite.

**Disclosures before running anything**
- `cosine` and `hybrid` download a model from Hugging Face on first run.
- Resumes are read by the agent. Process them only on this machine and with this agent; do not send them to other services.
- `gpt`, or `hybrid` without agent scores, sends the cleaned resume and job text to the Groq API. Use only with explicit consent and the user's own key.
- Job search (job-seeker mode) calls paid Agensi tools. Quote first (section 9).

## 5. Resume parsing

Read the raw text of the resumes:

```bash
python scripts/score_resume.py --resumes ./cvs --extract-only      # recruiter mode: every resume
python scripts/score_resume.py --resume cv.pdf --extract-only      # job-seeker mode
```

For each candidate extract only what is in the text: name, education, technical skills, work history (roles, dates, years), projects, certifications.

Rules:
- If a field is missing, write "Not stated". Never infer or invent.
- Use the **raw** text for extraction. The scoring pipeline's `clean_resume_text` lowercases everything and strips emails, phone numbers, URLs, and non-ASCII characters.
- Files that cannot be read appear under `skipped` with a reason (corrupt PDF, empty text from a scanned image, not a PDF). List them in the report; never silently drop a candidate.

## 6. Matching

### Recruiter mode (many resumes, one job description)

1. For each candidate, give a **0-100 judgment** against the job description using this rubric: relevance of skills to the role, match of years of relevant experience, relevant education or certifications, coverage of the role's specific terms and tools. Judge only job-relevant evidence (see section 11). Keep a one-line justification per candidate for the report.
2. Save the judgments as `gpt.json`, keyed by file name: `{"alice.pdf": 88, "bob.pdf": 35}`.
3. Score and rank everyone in one run:

```bash
python scripts/score_resume.py --resumes ./cvs --jd jd.txt --method hybrid --gpt-scores gpt.json --top-n 5 --zip shortlist.zip
```

Output is JSON: ranked `results` (file name, score, components, reason), `skipped` files, and `shortlist_zip` when requested. Omit `--top-n` to rank everyone. `--resumes` accepts files and folders (PDFs only, folders are not searched recursively).

### Job-seeker mode (one resume, one or many jobs)

```bash
python scripts/score_resume.py --resume cv.pdf --jd jd.txt --method hybrid --gpt-score 72      # one job
python scripts/score_resume.py --resume cv.pdf --jobs jobs.json --method hybrid               # many jobs
```

`jobs.json` is a list of `{"title","company","location","url","description","gpt_score"}`. Rate each job 0-100 with the same rubric and put it in `gpt_score`. Use `--jd -` to read job text from stdin.

### What each method does

| Method | What the code actually does | Needs Groq |
|---|---|---|
| `hybrid` | `0.4 x GPT + 0.3 x cosine + 0.3 x keyword`, then +5 or -5 for experience, clamped to 0-100. GPT = the agent's score, or Groq | Only without agent scores |
| `cosine` | Sentence-embedding cosine similarity (x100), +5 if resume years >= JD years, -5 if lower, +3 if word overlap > 20%, clamped | No |
| `keyword` | Overlap of top-20 TF-IDF terms | No |
| `gpt` | Groq `llama-3.1-8b-instant`, temperature 0.2; score, four sub-scores, reason | Yes |

### Interpreting scores

- Report scores exactly as returned. Never adjust or invent a score. Label the GPT component as the agent's own assessment.
- A `"warning"` field, or `score: 0` with a reason beginning "HTTP Error", "Request Error", "Failed to parse", or "Unexpected error", means a call **failed**; it is not a real zero.
- **`keyword` is weak.** It compares two documents only, so it saturates near the top for almost any pair (in testing, a Java developer scored 95 against a Python role). It carries 30% of `hybrid` and inflates every hybrid score. Trust the relative order and the agent's judgment more than the absolute number, and say so in the report. Use `--method cosine` if a cleaner similarity signal is wanted.
- Scores are comparable within one run only, not across different job descriptions or methods.
- Years of experience come from a regex over "N years" phrases and can misread; verify against the raw resume for anyone near a cutoff.
- Differences under about 5 points are ties; break ties on the agent's evidence, not the decimals.

For methodology details and known inconsistencies in the repo, read `references/matching_methodology.md`.

## 7. Candidate analysis

For each shortlisted candidate (recruiter mode) or each job (job-seeker mode), list:

- **Matching skills** (in both the resume and the job description)
- **Missing skills** (required, absent from the resume)
- **Experience fit** (years, seniority, relevant roles)
- **Education and certification fit**
- Recruiter mode: **3-4 interview questions** that probe the gaps or verify strong claims
- Job-seeker mode: **concrete resume improvements** tied to the missing items

Base every point on the resume and job text. If the job description is vague, say the analysis is limited.

## 8. Final report

### Recruiter template

```
## Role
<job title / short summary of requirements used>

## Ranked candidates
| # | Candidate (file) | Score | Experience | Key strengths | Main gaps |
|---|------------------|-------|------------|---------------|-----------|

### 1. <Name> (<file>.pdf) - <score>
- Why they rank here: <evidence from the resume>
- Matching skills: ...   Missing skills: ...
- Experience / education fit: ...
- Questions to ask: 1) ... 2) ... 3) ...

## Not scored
<files that could not be read, with reasons>

## Notes
Method used (hybrid; GPT component = agent's assessment), keyword-score caveat, shortlist ZIP path if created.
```

### Job-seeker template

```
## Candidate
Name / Education / Experience / Skills

## Ranked matches
| # | Job title | Company | Location | Score | Method |
### 1. <Job>, <Company>
- Score, matching skills, missing skills, why, apply URL (exactly as returned by the tool)

## Recommendations
2-4 prioritized resume improvements
```

State limitations: failed or skipped files, vague job description, any consent not given.

## 9. Optional: job search with Agensi tools (job-seeker mode)

Agensi tools run on Agensi's keys; the buyer's agent calls them over MCP and the buyer pays per call from their Agensi balance. The Python code never calls them. Use only the job-search tools actually attached to this skill and available in the session; read each tool's input schema and do not guess names or parameters.

Typical job-data tools and listed starting prices (the live quote is authoritative): Google Jobs postings for a query and location (about $0.0195 per call), Crawl4AI Search Indeed Jobs (about $0.0002), Built In Search tech jobs and Get job detail (about $0.013 each), Indeed Search jobs (about $0.13) and Get job detail (about $0.026).

1. **Quote before running** with `quote_tool` for the planned calls, tell the user the total, and proceed only with approval. Keep the number of detail calls small (5-10 jobs).
2. Run with `run_tool`; use `check_job` for long-running calls. Failed runs cost nothing; report failures instead of retrying silently.
3. Save results as `jobs.json` (title, company, location, url, description). Use a detail tool when the search result lacks a full description.
4. Report exactly what the tools returned. Never fabricate listings, salaries, companies, or URLs.

If Agensi tools are not connected or the balance is too low, say so, point to https://www.agensi.io/docs/mcp-setup, and offer to score against job descriptions the user pastes.

## 10. Error handling

| Situation | Response |
|---|---|
| Not a PDF / DOCX resume | Only PDF is supported; skip it and list it under "Not scored" |
| Corrupt PDF | Report the file and reason; ask for a re-export |
| Empty text (scanned image) | OCR is unsupported; ask for a text-based PDF |
| No job description | Ask the user to paste one (recruiter mode cannot run without it) |
| `GROQ_API_KEY not found` | `gpt`/legacy `hybrid` need the key; use agent scores (`--gpt-scores`) or `cosine` |
| `--gpt-scores` missing a file | Add the missing entries, or pass `--gpt-score` |
| Groq HTTP or network error | Show the reason; retry once; otherwise fall back and say so |
| `Missing dependency` | `pip install -r requirements.txt` |
| First `cosine` run slow or failing | The embedding model is downloading (needs internet, about 420 MB) |
| Agensi tools not connected / balance low / quote too high | Explain, link the setup guide, reduce calls or use pasted job descriptions |

## 11. Rules

- **Fair screening.** Judge only job-relevant evidence: skills, experience, education relevant to the role. Do not use or infer name, gender, age, ethnicity, nationality, religion, marital or family status, health, photo, or address to score or rank. Mention such details in a report only if the user asked for them.
- **Decision support, not a verdict.** Scores can reflect resume formatting and wording more than ability. Recommend that a human reviews every shortlist and every rejection. Automated hiring tools are regulated in some places (for example under NYC bias-audit rules and the EU AI Act), so remind users to follow the rules that apply to them.
- **Privacy.** Resumes are personal data. Process them locally, do not upload them anywhere without the user's permission, and do not repeat contact details unless asked.
- Never expose API keys.
- Network use is limited to Hugging Face (one-time model download), Agensi tools (job-seeker mode), and Groq only if the user opts in. Do not add other network calls.
- Preserve the original Python matchers in `app/`. Do not edit them to change scores; add new code beside them.
- Never fabricate candidate information, job listings, or scores.
