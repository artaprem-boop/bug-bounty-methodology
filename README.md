# Bug Bounty Methodology

How I hunt, validate, and report bugs — the exact method behind my findings on
Intigriti (`bsdanym`), YesWeHack (`BasedAnym`), and Fractal Bitcoin.

**Core rule: no scanner-only claims, no inflated severity. Every finding is
proven with a runnable proof-of-concept before it is reported.**

## The workflow

1. **Choose the program** — rank by reward × novelty odds × rule clarity.
   Prefer fresh scope: recently launched programs, newly added assets, modules
   excluded from prior audits. Record the program, reward tiers, scope URL,
   and submission channel before any audit work starts.
2. **Read the rules first** — program page, `SECURITY.md`, scope list, known
   issues, prior audit reports. Prior findings are known issues; duplicates
   earn nothing. Note testing limits (local forks only, testnet only where
   allowed, never mainnet with real funds, never DoS, never public disclosure
   before resolution) and what the submission channel requires.
3. **Recon** — map the attack surface before testing: subdomains, APIs, JS
   bundles, source code, endpoints.
4. **De-dup first** — before hunting a vuln class, check what was already
   found and paid for it: the program's disclosed reports, GitHub issues on
   the target repo, changelogs, and public writeups (HackerOne reports,
   Awesome-Bugbounty-Writeups). Study what actually got paid before hunting
   that class.
5. **Audit the code at a pinned commit** — for code targets, clone the repo,
   record the commit hash, and read the code. Audit state transitions, not
   just steady states: for every enable/disable, revoke, expire, or upgrade,
   test whether the old session, token, or nonce survives.
6. **Prove it with a runnable PoC** — a test, a script, or a copy-pasteable
   request that anyone can re-run. A PoC that only works in your head is not
   a finding.
7. **Run the 7-Question Gate** (below). Any fail = kill the finding.
8. **Run the submission gate** (below), write the report using
   [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md), submit through the program's
   own channel, record it, and watch for the reply.

## Decision clocks

- **5 minutes:** if you cannot fill in the Q1 PoC template in 5 minutes, move on.
- **20 minutes:** no progress on an endpoint → rotate (endpoint → subdomain → vuln class).
- **30 minutes:** chain not proven → park the primitive, move on.
- **45 minutes:** stuck on one parameter → rabbit hole, stop, sleep on it.
- **2 weeks / 30 hours** on one target with no findings → consider switching program.

## The 7-Question Gate

Ask in order. One wrong answer = stop this finding, kill it, move on to the
next test class. (It kills the finding, not the engagement.)

### Q1: Can an attacker use this RIGHT NOW, step by step?

Complete this template:

```
1. Setup:   I need [own account / another user's ID / no account]
2. Request: [exact HTTP method, URL, headers, body — copy-paste ready]
3. Result:  I can [read / modify / delete] [exact data shown in response]
4. Impact:  The real-world consequence is [account takeover / PII read / money stolen]
5. Cost:    Time: [X minutes], Capital: [$0 / $X subscription required]
```

**If you cannot write step 2 as a real HTTP request → KILL IT.**

### Q2: Is the impact on the program's accepted impact list?

Go to the program page. Find "Vulnerability Types" or "Out of Scope."

- **Critical**: any-user account takeover without interaction, RCE, SQLi with data exfil, admin auth bypass
- **High**: mass PII exfil, privilege escalation, internal SSRF with data, stored XSS affecting all users
- **Medium**: IDOR on specific user's non-critical data, XSS on a sensitive page requiring a click
- **Low**: non-sensitive info disclosure, clickjacking with PoC

**If your bug maps to a listed exclusion → KILL IT.**

### Q3: Is the root cause in an in-scope asset?

Confirm the vulnerable domain is on the in-scope list (not an internal
subdomain), that it is a production asset (not staging/dev unless explicitly
in scope), and that it is not a third-party service the company just uses
(not Stripe, Salesforce, Google Auth).

**If out-of-scope → KILL IT.**

### Q4: Does it require privileged access that an attacker can't realistically get?

- "Admin can do X" = centralization risk = **KILL IT** (on 99% of programs)
- "Non-admin can do X that only admin should do" = valid
- "Requires physical access / MFA device" = usually invalid
- "Requires a compromised victim account to work" = questionable, low severity at best

### Q5: Is this already known or accepted behavior?

Search: the program's disclosed reports (endpoint name + bug class), GitHub
issues on the target repo, the changelog, API/design docs.

**If acknowledged / a design decision → KILL IT.**

### Q6: Can you prove impact beyond "technically possible"?

- XSS → show actual cookie theft or session hijack, not just `alert(1)`
- SSRF → hit an internal endpoint that returns data, not just a DNS ping
- SQLi → show actual data exfil from a real table, not just an error message
- IDOR → show the other user's actual data in the response, not just a 200 status code

**If you can only show "technically possible" → DOWNGRADE severity, not kill.**

### Q7: Is this a known-invalid bug class?

Check the program's never-submit / non-qualifying list. If it is on the list
without a chain → **KILL IT.**

### Quick disqualifiers

- Can't fill in Q1's template in 5 minutes → move on
- More than 2 preconditions required simultaneously → kill it
- "What does the attacker walk away with?" — if nothing tangible → kill it
- "Admin can do X" is NEVER a bug → kill it immediately
- If it's documented behavior → kill it immediately
- 30+ minutes on Q6 with no reproducible PoC → kill it

## Pre-severity gate

Before labelling any finding **Critical** or **High** anywhere — write out the
answer to each of these as a one-liner. If you can't answer concretely, the
severity is wrong.

1. **Have I validated the FULL chain to attacker-attainable impact, or only
   one primitive in the middle?** "Primitive confirmed at layer N" ≠
   exploitable. Multi-stage chains require ALL stages validated before the
   severity matches the chain's top end.
2. **What does the attacker walk away with, in one concrete sentence?**
   "RCE on the front-end web server" is concrete. "Could lead to RCE" is not
   — that is High at best, often Medium.
3. **Have I personally reproduced the full chain end-to-end at least twice?**
   Twice = once during discovery, once for the report screenshot/PoC. Not
   "I'm sure it would work."
4. **Is there an inheritance gate, signature check, audience check, or other
   validation step still gating the chain?** If yes, the chain is not
   Critical. Document it as "primitive present" at lower severity until the
   gate is bypassed.
5. **Has the program rejected this severity class before?** Many programs cap
   "info disclosure with no concrete impact" at Low/Info regardless of the
   data type. Read the program scope.

## The layer-ordering trap

A validation error does **NOT** prove you passed authentication. This is the
highest-confidence false positive in the auth-bypass class.

> "I sent an unauthenticated request and got back `400 — field X is required`.
> A validation error means the request cleared auth and reached business
> logic. Therefore auth is missing."

That inference is only valid if auth runs *before* input handling. Many stacks
put a global input sanitiser, body parser, or schema filter in front of the
auth middleware. A malformed body is then rejected before auth is ever
consulted, and the response is indistinguishable from "auth passed, validation
failed."

**The test: re-send with a minimal WELL-FORMED body.**

```bash
# malformed body — trips the sanitiser, which runs FIRST
curl -s -X POST https://target/api/v1/resource -d '{'
# 400 {"code":"ERR-INPUT-0001","message":"Invalid text..."}  <- looks like auth bypass

# same endpoint, well-formed empty object — now auth is reached
curl -s -X POST https://target/api/v1/resource -H 'Content-Type: application/json' -d '{}'
# 401 {"code":"ERR-AUTH-0001","message":"Not authenticated. Please log in."}
```

Only the second response tells you where the auth layer sits.

## Submission gate

Read this before ANY report. This gate exists because a missed
non-qualifying item once cost 8 credits on a program with a credit system
(4 to submit + 4 penalty for an invalid report).

- Re-check the program's **current** non-qualifying / out-of-scope list
  against the finding, live from the program page, immediately before
  submitting. A list read hours ago does not count.
- State the exact submission cost and remaining balance first, and get a
  go-ahead when a spend is involved.
- **Never submit info-disclosure-only findings.**
- **Never submit an unverified finding.** Verified = runnable PoC against the
  real code or live target + 7-Question Gate passed.
- On credit-based programs, an invalid report can cost double (submission
  cost + equal penalty). Balance 0 = no submissions possible.

## Anti-patterns that lose money

- Writing a report before confirming the bug exists (most common)
- Submitting theoretical impact without proof
- "The API returns more fields than necessary" (sensitivity matters — is it actually sensitive?)
- Chaining A+B into one report when they're separate bugs (two separate payouts)
- Reporting B saying "similar to A in my other report" — fresh gate for every bug
- Overclaiming severity — triagers trust you less next time
- Under-describing impact — the triager doesn't understand why it matters

## Retraction discipline

When a previously-claimed finding fails reproduction — **never silently drop
it.** Document the retraction in the report's appendix. This proves to the
triager that you validate your own work, and saves them from chasing a
phantom you already disproved.

```markdown
### Retracted: <finding name>

- **Original signal:** <one-line description of what looked like a bug>
- **Disproving evidence:** <concrete reproduction step + observation that disproves it>
- **Why it looked like a bug:** <root cause of the false positive>
```

## Public disclosure, done right

Undisclosed findings stay private until the program triages them — never
publish details before coordination. An example of a public disclosure done
right: a design flaw in a public atomic-swap repo, disclosed as a public
GitHub issue after confirming there was no private channel and the author had
invited public feedback:
[Avecci-Claussen/Taproot-based_Discreet_Log_Contracts#1](https://github.com/Avecci-Claussen/Taproot-based_Discreet_Log_Contracts/issues/1)

## Sources & attribution

The gate, checklists, and trap notes are adapted from community methodology —
the Claude-BugHunter skill bundle (MIT) and public writeups (HackerOne
reports, Awesome-Bugbounty-Writeups) — combined with my own hunting practice.
The report template is my own standard, in
[`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md).

## License

MIT — see [`LICENSE`](LICENSE).
