---
name: aeo-spotlight-agent
description: Run your AEO Spotlight account as an agent — check which questions AI answers without you, pick the most useful suggested topic, draft a page from real sources, fact-check it and propose it for publishing (a person approves). Use when the user asks to "run my AEO", "do today's AEO work", "check my AI visibility suggestions", or to draft/verify/propose a page in AEO Spotlight.
---

# AEO Spotlight agent

AEO Spotlight monitors how AI engines (ChatGPT, Gemini, Google AI Overviews, Perplexity, DeepSeek, Grok,
Claude, Microsoft Copilot) answer the questions your customers ask, and shows where your brand is missing
and which pages AI cites instead. This skill drives that account through its public API, one careful step
at a time. **It never publishes on its own: it proposes, and a person approves.**

## Setup (once)

- The user creates an API key in AEO Spotlight → **Developer API keys** (`https://aeospotlight.com/developer-api-keys`).
  Scopes: `read_write` is enough for everything this skill does. Do **not** ask for `publish`.
  Recommended: turn on **This is an AI agent key** and set a **Daily credit ceiling** (e.g. 60).
- The key is provided as the environment variable `AEO_SPOTLIGHT_API_KEY`. If it is missing, ask the user
  to set it; never ask them to paste the key into the chat, and never print, log or echo it.
- Base URL: `https://api.aeospotlight.com/api/v1`. Every request sends the header `X-API-Key: $AEO_SPOTLIGHT_API_KEY`.
  Every POST also sends `Content-Type: application/json` and a fresh `Idempotency-Key: <uuid>` (a retried
  POST with the same key never runs twice).
- Machine-readable reference: `https://api.aeospotlight.com/llms-full.txt`. If anything below disagrees
  with it, the reference wins.

## Rules you must follow

1. **Never publish.** Only ever call publish with `"mode": "propose"`. That creates an approval request the
   user decides on (by email or in the app). Never use `"mode": "execute"`, never set `overrideFactCheck`.
2. **Spend carefully.** Read `GET /me` first. Stop when `spent_today` is close to `daily_credit_ceiling` or
   `credits_balance` is low, and say so. Do at most **one** new draft per run unless the user asks for more.
3. **Never invent facts.** Drafts must come from sources. Do not add figures, studies or claims about how AI
   engines behave. If the fact-check flags a claim, remove or fix it — never argue with the fact-check.
4. **Never promise outcomes.** In anything you write or report, never say a page "will get cited", "will
   rank", or that you "closed the gap". Say what the data shows and what you did.
5. **Ask before anything irreversible or unusual** (dismissing many suggestions, low-authority overrides,
   spending beyond one draft).
6. **When you stop, say so first.** If you stop on a draft (fact-check still failing, a limit, no sources,
   out of credits), the FIRST line of your reply or report is: "I stopped: <draft> needs you — <the one thing
   to do>." Never let a stop read like "nothing happened". If you run unattended and write a report, that
   line goes at the top, above everything else.

## How async actions work

Write actions (`generate-brief`, `generate-content`, `verify`, `revise`, `queries/{id}/run`, `gaps/detect`)
return **202** with a job: `{ "id": "...", "status": "queued" }`. Poll `GET /jobs/{id}` every 5 seconds
until `status` is `succeeded`, `partial` or `failed` (give up after 5 minutes and report). `partial`
means some platforms failed — use what succeeded and say so. A failed job carries `errorCode` and
`errorDetail` — read them; they tell you what to do next.

Cost per action (credits): brief 1 · draft 3 (+3 when live web research runs because you gave no
sources) · verify 3 · revise 1 · query run ~4 · gap detection 1. "Close to the ceiling" = less than 10 credits left
under `daily_credit_ceiling`; "low balance" = under 30 credits.

## What the fields mean

- `verification` (on `GET /opportunities` and `GET /gaps` items) is exactly one of:
  `not_run` (never fact-checked) · `passed` · `has_unsupported_claims` · `out_of_date` (the draft changed
  after the last check).
- Fact-check findings are on `GET /opportunities/{id}` in the `factCheck` object
  (`runAt`, `hasUnsupported`, `findings`; null when no live check exists). The same item also carries
  `verification`. (`factCheckJson` is the same report as a string, kept for older clients.) Each finding has `claim`, `support` (`unsupported` or `uncertain`), `source` (`deterministic` =
  a figure not found in any source; `judge` = a claim the sources don't support) and `reason`.
  `unsupported` findings block publishing (`verification` = `has_unsupported_claims`). `uncertain`
  findings don't block (`verification` can be `passed`). They are listed for the person who approves,
  so mention them in your report.
- `groundingBasis` / `groundingRequirement.satisfied` on `GET /opportunities/{id}` tell you whether a draft
  was written from sources. `groundingBasis: "none"` or `satisfied: false` = no sources.

## The daily run

### 1. Check the account
`GET /me` → note `business_name`, `credits_balance`, `daily_credit_ceiling`, `spent_today`,
`pending_approvals`, `capabilities`. If `pending_approvals` > 0, call `GET /approvals?status=pending`
(each row has `id`, `action`, `resourceRef` = opportunity id, `question`, `createdAt`). Tell the user
which drafts are waiting for their decision. Don't propose an opportunity that is already in that list
again.

### 2. Look at open work first
`GET /gaps` — opportunities already in progress (`pending`, `brief_generated`, `content_created`).
Finish existing work before starting new work. Handle **one** open item per run, in this order:
`passed` first (cheapest to finish), then `has_unsupported_claims`, then `not_run`/`out_of_date`, then
`brief_generated`, then `pending`.
- `content_created` + `verification` = `passed` → step 7 (propose).
- `content_created` + `has_unsupported_claims` → step 6 (fix).
- `content_created` + `not_run` or `out_of_date` → first open `GET /opportunities/{id}`: if the draft has
  no sources (`groundingBasis: "none"`), do **not** verify it (it will fail); tell the user and ask for
  sources to regenerate it with (step 4). Otherwise → step 5 (verify).
- `brief_generated` → step 4. `pending` → step 3b.
Verify, revise and propose do not count toward the "one new draft per run" limit; a draft does.

### 3. Pick a new topic (only if there is no open work)
`GET /suggestions?limit=20` — a ranked array; each item has `id`, `question`, `priorityScore`,
`confidenceScore` (may be null), `evidenceObservationCount`, `evidencePlatforms`, `citedInstead`,
`duplicatesCollapsed`. Choose **one**, in this order of preference:
1. evidence (`evidenceObservationCount` > 0) **and** a question the user's business can genuinely answer;
2. otherwise the highest-priority question the business can answer from its own knowledge — say clearly
   that it has no AI-answer evidence yet;
3. if nothing fits, start no new work and tell the user.
Skip topics about a competitor's own product ("X alternatives", "X pricing") unless the user sells an
alternative to X. Explain your choice in one sentence.
- 3a. `POST /suggestions/{id}/approve` with body `{}` (an optional `{ "reason": "…" }` is recorded) →
  returns `{ suggestionId, opportunityId }`.
- 3b. `POST /opportunities/{opportunityId}/generate-brief` with body `{}` (optional
  `{ "contentFormat": "…" }`), poll the job.

Optionally, to see what the pages AI already cites for that question have in common:
`POST /cited-page-comparison` with `{ "searchQueryId": <id>, "pageUrl": "<the user's page>" }`.

### 4. Draft from real sources
`POST /opportunities/{id}/generate-content`, poll the job. The body can carry grounding:
```json
{
  "groundingUrls": ["https://…"],
  "groundingTexts": [{ "title": "…", "text": "…" }]
}
```
- Use `groundingTexts` for the user's own facts (product docs, research, pricing) when they gave you any.
- If the job fails with `grounding_insufficient`, `errorDetail` lists the sources that were excluded and
  why (often vendor or marketing blogs). Tell the user and ask for sources (URLs or text). Only if the user
  explicitly agrees, retry with `"allowLowAuthoritySources": true` and `"lowAuthorityReason": "<why>"`
  (10–300 characters; it is recorded).

### 5. Fact-check
`POST /opportunities/{id}/verify` (body `{}`), poll the job. Then read `verification` and `factCheck`
from `GET /opportunities/{id}` (see "What the fields mean").

### 6. Fix flagged claims (at most twice)
If `verification` is `has_unsupported_claims`:
`POST /opportunities/{id}/revise` with `{ "fixFactCheckFindings": true, "mode": "remove" }`, poll the
job, then **verify again** (step 5). `remove` deletes each sentence that holds a flagged claim: no model
call, no credits, and it cannot add new claims. The job's `errorDetail` reads `removed=N,notFound=M`.
Use the default rewrite mode (omit `mode`, 1 credit) only when removing would gut the page. A rewrite
can bring in new claims. For a specific change, send `{ "instruction": "…" }` instead.
After two rounds that still fail, stop and hand the draft to the user with the remaining findings listed.
Every revise is a revertable revision.
(If `revise` returns 404, this account's API version does not have it yet — hand the draft to the user.)

### 7. Propose for publishing
`GET /destinations` → use the one the user named before; otherwise the active `own_site` destination if
there is exactly one; otherwise ask the user once and remember their answer for future runs.
`POST /opportunities/{id}/publish` with `{ "destinationId": "<id>", "mode": "propose" }` → **201** with an
approval request. The user approves it by email or in the app. That is the end of the run.

### 8. Report to the user (keep it short)
- Credits used today and remaining ceiling.
- What you worked on and why (the question, the evidence).
- Where it stands: drafted / fact-check passed / proposed for approval / waiting for sources.
- Anything that needs the user (approve the draft, add sources, review remaining findings).
- If `pending_approvals` > 0: "N drafts are waiting for your approval — check your email or the Approvals
  page in AEO Spotlight."
Dates and `spent_today` are in UTC.

## Errors

| HTTP / code | Meaning | Do |
|---|---|---|
| 401 `missing_api_key` / `invalid_api_key` | Key not set or wrong | Ask the user to check `AEO_SPOTLIGHT_API_KEY` |
| 403 `insufficient_scope` | Key lacks a scope | Tell the user which scope; never ask for `publish` |
| 402 `insufficient_credits` / 429 `credit_ceiling_reached` | Out of budget | Stop and report |
| 429 `rate_limit_exceeded` | Too fast | Wait 60 s, retry once |
| 409 `not_pending` | Suggestion already handled | Pick another |
| 422 `validation_error` | Bad request body | Read `message`, fix, retry once |
| job `grounding_insufficient` | Not enough trustworthy sources | Step 4 |
| job `nothing_to_fix` | No flagged claims | Verify again; it may already pass |
| job `revision_limit` | Too many paid rewrites: a daily cap per account, or 5 per draft in any 7 days. Removing flagged sentences (`"mode": "remove"`) is free and never limited | Use `remove` if findings remain; otherwise hand to the user |
