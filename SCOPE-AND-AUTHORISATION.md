# Scope and Authorisation

This is the first document in the repository because it is the first thing that happens in an assessment, and because getting it wrong makes everything after it worthless.

Testing a system you have not been authorised to test is not testing. It is unauthorised access, with your name on the requests, whatever your intentions were and whatever the person who asked you believed they were allowed to authorise.

---

## Written authorisation

Verbal approval is not authorisation. A message from a developer is not authorisation. A task in a project tracker is not authorisation. Authorisation is a document, signed by someone with the authority to sign it, that names the assets and the limits.

It needs to contain:

| Element | Why it matters |
|---|---|
| The legal entity authorising the test | The person who signs must be able to bind the organisation that owns the assets |
| The tester, by name or company | It authorises you specifically, not anyone who finds the document |
| The assets, by exact hostname or IP | "The website" is not an asset. A wildcard is a decision the client has to make explicitly |
| The testing window, with timezone | Requests outside the window are unauthorised, even if they are harmless |
| The permitted test classes | Whether exploitation, data extraction, or state changes are allowed, and to what extent |
| Prohibited actions | Denial of service, social engineering, physical access, persistence, and anything else the client excludes |
| Data handling rules | What you may store, where, for how long, and when you must delete it |
| An emergency contact | The number to call when something breaks at 2am, which is a when, not an if |
| Signature, name, title, date | An unsigned authorisation letter is a draft |

If any of the first six are missing, ask. The question costs an email. The alternative costs considerably more.

---

## From document to scope table

The authorisation document is prose. The thing you work from is a table.

| Asset | Type | In scope | Notes |
|---|---|---|---|
| `portal.acme-portal.example` | Web application | Yes | Two test accounts provided, one per tenant |
| `api.acme-portal.example` | REST API | Yes | Same accounts; rate limit agreed at 5 requests per second |
| `status.acme-portal.example` | Status page | Yes | Third-party hosted; hosting provider has approved testing of the page only |
| `acme-portal.example` | Marketing site | No | Excluded by the client; no testing, including passive requests |
| `vendor-status.example` | Third-party service | No | Not owned by the client; no authorisation exists to test it |

Two habits make this table useful.

**Version it.** Scope changes during an assessment. Keep the table versioned with dates, so that a request you made on day three can be checked against the scope in force on day three.

**Derive it from the document, not from reconnaissance.** The table is what the client authorised, not what you found. If your enumeration produces a hostname that is not in the table, the table does not expand. The finding goes into a question for the client.

![Scope boundary: four hostnames inside the agreed scope, three assets outside it including the parent domain and a third-party service, with a blocked arrow between them and a three step procedure for handling an asset found outside the boundary.](docs/img/scope-boundary.svg)

*Figure 1. The boundary. Discovery does not expand scope. Only a signed amendment does.*

---

## Rules of engagement

Authorisation says what you may touch. Rules of engagement say how you may touch it.

- **Rate limits.** Agreed in advance, applied from the first probe, not only during exploitation. Automated enumeration can knock over a small service just as effectively as an attack.
- **No destructive or state changing tests** beyond your own test objects, unless the client has agreed in writing to a specific test on a specific object.
- **Stop conditions.** What happens if you find evidence of an active compromise, reach real customer data, or cause an outage. Name the person you call and the number, before you need it.
- **Time of day.** Some clients require testing outside business hours. Respect it, including for scans that "only read".
- **Logging.** Keep your own record of every request. It is your defence if a question is ever raised about what you did.
- **Identification.** Some clients want a header identifying the test traffic so their monitoring team does not treat it as an incident. If they ask for it, send it on every request.

---

## When you find an asset outside the boundary

This is the moment the discipline is tested, because the interesting host is almost always the one nobody mentioned.

The procedure:

1. **Stop.** No request, no scan, no login attempt, no screenshot behind authentication. A DNS lookup you already ran is fine; a new one aimed at that host is not.
2. **Record.** The hostname, how you found it, when, and what made it look interesting. It belongs in the report as a discovered asset, not as a finding.
3. **Ask, in writing.** Tell the client what you found and ask whether they want it added to scope. Give them the sentence they need to sign.
4. **Wait.** Testing on that asset starts when the amendment is signed, not when the client replies "sure, go ahead" in a chat message.

There is a second, quieter version of this problem: an asset that is in scope on paper but hosted by a third party. The client can authorise testing of their own configuration and their own content. They usually cannot authorise testing of the hosting provider's platform, and their contract with that provider often forbids it. Treat a third-party hosted asset as out of scope until someone shows you the provider's permission.

---

## The assessment that arrives without authorisation

One pattern deserves its own section, because it is common and it catches people early.

A company sends a hiring assessment that asks you to find vulnerabilities in a domain. Sometimes the domain belongs to the company. Sometimes it belongs to one of their clients, and the client agreed. Sometimes nobody checked, and it belongs to neither of them.

The assessment brief is not authorisation. It is a request from someone who may not have the authority to grant one, sent by email, to a person they have not hired. Ask for the authorisation document naming the asset owner, the assets, the window and the permitted tests, or ask for a lab the company owns. If it does not arrive, do not test.

The arithmetic is simple. Declining an assessment costs you one opportunity. Testing a third party's production system without authorisation creates a legal exposure with your name on the requests, in a field where every future employer will search for your name. A company that cannot produce an authorisation letter for its own assessment is also telling you something about how it treats boundaries, and that is worth knowing before you accept a job there.

---

## Scope changes

Scope changes during an assessment more often than anyone expects. A new hostname appears, the client adds an API, a test that was excluded becomes relevant.

Every change goes through the same path: written amendment, updated scope table with a new version and date, and a note in the report saying what was tested under which version. A finding produced under an older version of the scope is still a finding, but the report has to be able to show that the request was authorised when it was made.

---

## Pre-flight checklist

Before the first request:

- [ ] The authorisation document is signed, dated, and names the assets I am about to touch.
- [ ] The scope table is built and versioned.
- [ ] The rules of engagement cover rate limits, prohibited actions, stop conditions and the emergency contact.
- [ ] I know what data I may store, where, and for how long.
- [ ] I know who to call if something breaks.
- [ ] Every hostname in my target list appears in the scope table.
- [ ] I have checked whether any in-scope host is hosted by a third party whose terms forbid testing.

---

## At close-out

- Keep only the evidence the client agreed you would keep, in the location they agreed.
- Delete everything else, and say what you deleted and when.
- Do not publish findings, screenshots, hostnames or write-ups, even anonymised, without written permission. An anonymised finding often identifies the target to anyone who knows the sector.
- If you want to reuse the work as a portfolio piece, ask, and expect the answer to be about structure rather than content: the method and the writing can be yours, the target and the findings cannot.
