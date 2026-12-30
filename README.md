# Pseudo-APIs

**How to turn a website with no API into a pseudo-API — safely, with a human in the loop.**

> Concept by **Afraz Hossain**, nine-year-old builder of **Axlion**, his personal AI app.
> Purpose: Grolo Cloud (Axlion's video generation) needed an API where none existed.
> Free routes only. Two devices and a dream.

Now everyone can make a pseudo-API.

---

## What is a pseudo-API?

A **pseudo-API** is the API shape built around a human interface.

Some tools only exist as websites: a video generator, an image editor, a
dashboard. There is no official API, no endpoint, no key. A person has to
open the page, type something, click a button, wait, and download the result.

A pseudo-API wraps that manual flow in the structure of a real API:

- a **structured request** goes in (prompt, settings, cost estimate),
- an **approval gate** checks it with a human,
- a **supervised browser** opens the real website,
- the **human taps** the one button that matters,
- a **structured result + receipt** comes out.

To the rest of your app it looks and behaves like an API endpoint.
Underneath, it's a supervised browser and a person's finger on the trigger.
That human tap is not a bug in the design — it *is* the design.

## Why build one?

- The tool you need has **no API at all**, only a website.
- The official API exists but is paid, gated, or missing the feature you need.
- You want your app to *request* work from a manual tool without pretending
  the tool is programmable.
- You want a record of every job: what was asked, what it cost, what came back.

If a real, allowed API exists for your use case, use that instead.
A pseudo-API is for when there isn't one.

## Architecture

```mermaid
flowchart LR
    A[Your app] -->|structured request| B[Approval gate]
    B -->|human approves exact job + cost| C[Supervised browser]
    C -->|opens real website, fills what's allowed| D[Human tap]
    D -->|generate / submit / download| E[Result import]
    E -->|file + receipt| A
    B -->|rejected or expired| F[Nothing happens]
```

The same thing in plain text:

```text
Request -> Approval gate -> Supervised browser -> Human tap -> Result + Receipt
                              (real website)       (per job)
```

Every arrow is a place where the job can honestly stop. A pseudo-API that
cannot say "no", "waiting", or "this failed" is not an API — it's a rumor.

## The rules that keep it legit

These rules are the difference between a pseudo-API and a ban waiting to happen.

1. **Human-in-the-loop, per job.** A real person approves each job and taps
   the final action themselves. No silent background runs on someone's account.
2. **Respect the site's terms.** If a site forbids automation, the human does
   the steps the site designed for humans. The pseudo-API prepares, guides,
   and records — it does not sneak.
3. **Never share or store credentials.** The human signs in themselves, in
   their own browser session. Your code never sees, copies, or replays a
   password, cookie, or session token.
4. **Never bypass gates.** Age checks, payment walls, CAPTCHAs, rate limits,
   and credit balances are real. A pseudo-API works *inside* them or not at all.
5. **Respect rate and cost.** Show the cost before the job (credits, quota,
   money, time). One job at a time is a feature, not a limitation.
6. **Protect the account.** The account belongs to a person, often their main
   account for everything. If a pattern would look like a bot abusing it,
   don't do that pattern.
7. **Stop conditions are part of the API.** Timeout, expired approval,
   changed page layout, empty result, site error — each one ends the job with
   an honest status, never a fake success.

## How to build one

### 1. Define the request schema

Write down exactly what a job is. If it isn't in the schema, it doesn't happen.

```json
{
  "job": "video.generate",
  "prompt": "a paper boat sailing across a moonlit pond",
  "settings": { "aspect": "16:9", "seconds": 8, "quality": "720p", "count": 1 },
  "estimated_cost": { "credits": 10, "currency": "site credits" }
}
```

### 2. Estimate the cost before anything runs

Credits, quota, money, or minutes — the human sees the price on the approval
card, not after. If the balance is unknown, say "unknown, check on screen"
instead of inventing a number.

### 3. Show an approval card

Every job gets a card the human reads before approving:

- **Exact action:** "Generate one 8-second video from this prompt."
- **Will touch:** the website, the prompt, 10 credits.
- **Will not touch:** account settings, payment methods, other projects.
- **Reversible:** "Credits are spent once generation starts. The clip can be deleted."
- **Expiry:** "Nothing happens without your tap. This request expires in 10 minutes."

Approve once, per job. No "always approve" for anything that spends, sends,
signs in, or deletes.

### 4. Open a supervised browser session

Open the real website where the human can see it — a browser panel in your
app, or a new tab. Pre-fill only what is safe and allowed (for example,
putting the prompt on the clipboard with a "Copy prompt" button). The human
signs in themselves if needed.

### 5. Give a checklist, not a mystery

```text
[ ] Paste the prompt
[ ] Check settings: Video, 16:9, 8s, 720p, x1
[ ] Tap Generate (10 credits)
[ ] Wait for the clip
[ ] Download the MP4
[ ] Bring the clip back here
```

Each step the human does is a step the site was designed for a human to do.

### 6. Import the result

A "Bring the result back" file picker (or drag-and-drop) accepts the
downloaded file and attaches it to the job. Validate what you can: file type,
size, duration. If it doesn't match the request, say so plainly.

### 7. Return a receipt

```json
{
  "job": "video.generate",
  "status": "done",
  "prompt": "a paper boat sailing across a moonlit pond",
  "cost": { "credits": 10 },
  "result": { "file": "clip.mp4", "seconds": 8, "resolution": "720p" },
  "approved_by": "human tap",
  "finished_at": "2026-12-30T16:52:00-05:00"
}
```

The receipt is the proof. No receipt, no "done".

### 8. Name every state

A pseudo-API job is always in exactly one named state:

| State | Meaning |
|---|---|
| `Waiting` | Queued or awaiting approval. Say what's being waited on. |
| `Working` | Browser open / generating. Show elapsed time and a Cancel. |
| `Needs your input` | A specific thing only the human can provide. |
| `Needs attention` | Something failed. Plain-English reason + Retry. |
| `Done` | Result imported and receipt written. |

Never silent nothing. If a job takes minutes, the screen says so and counts.

## Worked example: a video generator with no API

**Problem.** Your app needs short video clips. The best free generator you
have access to is a website with credits and no API.

**Pseudo-API design.**

1. Your app builds a request: prompt + settings + 10-credit estimate.
2. Approval card shows the exact prompt and cost. Human taps **Approve once**.
3. The generator site opens in a supervised browser. Prompt is on the
   clipboard, checklist is on screen.
4. Human pastes, checks settings, taps **Generate**, waits, downloads.
5. Human brings the MP4 back through the import picker.
6. Your app stores the clip, writes the receipt, marks the job `Done`.

Your app got an "API". The website got a normal human user. The account
stays clean. Everybody wins.

## Template

```js
// A pseudo-API job is data first, browser second.
const job = {
  id: crypto.randomUUID(),
  kind: "video.generate",
  request: { prompt, settings },
  estimatedCost: { credits: 10 },
  state: "Waiting",            // Waiting | Working | Needs your input
                               // | Needs attention | Done
  approval: null,              // { approvedAt, expiresAt } after human tap
  receipt: null,               // filled only when the result is imported
};

async function runPseudoApiJob(job, ui) {
  // 1. Approval gate — nothing happens without the tap.
  const approved = await ui.showApprovalCard(job); // exact action + cost
  if (!approved) return finish(job, "Needs attention", "Not approved.");

  // 2. Supervised browser — human can see everything.
  job.state = "Working";
  await ui.openSite(job);        // real website, human signs in themselves
  await ui.showChecklist(job);   // paste, check settings, tap, download

  // 3. Human does the final action. We wait, with a clock and a Cancel.
  const file = await ui.awaitResultImport(job, { timeoutMinutes: 15 });
  if (!file) return finish(job, "Needs attention", "No result brought back.");

  // 4. Receipt — proof, not vibes.
  job.receipt = makeReceipt(job, file);
  return finish(job, "Done");
}
```

## Anti-patterns

- **Autonomous account reuse.** A bot silently logging in and spending
  someone's credits in the background. This is how accounts get banned.
- **Credential scraping.** Asking for, storing, or replaying passwords,
  cookies, or session tokens. Never. Not even "just for convenience".
- **Gate bypassing.** CAPTCHA solvers, fake ages, payment-wall tricks,
  rate-limit evasion. If the gate exists, it applies to you.
- **Fake results.** Marking a job done because the click happened, not
  because the result came back. Deployed is not done; clicked is not done.
- **Silent nothing.** A spinner with no state, no clock, and no cancel.
  If the human can't tell what the job is doing, the API is broken.
- **Bundled approvals.** One tap approving ten jobs, or an approval card
  that hides the cost. Each job, each cost, each tap.

## FAQ

**Is this just automation with extra steps?**
No. Automation removes the human. A pseudo-API keeps the human exactly
where the site expects one — approving and tapping — and automates the
structure around them: requests, costs, checklists, imports, receipts.

**Why not just use the real API?**
If a real API exists and you're allowed to use it, do that. Pseudo-APIs are
for tools that only exist as websites, or whose API doesn't cover your case.

**Can the browser fill the form for me?**
Only what the site's terms allow and what stays visible and reversible.
When in doubt, clipboard + checklist + human tap is the safe default.

**What if the website changes its layout?**
Your checklist and cost estimate may go stale. That's a `Needs attention`
state with an honest message, not a silent failure. Update the guide,
re-verify on screen, then run again.

**Does the human have to approve every single job?**
For anything that spends credits or money, sends, signs in, or deletes —
yes. Read-only preparation (drafting a prompt, estimating cost) can happen
before the card. The tap is the trust boundary.

## License

CC BY 4.0 — see [LICENSE](LICENSE). Anyone can use this anywhere and remix it
any way, with one single easy condition: credit Afraz Hossain. Build your own
pseudo-API, keep the human in
the loop, and show your receipts.
