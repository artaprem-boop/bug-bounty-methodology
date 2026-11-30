# Bug Bounty Report Template

How to write a report that gets triaged fast and paid fairly.

## Before writing, check & do this

- Read the program scope & rules, confirm the bug is in scope.
- Check for duplicates in disclosed reports / changelogs.
- Test safely: use your own accounts, never touch other users' data, avoid DoS.
- Re-verify. No false positives.

## Report structure

1. **Title** — Specific: bug type + location + impact.
   - Wrong: "XSS on the website"
   - Right: "Stored XSS in the comment field on /posts/{id} allows session hijacking"
2. **Summary** — 2–3 sentences. What the bug is, where it is, what it causes.
3. **Severity** — Suggest Low / Medium / High / Critical. Back it with CVSS
   and a reason. Never inflate it — your credibility is on the line.
4. **Reproduction steps** — The most important part. A stranger must be able
   to follow them from scratch. Include URL, parameters, HTTP method,
   account/role, full payload or request, and browser/version.
5. **Proof of Concept** — Screenshots, a short video, or a minimal script.
   Redact sensitive data. Prove the impact without causing damage.
6. **Impact** — Realistic scenarios only. Who is affected, what data is
   accessible, what an attacker can do. No wild speculation.
7. **Fix suggestion** — Short advice: input validation, output encoding,
   server-side authorization checks, rate limits. Optional, but teams like it.
8. **Additional info** — Test environment, date/time, CWE/OWASP references.

## Tips for acceptance

- One report = one bug, unless it is a chain and you explain the chain.
- Professional, neutral language. Don't demand or mention the bounty up front.
- Focus on business impact: account takeover, data leaks, RCE are usually
  valued highest.
- Always have repeatable proof.
- Stop once proof is sufficient — don't exploit further.
- Reply to triager questions quickly and politely.
- Follow the disclosure policy. Never publish before you are allowed to.

## Common mistakes

- Title too generic.
- Vague reproduction steps.
- Reporting scanner output without verification.
- Inflated severity.
- Reporting out-of-scope / known issues.
- Spamming duplicate / low-quality reports.

## Short template

```
Title: [Bug] in [component] allows [impact]
Summary → Severity (CVSS) → Reproduction Steps → PoC → Impact → Fix → Environment
```

Clear report + solid proof + real impact = faster triage, better chance of a bounty.
