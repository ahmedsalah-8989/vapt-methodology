# Acme Cloud Web Application Security Assessment

> **Fictional example.** This report is a worked example written for this repository. The client, the domain `acme-portal.example`, the accounts, the findings, the evidence files and the CVSS scores are all invented. `.example` is a reserved top-level domain, so none of these hostnames can resolve to a real system. Nothing here describes a real organisation, a real engagement or a real vulnerability.

## Document control

| Field | Value |
|---|---|
| Client | Acme Cloud (fictional) |
| Report title | Customer support portal and API security assessment |
| Assessment window | 10 November 2026 to 14 November 2026, UTC+2 |
| Authorisation reference | AC-2026-0417, signed 6 November 2026 |
| Prepared by | Ahmed Salah Helmy, Junior Penetration Tester |
| Report version | 1.0 |
| Issue date | 20 November 2026 |
| Classification | Confidential: Acme Cloud and named recipients only |

---

## 1. Executive summary

Acme Cloud asked for an assessment of its customer support portal and the API behind it, over a five day window in November 2026. Testing covered the web application, the REST API and the configuration of both, using two test accounts in two separate tenants provided by the client.

The assessment identified two confirmed findings, one potential finding and one informational observation. The most serious is an access control defect in the attachment download endpoint, which allows an authenticated user in one tenant to read attachments belonging to another tenant by changing a numeric identifier. Identifiers are sequential, so the issue is enumerable. The second confirmed finding is reflected script execution in the portal search page, which requires a victim to follow a crafted link.

The pattern behind the confirmed findings is the same: the application checks who you are and does not consistently check what you are allowed to reach. That is a design problem rather than two isolated bugs, and the remediation section treats it that way.

No denial of service testing, no social engineering and no testing of the mobile applications was performed. Authenticated coverage was limited to the two roles provided. Rate limiting and the password reset flow could not be assessed within the agreed rules of engagement, and both are named in section 1.3 rather than left as implied coverage.

### 1.1 Finding classification

| # | Finding | Asset | Classification | Severity |
|---|---|---|---|---|
| 1 | Cross-tenant access to ticket attachments | `api.acme-portal.example` | Confirmed | 7.7 High |
| 2 | Reflected script execution in portal search | `portal.acme-portal.example` | Confirmed | 6.1 Medium |
| 3 | Dangling DNS record pointing at a deprovisioned third-party project | `status.acme-portal.example` | Potential, execution not confirmed | Not scored |
| 4 | Missing security headers and version disclosure | All in-scope hosts | Informational | Not scored |

### 1.2 Not identified within tested coverage

The following classes were tested and not identified within the coverage described in section 2. This does not mean the application is free of them.

- SQL injection, on the login form, the search parameter and the ticket filter parameters
- Authentication bypass on the administrative interface
- Path traversal in the attachment download path
- File upload restriction bypass on the ticket attachment upload
- Token handling weaknesses in the session cookie and the API bearer token

### 1.3 Items that could not be determined

| Item | Why it could not be determined |
|---|---|
| Rate limiting and brute force protection on the login endpoint | The rules of engagement permitted a maximum of five authentication attempts per account per hour; the behaviour only becomes measurable across many more |
| Password reset flow | The flow is disabled for the test accounts provided, and enabling it required changes to production configuration that the client declined |
| Authorisation behaviour for the tenant administrator role | No administrator account was provided for testing |

---

## 2. Scope and methodology

### 2.1 Scope

| In scope | Notes |
|---|---|
| `portal.acme-portal.example` | Customer support portal; two test accounts, one per tenant |
| `api.acme-portal.example` | REST API behind the portal; same accounts; rate limit agreed at 5 requests per second |
| `status.acme-portal.example` | Status page; third-party hosted, provider permits testing of the page content only |

| Out of scope | Reason |
|---|---|
| `acme-portal.example` (marketing site) | Excluded by the client |
| `vendor-status.example` | Third-party service, not owned by Acme Cloud, no authorisation exists |
| Mobile applications | Not part of this engagement |
| Load, stress and denial of service testing | Prohibited by the rules of engagement |
| Social engineering | Prohibited by the rules of engagement |

Acme Cloud authorised testing of the assets above under reference AC-2026-0417, signed 6 November 2026, covering the window of 10 to 14 November 2026. One asset discovered during reconnaissance, `staging.acme-portal.example`, was not covered by that authorisation. It was recorded and reported to the client on 11 November, and no requests were sent to it. The client did not extend scope, so it was not tested and carries no findings.

### 2.2 Methodology

1. Passive reconnaissance: DNS records, registration data, TXT records naming third-party services.
2. Subdomain enumeration through certificate transparency, then resolution.
3. Live host probing and fingerprinting of in-scope hosts only.
4. URL inventory from the Wayback Machine CDX index and a passive URL collection tool.
5. Attack-surface triage, prioritising authentication, object access and data export endpoints.
6. Manual testing of authentication and session management with the two provided accounts.
7. Manual testing of horizontal and vertical access control across tickets, attachments and user records.
8. Manual testing of input handling on the search, filter and login parameters.
9. File upload and download handling.
10. Configuration review: response headers, TLS, error handling and information disclosure.

### 2.3 Constraints

- No accounts were created. Testing used the two accounts provided by the client.
- No data was modified outside the tester's own test objects.
- No bulk enumeration of identifiers was performed, in line with the agreed limits on data access.
- No denial of service, load or stress testing was performed.
- No testing was performed against the mobile applications or the marketing site.

---

## 3. Findings summary

### 3.1 Confirmed findings

| # | Finding | Asset | Severity | CVSS |
|---|---|---|---|---|
| 1 | Cross-tenant access to ticket attachments | `api.acme-portal.example` | High | 7.7 |
| 2 | Reflected script execution in portal search | `portal.acme-portal.example` | Medium | 6.1 |

### 3.2 Potential findings, execution not confirmed

| # | Finding | Asset | What would confirm it |
|---|---|---|---|
| 3 | Dangling DNS record pointing at a deprovisioned third-party project | `status.acme-portal.example` | A controlled claim of the third-party project name, under a written scope amendment |

### 3.3 Informational observations

| # | Observation | Asset |
|---|---|---|
| 4 | Missing security headers and version disclosure | All in-scope hosts |

---

## 4. Confirmed finding 1: cross-tenant access to ticket attachments

**Target:** `api.acme-portal.example`, `GET /api/v1/tickets/{ticket_id}/attachments/{attachment_id}`

**Classification:** Confirmed

**Severity:** 7.7 High, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N`

### 4.1 What was observed

A ticket attachment can be downloaded by an authenticated user from a different tenant.

The ticket detail route enforces tenant ownership correctly: requesting ticket 1041 with an account from tenant B returns 403. The attachment route underneath that same ticket does not perform the same check. It verifies that the session is valid, resolves the ticket and the attachment by identifier, and returns a signed download URL.

Two accounts were used. Account A belongs to tenant A and has access to ticket 1041. Account B belongs to tenant B and has no relationship to ticket 1041.

```
GET /api/v1/tickets/1041/attachments/8821 HTTP/1.1
Host: api.acme-portal.example
Authorization: Bearer <token for account B>
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{"attachment_id": 8821, "ticket_id": 1041, "filename": "invoice-2291.pdf",
 "url": "https://files.acme-portal.example/s/…", "expires_in": 900}
```

The signed URL returned by that response downloads the file. The behaviour was reproduced with a second attachment identifier belonging to tenant A. Two control requests were also made: the ticket detail route returned 403 for the same ticket with account B's token, and the attachment route returned 200 for an attachment belonging to account B's own tenant.

The defect is a missing check rather than a weak identifier. Sequential identifiers make the issue easier to exploit, and they do not cause it.

### 4.2 Impact

Any authenticated user of any tenant can read any attachment in the system, given an identifier. Attachments on this platform include customer invoices, log bundles and screenshots pasted into support tickets. Identifiers are sequential integers, so an attacker with a single valid account can enumerate the whole attachment store without any special tooling.

The impact is cross-tenant: the data belongs to a different organisation, with its own users and its own authorisation boundary. That is why scope is scored as changed.

### 4.3 Evidence

`evidence/F-01-request.txt`, `evidence/F-01-response.txt`, `evidence/F-01-download.txt`, `evidence/F-01-ticket-route-control.txt`, `evidence/F-01-own-tenant-control.txt`

### 4.4 What was not demonstrated

- No bulk enumeration was performed. Three attachment identifiers were requested in total.
- No write, replace or delete operations were attempted against another tenant's objects.
- No administrative or billing data was accessed.
- The signed URL was requested once, to confirm that it serves the file, and the content was not read beyond identifying the file type.

### 4.5 Remediation

- Apply the ownership check that the ticket detail route already performs to the attachment route, by resolving the attachment through its parent ticket.
- Move the ownership check into a shared authorisation helper used by every endpoint that takes an object identifier, rather than adding a check to this endpoint alone.
- Add an integration test that requests an object from a second tenant and expects a 404, run against every endpoint that accepts an identifier.
- Keep the signed URLs short lived and scoped to a single object, which limits the window if a URL leaks but does not replace the authorisation check.
- Review the other resource types that accept identifiers (tickets, comments, users, exports) for the same pattern. The same class of defect is likely to appear more than once.

### 4.6 Verification

Repeat the request in 4.1 with account B's token and an attachment belonging to tenant A. The expected response is 404 or 403, with no attachment metadata in the body.

---

## 5. Confirmed finding 2: reflected script execution in portal search

**Target:** `portal.acme-portal.example`, `GET /portal/search?q=`

**Classification:** Confirmed

**Severity:** 6.1 Medium, `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`

### 5.1 What was observed

The `q` parameter is reflected into the results page inside an HTML attribute without encoding. A value containing a double quote and an event handler closes the attribute and executes in the page context.

```
GET /portal/search?q=%22%3E%3Cimg%20src%3Dx%20onerror%3Dalert(document.domain)%3E HTTP/1.1
Host: portal.acme-portal.example
```

```
HTTP/1.1 200 OK
Content-Type: text/html

<div class="results" data-query=""><img src=x onerror=alert(document.domain)>">
```

The payload executed in the browser and the dialog showed the portal's own origin. The page carries no Content-Security-Policy, so nothing at the browser level restricts inline script.

### 5.2 Impact

An attacker who persuades a logged-in user to follow a crafted link runs script in that user's session on the portal origin. The script can read the page, act as the user, and reach any endpoint the browser can reach with the user's session. Cookies are set `HttpOnly`, so the session token cannot be read directly from `document.cookie`; the practical impact is action on the user's behalf rather than token theft.

The search page is reachable without authentication, which makes the link easy to distribute, but the useful impact requires the victim to be signed in.

### 5.3 Evidence

`evidence/F-02-request.txt`, `evidence/F-02-response.html`, `evidence/F-02-browser.png`

### 5.4 What was not demonstrated

- No stored variant was found. Ticket subjects, comments and attachment filenames were tested with the same payloads and were encoded on output.
- No session token was extracted, because the cookie is `HttpOnly`.
- No attempt was made to deliver the link to a real user.

### 5.5 Remediation

- Apply contextual output encoding to every value written into the results page, including values written into HTML attributes.
- Use the templating engine's escaping by default and audit every place where raw output is explicitly allowed.
- Add `Content-Security-Policy` as defence in depth. Start in report-only mode, then enforce a policy that disallows inline script and inline event handlers. It reduces the impact of the next encoding mistake; it does not fix this one.
- Do not treat input filtering as the fix. The value only has to be encoded at the point where it is written into the page.

### 5.6 Verification

Repeat the request in 5.1. The expected response contains the encoded value in the attribute and no executable markup.

---

## 6. Potential finding 3: dangling DNS record pointing at a deprovisioned third-party project

**Target:** `status.acme-portal.example`

**Classification:** Potential, execution not confirmed

**Severity:** Not scored. If confirmed, the vector would be `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` for a provisional score of 8.1.

### 6.1 What was observed

The hostname is a CNAME to a project on a third-party status page provider. The provider no longer recognises the project: requesting the hostname returns the provider's "no application found for this hostname" page rather than the status page.

```
$ dig +short status.acme-portal.example CNAME
acme-status.thirdparty-status.example.

$ curl -sI https://status.acme-portal.example/
HTTP/2 404
server: thirdparty-status.example
```

The DNS record still points at the provider, and the provider still serves responses for that hostname. The project it points at appears to have been deleted without the DNS record being removed.

### 6.2 What was tried

- DNS lookups on the hostname and its parent domain, confirming the CNAME is live and the chain terminates at the provider.
- HTTP requests to the hostname, which returned the provider's unclaimed-project page with a 404.
- Review of the provider's public documentation on how project names are allocated to accounts.

### 6.3 Why execution was not confirmed

Claiming the hostname requires creating an account with the third-party provider and registering the project name that the CNAME points at. That is two actions outside the agreed rules of engagement: creating an account with a third party on the client's behalf, and placing content on a hostname under the client's domain. Neither is covered by the authorisation reference, and the second would produce exactly the outcome the finding warns about.

The test therefore stops at the signal. The provider's behaviour is consistent with a claimable project, and that is as far as the evidence goes.

### 6.4 Impact if confirmed

An attacker who registers the project name would control the content served at a hostname under the client's domain. That content can be used for phishing with a legitimate-looking address, and it sits inside the parent domain's cookie scope, which matters for any cookie set on the parent domain without a host-only flag. The practical result is a credible-looking page on the client's own domain, which is worth more to an attacker than a lookalike domain.

### 6.5 What would confirm it

A written scope amendment permitting a controlled claim: create the provider account, register the project name, publish a page containing a unique string, and confirm that the string is served at `status.acme-portal.example`. The record is then removed and the account closed, with the client watching the change.

### 6.6 Remediation

- Remove the CNAME record, or reclaim the project on the provider and repoint the hostname at it.
- Inventory DNS records against the services that are actually in use, and repeat it on a schedule. Dangling records accumulate slowly and are invisible until someone looks.
- Monitor certificate transparency logs for issuance against the domain, which surfaces both dangling records and unexpected certificates.

---

## 7. Informational observation 4: missing security headers and version disclosure

**Target:** all in-scope hosts

**Classification:** Informational

**Severity:** Not scored. Informational observations are not vulnerabilities.

### 7.1 What was observed

| Observation | Hosts |
|---|---|
| No `Content-Security-Policy` header on any HTML response | `portal.acme-portal.example`, `status.acme-portal.example` |
| No `X-Content-Type-Options: nosniff` header | All in-scope hosts |
| `Server: nginx/1.24.0` discloses the exact version | `portal.acme-portal.example`, `api.acme-portal.example` |
| `X-Powered-By: Express` discloses the framework | `api.acme-portal.example` |
| `Strict-Transport-Security` present with a one year max-age | All in-scope hosts |

### 7.2 Impact

None of these is exploitable on its own. They matter in two ways. The missing headers remove defence in depth that would reduce the impact of a future encoding mistake, which is directly relevant to finding 2. The version strings tell an attacker which published vulnerabilities are worth trying first, which shortens the reconnaissance phase of an attack that starts elsewhere.

The HSTS header is correctly configured and is noted so that the client does not spend time on it.

### 7.3 Remediation

- Add `Content-Security-Policy` in report-only mode, review the violations, then enforce a policy that disallows inline script.
- Add `X-Content-Type-Options: nosniff` to all responses.
- Strip `Server` and `X-Powered-By` at the reverse proxy rather than in the application, so that the fix survives framework upgrades.
- Priority is low relative to findings 1 and 2, and the CSP work overlaps with the remediation for finding 2.

---

## 8. Not identified within tested coverage

| Class | Where it was tested | Method | Result |
|---|---|---|---|
| SQL injection | Login form, `q` parameter, ticket filter parameters (`status`, `assignee`, `from`, `to`) | Error-based, boolean differential, time-based with three delay values and a control request | No differential response, no error output, no measurable delay |
| Authentication bypass | `/admin` interface, API administrative routes | Direct request without a session, session with a tenant user token, parameter and header manipulation | Redirect to login, or 403 with no content |
| Path traversal | Attachment download and export paths | Encoded and double encoded traversal sequences in the filename and path parameters | 400 or 404; no file content returned outside the attachment store |
| File upload restriction bypass | Ticket attachment upload | Content type and extension mismatch, double extension, content that does not match the declared type | Rejected on content inspection, not only on the declared type |
| Token handling | Session cookie, API bearer token | Cookie attribute review, token replay after logout, token in URL | `HttpOnly`, `Secure` and `SameSite=Lax` set; token invalid after logout; no token accepted in a URL parameter |

The method column matters as much as the result. "No SQL injection" is not a result. "Time-based payloads produced no measurable delay across four parameters, with a control request" is a result, and it tells the reader exactly how much confidence to place in it.

---

## 9. Testing limitations

| Limitation | Effect on the assessment |
|---|---|
| Two test accounts only, one per tenant, both with the standard user role | Behaviour for administrator and billing roles was not tested; vertical access control is only partially covered |
| Maximum of five authentication attempts per account per hour | Rate limiting and brute force protection could not be assessed |
| No bulk enumeration permitted | The confirmed access control defect was demonstrated on three identifiers; the total number of reachable objects was not measured |
| Password reset flow disabled for test accounts | A high-value flow for account takeover testing was not covered |
| Five day window | Coverage concentrated on access control, input handling and configuration; business logic received limited attention |
| No mobile application testing | The mobile clients may use different endpoints and their own authorisation logic |
| No source code review | Findings are based on observed behaviour; the underlying cause was inferred from responses, not read from code |

---

## 10. Remediation recommendations

### 10.1 Immediate: confirmed findings

| # | Finding | Recommended action |
|---|---|---|
| 1 | Cross-tenant attachment access | Apply the ticket route's ownership check to the attachment route, and move the check into a shared authorisation helper used by every endpoint that accepts an identifier |
| 2 | Reflected script execution | Contextual output encoding on the results page, including HTML attributes; CSP in report-only mode as defence in depth |

### 10.2 Short term: potential findings

| # | Finding | Recommended action |
|---|---|---|
| 3 | Dangling DNS record | Remove the CNAME or reclaim the provider project; add DNS inventory against active services to the operational checklist |

### 10.3 Low priority: informational

| # | Observation | Recommended action |
|---|---|---|
| 4 | Missing headers, version disclosure | Add `nosniff`, strip version headers at the proxy, and schedule the CSP work alongside finding 2 |

### 10.4 Verification required

| Item | Action needed |
|---|---|
| Access control on other resource types | The same cross-tenant test against tickets, comments, users and exports, with a second tenant account, under a new authorisation if the client wants it in a follow-up phase |
| Rate limiting | Agreed testing with a higher attempt limit on a single test account |
| Password reset flow | Enable the flow for a test account and authorise testing of it |
| Administrator role | Provide an administrator test account, or accept that vertical access control remains partially covered |

---

## 11. Evidence index

| File | Description | Included |
|---|---|---|
| `evidence/F-01-request.txt` | Full request for finding 1, with account B's token redacted | Yes |
| `evidence/F-01-response.txt` | Full response for finding 1 | Yes |
| `evidence/F-01-download.txt` | Signed URL request and response headers | Yes |
| `evidence/F-01-ticket-route-control.txt` | Control request: ticket detail route returns 403 for the same ticket with account B's token | Yes |
| `evidence/F-01-own-tenant-control.txt` | Control request with account B's own attachment | Yes |
| `evidence/F-02-request.txt` | Full request for finding 2 | Yes |
| `evidence/F-02-response.html` | Response body showing the unencoded reflection | Yes |
| `evidence/F-02-browser.png` | Browser screenshot of the executed payload | Yes |
| `evidence/F-03-dns.txt` | DNS lookups for the status hostname | Yes |
| `evidence/F-03-http.txt` | HTTP response from the status hostname | Yes |
| `evidence/F-04-headers.txt` | Response headers from each in-scope host | Yes |

No referenced evidence is missing. Screenshots have the address bar visible. The evidence files themselves are not published in this repository, because they are the part of a report that belongs to the client.

---

## 12. Conclusion

Two confirmed findings, one potential finding and one informational observation were identified across the portal, the API and the status page.

The confirmed findings share a cause: authentication is enforced consistently and object-level authorisation is not. Fixing the two endpoints without fixing the pattern will produce a third finding of the same kind at the next feature release, which is why the recommendation is a shared authorisation helper and a test that runs against every endpoint that accepts an identifier.

The potential finding is a DNS record pointing at a deprovisioned third-party project. It was not confirmed because confirming it required actions outside the agreed scope, and the client should treat it as a real operational risk until the record is removed.

No critical findings were identified. No data belonging to real customers was accessed during the assessment, and no state was changed outside the tester's own test objects.

---

### Notes on this example

The four findings were chosen to show one item in each class and a range of scoring outcomes: a high finding where the scope metric changes, a medium finding where user interaction is required, a potential finding that is not scored, and an informational item that is not a vulnerability.

The section order follows [REPORT-TEMPLATE.md](../REPORT-TEMPLATE.md). The classification reasoning behind each finding, and the CVSS arithmetic, are explained in [FINDINGS-TAXONOMY.md](../FINDINGS-TAXONOMY.md). The write-up of what was tested and not found is expanded in [negative-results.md](negative-results.md).
