---
name: ai-resume-matcher
description: Analyze PDF resumes, extract candidate details and skills, find relevant job openings with the job-search tools available in the session, score resume-to-job compatibility using the bundled Python matchers (Groq Llama 3.1, sentence-embedding cosine similarity, TF-IDF keywords, weighted hybrid), identify skill gaps, and produce a ranked match report. Use this skill whenever the user shares a resume or CV, asks how well a resume fits a job description, wants jobs matched to a candidate, or asks to rank or shortlist candidates, even if they do not mention scoring.
---

# AI Resume Matcher

## 1. Overview

This skill pairs **Claude's reading and reasoning** with a **bundled Python scoring engine**.

| Job | Done by |
|---|---|
| Read the resume, extract name, education, skills, experience, projects | Claude (from raw PDF text) |
| Find job openings | Job-search tools available in the session (see section 6) |
| Compute a numeric compatibility score | `scripts/score_resume.py`, which calls the unmodified matchers in `app/` |
| Skill-gap analysis, advice, final report | Claude |

The Python code only scores. It does **not** extract names, skills, or education, and it has no job-search or report generator. Do not claim it does.

```mermaid
flowchart TD
    A[User provides PDF resume] --> B[Extract raw text<br/>score_resume.py --extract-only]
    B --> C{Text found?}
    C -->|no| E1[Report: empty or scanned PDF<br/>ask for a text-based PDF]
    C -->|yes| D[Claude extracts candidate profile]
    D --> J{Job description<br/>supplied?}
    J -->|yes| M
    J -->|no| S[Search jobs with available tools<br/>using skills, title, location]
    S --> M[Score resume vs each job<br/>score_resume.py --method ...]
    M --> G[Skill-gap analysis]
    G --> R[Ranked report]
```

## 2. Requirements

- Python 3.11+ (the repo pins 3.11.4)
- `pip install -r requirements.txt`
- **`GROQ_API_KEY` in a `.env` file at the skill root.** Required even for `cosine`, because `app/main.py` imports the Groq module at startup, and that module raises an error without the key. Using `scripts/score_resume.py` with `--method keyword` or `--method cosine` avoids this, since it imports each matcher lazily.
- `cosine` and `hybrid` download the `sentence-transformers/all-mpnet-base-v2` model (about 420 MB) on first use and need internet access.
- The `spacy` package is listed in `requirements.txt` but is **not used** by the code. Skip `python -m spacy download` unless the user has added spaCy features.
- Node and `package.json` are not needed.

## 3. Installation

```bash
pip install -r requirements.txt
cp .env.example .env        # then set GROQ_API_KEY=... (free key: https://console.groq.com)
```

Never print, log, or commit the API key. If a user pastes one into chat, use it only for the `.env` file.

## 4. Input

Ask for (or confirm) the following before scoring:

1. **Resume**: a text-based **PDF**. DOCX resumes are not supported by the parser.
2. **Target**: a job description (paste, `.txt`, `.pdf`, or `.docx`), or search preferences if the user wants jobs found: preferred title, location, experience level, industry.
3. **Method**: default to `hybrid` when a Groq key exists, otherwise `keyword` or `cosine`.
4. **Consent notice**: `gpt` and `hybrid` send the cleaned resume and job text to the Groq API. Tell the user this and get a clear yes before using those methods. Without consent, use `cosine` or `keyword`, which run locally.

## 5. Resume parsing

Get the raw text:

```bash
python scripts/score_resume.py --resume path/to/cv.pdf --extract-only
```

Then extract only what is actually in the text: name, contact-independent summary, education, technical skills, work experience (roles, dates, years), projects, certifications.

Rules:
- If a field is missing, write "Not stated". Never infer or invent.
- Use the **raw** text for extraction. The scoring pipeline's `clean_resume_text` lowercases everything and strips emails, phone numbers, URLs, and non-ASCII characters, so names and contacts are lost there.
- Empty output means a scanned or image-only PDF. OCR is not supported; ask for a text-based PDF.

## 6. Job search

Use the job-search tools that are actually available in this session (for example Indeed, Google Jobs, or a platform job-search tool). Do not assume a specific tool name or parameter set: read each tool's schema and use its real parameters.

- Build queries from the extracted skills, target title, experience level, location, and industry.
- Run several focused queries instead of one broad one.
- For each result, keep only what the tool returned: title, company, location, description, required skills, experience requirement, original listing URL.
- Never fabricate listings, companies, salaries, or URLs. If no tool is available or a search fails, say so and offer to score against job descriptions the user pastes.
- Respect tool pricing or approval prompts; ask the user before any paid or consent-gated call.
- Feed each job's description text into the matcher as the job description.

## 7. Matching

```bash
python scripts/score_resume.py --resume cv.pdf --jd jd.txt --method hybrid
```

The script prints one JSON object. `--jd -` reads the job description from stdin, which is handy for job text returned by a search tool.

| Method | What the code actually does | Needs Groq |
|---|---|---|
| `gpt` | Groq `llama-3.1-8b-instant`, temperature 0.2. Returns `score`, `skills_match`, `experience_match`, `education_match`, `keyword_match`, `reason` | Yes |
| `cosine` | Sentence-embedding cosine similarity (x100), +5 if resume years >= JD years, -5 if lower, +3 if word overlap > 20%, clamped to 0-100 | No |
| `keyword` | Overlap of the top-20 TF-IDF terms of resume and JD. Crude on short texts, where the score can saturate near 100 | No |
| `hybrid` | `0.4 x GPT + 0.3 x cosine + 0.3 x keyword`, then +5 or -5 for experience, clamped to 0-100 | Yes |

Interpretation rules:
- Report scores exactly as returned. Never round up, adjust, or invent a score.
- `"warning"` in the output, or `score: 0` with a reason beginning "HTTP Error", "Request Error", "Failed to parse", or "Unexpected error", means the call **failed**. It is not a real zero. Say so and retry or switch method.
- In `hybrid`, a failed GPT call silently contributes 0 and drags the blend down. Check the reason text before ranking.
- LLM scores vary run to run. Treat differences under about 5 points as ties.
- Experience years come from a regex over the text ("N years"). It can misread; sanity-check against the raw resume.

For methodology details and known inconsistencies in the repo, read `references/matching_methodology.md`.

## 8. Skill-gap analysis

For each scored job, compare the candidate profile with the job description and list:

- **Matching skills** (present in both)
- **Missing skills** (required by the job, absent from the resume)
- **Experience fit** (years and relevant roles)
- **Education and certification fit**
- **Concrete improvements**: specific, realistic steps (a project to build, a certification to earn, a resume rewording), tied to the missing items

Base every point on the resume text and job text. If the job description is vague, say the gap analysis is limited.

## 9. Final report

Rank jobs by score, highest first.

```
## Candidate
Name / Education / Experience summary / Extracted skills

## Ranked matches
| # | Job title | Company | Location | Score | Method |
|---|-----------|---------|----------|-------|--------|

### 1. <Job title>, <Company>
- Score: NN (method; note any component scores)
- Matching skills: ...
- Missing skills: ...
- Why: <the scorer's reason, paraphrased>
- Apply: <URL returned by the tool>

## Recommendations
2-4 prioritized actions to improve the profile
```

State the method used and any limitations (failed calls, vague JD, failed or skipped Groq consent).

## 10. Error handling

| Situation | Response |
|---|---|
| Not a PDF / DOCX resume | Explain only PDF is supported; ask for a PDF |
| Corrupt or invalid PDF | Report the script's error; ask for a re-export |
| Empty text (scanned PDF) | Explain OCR is unsupported; ask for a text-based PDF |
| No job description and no search tool | Ask the user to paste one |
| `GROQ_API_KEY not found` | Explain `gpt`/`hybrid` need the key in `.env`; offer `cosine` or `keyword` |
| Groq HTTP or network error | Show the reason; retry once; otherwise fall back and say so |
| `Missing dependency` | Run `pip install -r requirements.txt` |
| First `cosine` run is slow or fails | The embedding model is downloading; needs internet and about 420 MB |
| Job-search tool fails | Report it; never make up listings |

Explain errors in plain language and suggest the next step.

## 11. Rules

- Protect personal data. Do not share resume contents beyond what the chosen method needs, and do not upload resumes anywhere without the user's permission.
- Never expose API keys.
- Preserve the original Python matchers in `app/`. Do not edit them to change scores; add new code beside them instead.
- Never fabricate candidate information, job listings, or scores.
- Resume screening can affect people's livelihoods. Present scores as decision support, not a verdict, and remind users that automated scores can reflect resume formatting more than ability.
