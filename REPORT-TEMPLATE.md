# VAPT Report Template

A reusable skeleton for a web application penetration test report. The section order is the order I use: what the reader needs first, evidence second, detail last. Copy the file, delete the guidance lines, and fill it in.

Two rules make the difference between a report a client can act on and a document they skim:

1. **Every finding says what was not demonstrated.** Not as a hedge, as a fact. It is the line that tells the client how far the evidence goes.
2. **Every limitation is named.** A gap the client knows about is a decision they can make. A gap they discover later is a reason not to hire you again.

---

## Document control

| Field | Value |
|---|---|
| Client | [Legal entity name] |
| Report title | [Client] web application security assessment |
| Assessment window | [Start date] to [End date], [timezone] |
| Authorisation reference | [Contract, statement of work or authorisation letter ID] |
| Prepared by | [Name], [role] |
| Report version | [1.0] |
| Issue date | [Date] |
| Classification | [Confidential: client and named recipients only] |

> Guidance: the client here is the entity that signed the authorisation, which is not always the entity whose name is on the website. If they differ, say so in section 2 and name both.

---

## 1. Executive summary

[Two or three paragraphs. What was assessed, over what window, and what the overall posture looks like in plain language. Write this for a manager who will not read section 4. No tool names, no payloads, no jargon.]

[State the counts explicitly: "Two confirmed findings, one potential finding, one informational observation. No critical findings." Then the two or three themes that matter, for example that object-level access control is not enforced consistently across the API.]

[State what was not done, in one sentence, so nobody assumes more coverage than there was: "No denial of service testing, no social engineering, and no authenticated testing beyond the two test accounts provided."]

### 1.1 Finding classification

| # | Finding | Asset | Classification | Severity |
|---|---|---|---|---|
| 1 | [Short title] | [hostname] | Confirmed | [7.7 High] |
| 2 | [Short title] | [hostname] | Confirmed | [6.1 Medium] |
| 3 | [Short title] | [hostname] | Potential, execution not confirmed | [not scored] |
| 4 | [Short title] | [hostname] | Informational | [not scored] |

> Guidance: this table is the one thing most readers will actually read. Every row must match the finding block later in the report, word for word on the title and number for number on the score.

### 1.2 Not identified within tested coverage

The following classes were tested and not identified within the coverage described in section 2. This does not mean the application is free of them.

- [Class, for example: SQL injection]
- [Class, for example: server-side request forgery]
- [Class, for example: authentication bypass]

### 1.3 Items that could not be determined

| Item | Why it could not be determined |
|---|---|
| [For example: rate limiting on the login endpoint] | [One request per endpoint was sent; the behaviour only appears across many attempts, which the rules of engagement did not permit] |

> Guidance: keep this section. "I could not determine X" is a finding about your coverage, and it is more honest than silence. It also stops the client from reading "not identified" as "not present".

---

## 2. Scope and methodology

### 2.1 Scope

| In scope | Notes |
|---|---|
| [hostname or URL] | [Authentication required, test accounts supplied, etc.] |

| Out of scope | Reason |
|---|---|
| [hostname, IP range, application] | [Excluded by the client, third-party hosted, production data restrictions] |

[One paragraph stating the authorisation basis: who authorised the testing, on what date, and what the document permitted. Name any asset discovered during testing that was not covered by it.]

> Guidance: an asset you discovered but were not authorised to test still belongs in the report, as a discovered asset with no findings. It is useful to the client and it shows you respected the boundary.

### 2.2 Methodology

[Numbered list of what was actually done, in the order it was done. Keep it factual: a technique, not a narrative.]

1. [Passive reconnaissance: DNS, registration data, public sources]
2. [Subdomain enumeration through certificate transparency]
3. [Live host probing and fingerprinting]
4. [URL inventory from historical archives]
5. [Attack-surface triage and prioritisation]
6. [Manual testing of authentication, session management and access control]
7. [Manual testing of input handling and file handling]
8. [Configuration review: headers, cross-origin policy, TLS, error handling]

### 2.3 Constraints

- [No accounts were created; two test accounts were provided.]
- [No data was modified outside the tester's own test objects.]
- [No denial of service, load or stress testing was performed.]
- [No social engineering was performed.]

> Guidance: constraints are not apologies. They define the shape of the evidence, and the reader needs them to judge it.

---

## 3. Findings summary

### 3.1 Confirmed findings

| # | Finding | Asset | Severity | CVSS |
|---|---|---|---|---|
| 1 | [Short title] | [hostname] | [High] | [7.7] |

### 3.2 Potential findings, execution not confirmed

| # | Finding | Asset | What would confirm it |
|---|---|---|---|
| 3 | [Short title] | [hostname] | [The specific test that would settle it] |

### 3.3 Informational observations

| # | Observation | Asset |
|---|---|---|
| 4 | [Short observation] | [hostname] |

---

## 4. Confirmed finding 1: [title]

**Target:** [hostname, endpoint, method]

**Classification:** Confirmed

**Severity:** [7.7 High], `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N`

### 4.1 What was observed

[What the application does, in the order a reader needs it. Name the endpoint, the parameter, the request method, and the response you got.]

```
[Request]

[Response, headers and the relevant body]
```

### 4.2 Impact

[One paragraph. Who can do what, to whose data, with what consequence. If the impact depends on a precondition, state the precondition. If you cannot write the impact in a sentence or two, the finding is probably not confirmed yet.]

### 4.3 Evidence

[`evidence/F-01-request.txt`, `evidence/F-01-response.txt`, `evidence/F-01-screenshot.png`]

### 4.4 What was not demonstrated

- [For example: no bulk enumeration was performed; three identifiers were tested.]
- [For example: no write or delete operations were attempted.]
- [For example: no data belonging to real customers was accessed.]

### 4.5 Remediation

[The fix, at the layer where the defect is. One action per line, specific enough that an engineer can implement it without asking you what you meant.]

### 4.6 Verification

[How to confirm the fix: the request to repeat, and the response that should now come back.]

---

## 5. Confirmed finding 2: [title]

[Same block as section 4.]

---

## 6. Potential finding 3: [title]

**Target:** [hostname, endpoint]

**Classification:** Potential, execution not confirmed

**Severity:** Not scored. [If confirmed, the vector would be `[vector]` for a provisional score of [x].]

### 6.1 What was observed

[The signal: the header, the response, the configuration, the DNS record. Quote it.]

### 6.2 What was tried

[The tests you ran to turn the signal into proof, and what came back. This is the section that makes the classification honest: it shows you tried.]

### 6.3 Why execution was not confirmed

[Scope restriction, a precondition you could not meet without acting outside the rules of engagement, a third-party action you were not authorised to take, or a result that was inconsistent.]

### 6.4 Impact if confirmed

[What the impact would be, clearly conditional. Use "would" and "if", and do not let a conditional sentence drift into an assertion.]

### 6.5 What would confirm it

[The specific test, and what permission or precondition it needs.]

### 6.6 Remediation

[Fix it anyway. A signal that something is wrong is worth fixing whether or not the exploitation was proven, but the client should be told the priority is based on the signal, not on a demonstrated attack.]

---

## 7. Informational observation 4: [title]

**Target:** [hostname]

**Classification:** Informational

**Severity:** Not scored. Informational observations are not vulnerabilities.

### 7.1 What was observed

[The fact.]

### 7.2 Impact

[Why it matters as defence in depth, or why it matters for an attacker building a picture. Be honest when the answer is "small".]

### 7.3 Remediation

[The change, and its priority relative to the confirmed findings.]

---

## 8. Not identified within tested coverage

For each class below: what was tested, how, and what was observed. The full write-up for this section is in the negative results guidance that accompanies this template.

| Class | Where it was tested | Method | Result |
|---|---|---|---|
| [SQL injection] | [Endpoints and parameters] | [Error-based, time-based, differential] | [No differential response observed] |

> Guidance: "not identified within tested coverage" is the correct phrasing. "Not vulnerable" is a claim you cannot support, because you did not test everything.

---

## 9. Testing limitations

| Limitation | Effect on the assessment |
|---|---|
| [No production credentials] | [Authenticated functionality was tested with test accounts only; role-specific behaviour in production roles was not covered] |
| [Single request per endpoint] | [Rate limiting and brute-force protection could not be assessed] |
| [No browser automation for one flow] | [Client-side execution was not verified in a real browser] |
| [Five day window] | [Coverage concentrated on access control and input handling; business logic received limited attention] |

---

## 10. Remediation recommendations

### 10.1 Immediate: confirmed findings

| # | Finding | Recommended action |
|---|---|---|
| 1 | [Title] | [Action] |

### 10.2 Short term: potential findings

| # | Finding | Recommended action |
|---|---|---|
| 3 | [Title] | [Action] |

### 10.3 Low priority: informational

| # | Observation | Recommended action |
|---|---|---|
| 4 | [Title] | [Action] |

### 10.4 Verification required

| Item | Action needed |
|---|---|
| [For example: access control on other resource types] | [The test that would settle it, and who needs to authorise it] |

> Guidance: section 10.4 is where you put the things you suspect but could not test. It gives the client a reason to book a second phase, and it is honest about the edges of the first one.

---

## 11. Evidence index

| File | Description | Included |
|---|---|---|
| `evidence/F-01-request.txt` | [Full request for finding 1] | Yes |
| `evidence/F-01-response.txt` | [Full response for finding 1] | Yes |

[State any referenced evidence that is missing or was not retained, and why. A missing file named honestly is a small problem. A missing file discovered by the client is a large one.]

---

## 12. Conclusion

[What was found, in one paragraph, with the counts. What was not found, and over what coverage. What the client should do first. No new claims in the conclusion: everything here must already appear above.]
