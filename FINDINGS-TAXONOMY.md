# Findings Taxonomy

A report is a set of claims, and every claim costs the reader something if it turns out to be wrong. The classification below exists to make the strength of each claim visible before the reader gets to the evidence.

This is the part of testing I care most about. Finding something is mostly a matter of coverage and patience. Deciding what you are entitled to say about it is judgement, and it is the difference between a report an engineer trusts and a report they learn to skim.

---

## The three classes

### Confirmed

You reproduced the behaviour yourself, in scope, with evidence you can show, and you can state the impact in one sentence from what you demonstrated.

A confirmed finding has four parts, and all four are required:

1. **The request.** Exactly what you sent, including headers and session state.
2. **The response.** Exactly what came back, with the part that proves the point visible.
3. **The impact.** Who can do what to whose data, in one or two sentences.
4. **The boundary.** What you proved and what you did not. "One record was read; no bulk enumeration was performed."

If any of the four is missing, the finding is not confirmed. It is potential.

### Potential: execution not confirmed

There is a concrete signal that something is wrong, and you have not turned it into proof.

The signal has to be concrete. A header, a response, a configuration line, a DNS record, a code path, a behaviour that differs from the documented one. "This parameter looks interesting" is not a signal, it is a hypothesis, and a hypothesis without a test belongs in your working log.

A potential finding must carry five things:

1. **What was observed.** The signal, quoted.
2. **What was tried.** The tests you ran to convert the signal into proof.
3. **Why it stopped.** Scope restriction, a precondition you could not meet, a third-party action you were not authorised to take, or inconsistent results.
4. **The conditional impact.** What the impact would be, written with "would" and "if".
5. **What would confirm it.** The specific test, and what permission it needs.

Without items 2 and 3, "potential" is just a polite word for "I did not test this". With them, it is a useful piece of intelligence the client can act on.

### Informational

The observation is true, and you cannot attach a security impact to it.

Configuration notes, missing hardening headers, version disclosure, a cookie attribute that is not ideal, a verbose error page with nothing sensitive in it. These are worth telling the client, and they are not vulnerabilities. Presenting them as vulnerabilities is the fastest way to lose credibility, because the first engineer who reads the report will know the difference.

Informational observations are not scored. If you find yourself reaching for a CVSS vector to make a header finding look serious, the finding is informational.

### Discarded

The fourth class, which does not appear in the report. An observation that turned out to be a false positive, a scanner artefact, a behaviour that is intended, or something you could not reproduce. Keep it in the working log with a one line reason. It answers "did you test this?" later, and it stops you re-testing the same dead end in the next phase.

---

## The decision

![Decision tree. An observation is confirmed when it was reproduced in scope with evidence and an impact can be stated in one sentence. Without reproduction it is potential if a concrete signal exists, and not a finding otherwise. With reproduction but no statable impact it is informational.](docs/img/classification-tree.svg)

*Figure 1. Classification. The first question is about evidence, the second is about impact, and neither is about how serious the finding feels.*

Three questions, in this order:

1. **Did I reproduce it myself, in scope, with evidence I can show?** No: go to question 2. Yes: go to question 3.
2. **Is there a concrete signal pointing at a weakness?** Yes: potential. No: discarded, keep it in the log.
3. **Can I state the impact in one sentence, from what I demonstrated?** Yes: confirmed. No: informational.

Question 3 is the one people skip. It is also the one that separates a finding from a note. If the sentence comes out as "this could potentially allow an attacker to, in some circumstances, ...", the answer is no.

---

## The failure modes

These are the ways reports overclaim. I have caught myself in most of them.

**Scanner output as findings.** A scanner reports a missing header with the same confidence as a SQL injection. If the report copies that confidence, the client's engineer will test one item, find it is nothing, and stop trusting the rest.

**"Possible" without a hypothesis.** "Possible open redirect" tells the reader nothing about what you saw or what you tried. Either name the signal and the test, or leave it out.

**Severity inflation.** A missing `X-Frame-Options` header on a page that cannot be framed, scored as medium, teaches the client that your medium means nothing.

**Mixing classes in one list.** If confirmed and potential findings share a table, the reader will treat them as equally proven. Separate tables, separate sections, different language.

**The hedge inside a confirmation.** "Confirmed, though it may not be exploitable in all environments" is not confirmed. If the impact is conditional, the finding is potential.

**Burying the uncertain ones.** A short report with three confirmed findings and one honest potential finding is stronger than a long report with ten items of mixed confidence, and it takes more nerve to write.

**Testing beyond what you proved.** If you demonstrate that you can read one record belonging to another tenant, you have proved the access control defect. Reading two hundred records proves the same thing and creates an incident. Stop at the proof.

---

## Language

The words carry the classification, so they have to match it.

| Do not write | Write instead | Why |
|---|---|---|
| "The application is vulnerable to XSS" | "A crafted `q` parameter value was reflected unencoded and executed in the browser; see 4.1" | Names the observation, not a verdict |
| "Potential SQL injection" | "Time-based payloads produced no measurable delay across four parameters; error output was suppressed. Not identified within tested coverage." | States what was tested and what happened |
| "Critical" (as the only descriptor) | "9.8 Critical, `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`" | A score can be checked; an adjective cannot |
| "Not vulnerable to X" | "X was not identified within tested coverage" | You tested a sample, not the whole |
| "An attacker could potentially..." | "An authenticated user in one tenant can read another tenant's attachments by changing the identifier" | Conditional language belongs in potential findings only |
| "Best practice recommends..." | "Set `Content-Security-Policy: default-src 'self'` on all HTML responses" | The client needs the change, not the citation |
| "Low risk" for an unconfirmed issue | "Potential, not scored" | Unconfirmed is not the same as low |

---

## Where CVSS fits

CVSS v3.1 gives the confirmed findings a number that a client can compare against their own thresholds and against other reports. It does not replace the impact paragraph, and it is not a measure of business risk. A 7.7 in a marketing site and a 7.7 in a payments system are the same number and very different problems.

Three rules I hold to:

- **Score confirmed findings only.** A potential finding gets a provisional vector, clearly marked, or no score at all.
- **Justify the scope metric.** Changing scope from unchanged to changed is the single biggest lever in the formula, and it is where scores get inflated. If you cannot explain why the impacted component is a different security authority from the vulnerable one, the scope is unchanged.
- **Do not adjust the vector to reach a band.** Pick the metrics from the evidence, compute, and accept the number.

![CVSS v3.1: exploitability metrics on the left, impact metrics on the right, the base score formulas in the middle, and the severity bands with a worked example scored at 7.7 High.](docs/img/cvss-scoring.svg)

*Figure 2. How the base metrics combine. The worked example is finding 1 in the example report.*

### Base metrics

| Metric | Values | Question it answers |
|---|---|---|
| Attack Vector (AV) | Network, Adjacent, Local, Physical | How far away is the attacker? |
| Attack Complexity (AC) | Low, High | Does exploitation depend on conditions outside the attacker's control? |
| Privileges Required (PR) | None, Low, High | What access does the attacker need first? |
| User Interaction (UI) | None, Required | Does a victim have to do something? |
| Scope (S) | Unchanged, Changed | Does the impact cross into a component with a different security authority? |
| Confidentiality (C) | High, Low, None | How much data can be read? |
| Integrity (I) | High, Low, None | How much data can be changed? |
| Availability (A) | High, Low, None | How much service can be lost? |

### Severity bands

| Band | Base score |
|---|---|
| None | 0.0 |
| Low | 0.1 to 3.9 |
| Medium | 4.0 to 6.9 |
| High | 7.0 to 8.9 |
| Critical | 9.0 to 10.0 |

### Worked example: cross-tenant object access

An authenticated user in one tenant can read another tenant's support ticket attachment by changing a numeric identifier. The endpoint checks that you are logged in, and does not check that the object belongs to your tenant.

| Metric | Value | Reason |
|---|---|---|
| AV | Network (0.85) | The API is reachable over the internet |
| AC | Low (0.77) | Change one number in the path; no special conditions |
| PR | Low (0.68, changed scope) | Any authenticated tenant user |
| UI | None (0.85) | No victim action required |
| S | Changed | The vulnerable component is the API endpoint; the impacted component is another tenant's data store, a different security authority |
| C | High (0.56) | Any attachment, including invoices and log exports |
| I | None | No write path found |
| A | None | No availability impact |

```
ISS          = 1 - (1 - 0.56) x (1 - 0) x (1 - 0)   = 0.56
Impact       = 7.52 x (0.56 - 0.029) - 3.25 x (0.56 - 0.02)^15   = 3.99
Exploitability = 8.22 x 0.85 x 0.77 x 0.68 x 0.85   = 3.11
Base         = Roundup(min(1.08 x (3.99 + 3.11), 10))   = Roundup(7.67) = 7.7
```

`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` scores **7.7, High**.

The scope change is what makes this 7.7 rather than 6.5. It is justified here because the data belongs to a different tenant: a different set of users, with a different authorisation boundary, on the same application. If the same defect only exposed other records inside your own tenant, scope would be unchanged and the score would be lower.

### Second example: reflected script execution

A search parameter is reflected into the page without encoding, and a crafted link executes script in the victim's session. The victim has to follow the link, so user interaction is required, and the impact on confidentiality and integrity is limited to what the script can do in that session.

`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` scores **6.1, Medium**.

Two things to notice. User interaction is required, which is why an unauthenticated reflected issue does not automatically land in the high band. And scope is changed because the script executes in the victim's browser against the application's origin, which is a different component from the server that reflected it. That reasoning has to be written down, because the same vector with scope unchanged scores 5.4, and a reader is entitled to ask which one you meant and why.

---

## Writing remediation

Remediation is the only part of the report the client's engineers will implement directly, so it should read like a ticket, not like advice.

- **Name the layer.** "Enforce object ownership in the query, not in the view" is implementable. "Improve access control" is not.
- **One action per line.** Three actions in one paragraph become one action in the ticket.
- **Say where.** Endpoint, file, header, configuration block.
- **Include verification.** The request to repeat and the response that should come back. It is how the fix gets closed, and it is how you get a retest that takes ten minutes instead of a day.
- **Fix the class, not the instance.** If one endpoint is missing an ownership check, the answer is a shared authorisation helper, not a patch on that endpoint. Say so, and say that the other endpoints need the same review.
- **Do not inflate priority to match your interest.** The client has a queue and a budget. A finding that goes to the top of the queue without justification pushes something else down.

---

## Checklist before submitting

- [ ] Every confirmed finding has a request, a response, an impact sentence, and a stated boundary.
- [ ] Every potential finding names the signal, the tests tried, and why they stopped.
- [ ] No informational observation carries a score.
- [ ] The summary table matches the finding sections exactly.
- [ ] Every CVSS vector computes to the score written next to it, and the scope metric is justified in the text.
- [ ] Each finding names what was not demonstrated.
- [ ] The limitations section names every coverage gap I know about.
- [ ] The conclusion contains no claim that does not appear earlier in the report.
- [ ] Every evidence file referenced exists, and every file that exists is referenced.
- [ ] Nothing in the report identifies a third party who did not authorise the test.
