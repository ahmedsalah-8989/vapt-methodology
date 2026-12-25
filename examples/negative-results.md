# Writing Negative Results

A report that lists only what was found tells the client half of what they paid for. The other half is what was tested and did not turn up anything, written so that the reader can judge how hard you looked.

This section is the one most often cut for length, and it is the one that protects everyone. The client gets an accurate picture of their coverage. The tester gets a record of what was in scope, in case a question arrives six months later about an incident that started somewhere else. And a junior tester who writes negative results carefully looks like someone who understands their own evidence.

---

## What a useful negative result contains

Four things, and none of them is the word "nothing".

1. **The class.** The specific vulnerability class, not "security issues".
2. **Where it was tested.** The endpoints, parameters, roles and accounts actually used.
3. **The method.** The techniques and payload families, plus any control request. This is the part that makes the result checkable.
4. **What was observed.** The response, status, timing or behaviour that led to the conclusion, and the coverage limit that goes with it.

Compare these two lines:

> SQL injection: not vulnerable.

> SQL injection: tested on the login form, the `q` search parameter and the four ticket filter parameters (`status`, `assignee`, `from`, `to`). Error-based payloads produced no database error output; boolean pairs produced identical response bodies and lengths; time-based payloads at three delay values produced no delay against a control request. Parameterised queries are likely in use; source code was not reviewed.

The second one is a piece of work. The first one is a sentence that means "I did not find anything and I am not going to tell you how hard I looked".

---

## The structure

A table works for most reports, and a table forces the method column to be filled in.

| Class | Where tested | Method | Result |
|---|---|---|---|
| [Class] | [Endpoints, parameters, roles] | [Techniques and payload families] | [Observed behaviour and the limit of the coverage] |

For classes that received substantial effort, a short paragraph under the table is worth more than a longer table row, because the reasoning matters. Use it when the absence of a finding was itself a decision, for example when a test would have required data you were not authorised to touch.

---

## Worked example

The table below is the negative results section from the [example report](example-report.md) on the fictional `acme-portal.example` target, expanded with the detail the report body compresses.

### SQL injection

Tested on the login form (`email`, `password`), the portal search parameter (`q`), and the four ticket filter parameters (`status`, `assignee`, `from`, `to`).

Error-based payloads produced no database error output and no change in response structure. Boolean pairs (`' AND '1'='1` against `' AND '1'='2`) produced identical bodies, identical lengths and identical timings. Time-based payloads at three delay values produced no measurable delay when compared with a control request without the payload. Stacked queries were not attempted, since the client's rules of engagement exclude state-changing payloads.

Conclusion: not identified within tested coverage. The consistent behaviour across all four parameters suggests parameterised queries, which was not confirmed because no source code review was performed.

### Authentication bypass on the administrative interface

Tested against `/admin` and the administrative API routes, with no session, with a standard tenant user token, and with manipulated headers and parameters (role, tenant, `X-Forwarded-For`, and a set of common debug parameters).

Every request without a session redirected to the login page. Every request with a standard user token returned 403 with no body content. No response contained administrative data or a partial administrative interface.

Coverage limit: no administrator account was available, so the behaviour of the administrative interface for a legitimate administrator was not observed, and a vertical privilege escalation defect that requires an authenticated starting point could not have been detected by this test.

### Path traversal in download and export paths

Tested on the attachment download path and the CSV export path, using encoded and double encoded traversal sequences in the filename and path parameters, plus absolute paths and null byte suffixes.

All attempts returned 400 or 404 with no file content. The application resolves attachments through an identifier rather than a path, which removes the traversal surface for that endpoint.

### File upload restriction bypass

Tested on the ticket attachment upload with a content type and extension mismatch, a double extension, and a file whose content did not match its declared type.

The application rejected the mismatched content on inspection rather than only on the declared type. The rejection was based on content, which is the behaviour you want. Stored files were not retrieved to confirm how they are served.

### Token handling

Reviewed the session cookie and the API bearer token: cookie attributes, behaviour after logout, and whether a token is accepted in a URL parameter.

The cookie is set with `HttpOnly`, `Secure` and `SameSite=Lax`. The token is invalid after logout. A token supplied as a URL parameter was not accepted. Token lifetime was not measured beyond the end of the test session.

---

## Items that could not be determined

These belong in their own subsection, separate from the negative results, because they are a different kind of statement. A negative result says "tested, nothing found". An undetermined item says "not tested, here is why".

| Item | Why it could not be determined |
|---|---|
| Rate limiting on the login endpoint | Five authentication attempts per account per hour were permitted; the behaviour only becomes measurable across many more |
| Password reset flow | Disabled for the test accounts; enabling it required a production configuration change the client declined |
| Administrator role behaviour | No administrator account was provided |

Writing this section costs a few lines and buys a great deal of trust, because it shows the tester knows where their own coverage stops. It also gives the client a clear list of what a follow-up phase would buy them.

---

## Language

| Avoid | Use |
|---|---|
| "Not vulnerable to X" | "X was not identified within tested coverage" |
| "No issues found" | "No issues were identified in the areas tested; see the limitations in section 9" |
| "The application is secure against X" | "The tested parameters behaved consistently with parameterised queries" |
| "Extensive testing" | "Four parameters, three payload families, with a control request" |
| "Nothing else was found" | Name the classes that were tested and the ones that were not |

The phrase "not identified within tested coverage" is doing real work. It says what you did and does not claim what you cannot know. A report that says "not vulnerable" invites the client to stop worrying about that class, and you cannot support that invitation.

---

## What not to do

**Do not pad the section with classes nobody tests.** Listing thirty vulnerability classes you did not test does not demonstrate coverage, it demonstrates a template. List the classes you actually tested, plus the ones the client asked about.

**Do not let a negative result contradict the findings.** If the report contains a reflected XSS finding, the negative results section cannot say XSS was not identified. Split by context: "reflected XSS was identified on the search parameter; stored XSS was tested on ticket subjects, comments and attachment filenames and was not identified."

**Do not use negative results as a substitute for limitations.** They answer different questions. Negative results say what you tested and did not find. Limitations say what you could not test at all.

**Do not write them from memory at the end of the engagement.** The method column is only accurate if you wrote it down while testing. This is the strongest argument for keeping a working log as described in [METHODOLOGY.md](../METHODOLOGY.md).

---

## A checklist

- [ ] Every class the client asked about appears, either as a finding or here.
- [ ] Every row names the endpoints and parameters actually tested.
- [ ] Every row names the method, including a control where a control was used.
- [ ] Every row states the coverage limit that goes with the result.
- [ ] Items that could not be tested are separated out, with the reason.
- [ ] No row claims absence of a class beyond what was tested.
- [ ] The wording matches the findings section, with no contradictions between them.
