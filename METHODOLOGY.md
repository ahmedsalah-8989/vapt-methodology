# Methodology

An assessment is a sequence of narrowing steps. Each step turns a large unknown surface into a smaller list of things worth testing by hand, and each step leaves an artifact that the next step consumes. If you cannot name the artifact, the phase is not finished.

![Vertical flow of nine phases: authorisation and scope, passive reconnaissance, subdomain enumeration via certificate transparency, live host probing, URL inventory from archives, attack-surface triage, targeted manual testing, classification, reporting and close-out. Each phase carries the artifact it produces.](docs/img/methodology-flow.svg)

*Figure 1. The workflow. The first box is a gate rather than a stage: nothing after it happens until the authorisation is in writing.*

---

## 0. Authorisation and scope

Everything else in this document assumes this step is done. Before the first request leaves your machine you need written authorisation that names the assets, the testing window, the permitted test classes and the person who signed it.

Turn that document into a table of in-scope hostnames and keep it open while you work. Anything not in the table is out of scope, including hosts that look like they belong to the same product, hosts you found by accident, and hosts you are confident the client meant to include.

**Artifact:** an in-scope asset table with a version number and a date.

**Stop rule:** if the document is missing, unsigned, ambiguous, or names a domain the client does not appear to own, the assessment has not started. See [SCOPE-AND-AUTHORISATION.md](SCOPE-AND-AUTHORISATION.md).

---

## 1. Passive reconnaissance

**Purpose:** learn what the organisation exposes without sending it a single packet.

**Collect:**

- Registration and nameserver data, including when the domain was created and where it is hosted.
- DNS records: A, AAAA, MX, NS, TXT, CAA, and any service verification records. TXT records often name the SaaS products in use, which is a map of the third parties that can serve content on the domain.
- Certificate data (see phase 2).
- Public code, documentation, job adverts and support pages. A job advert for a "Senior Rails engineer, GraphQL, AWS" tells you the stack without touching the target.
- Technology fingerprints visible in public sources.

```bash
dig +short example.com A
dig +short example.com AAAA
dig +short example.com NS
dig +noall +answer example.com TXT
dig +noall +answer example.com MX
curl -s https://rdap.org/domain/example.com | jq '{events, nameservers, status}'
```

**Discipline:** record where each fact came from and when you saw it. A fact without a source is a rumour, and a rumour does not belong in a report.

**Artifact:** a recon notes file, one line per fact, with a source and a timestamp.

---

## 2. Subdomain enumeration through certificate transparency

**Purpose:** find hostnames that exist but are not linked from anywhere.

Every publicly trusted certificate is written to public Certificate Transparency logs. A logged certificate for `portal.example.com` is a public statement that the name was issued for, which makes CT the cheapest source of subdomains that no search engine will show you.

```bash
# Certificate Transparency, via the crt.sh JSON interface
curl -s 'https://crt.sh/?q=%25.example.com&output=json' \
  | jq -r '.[].name_value' \
  | tr ',' '\n' \
  | sed 's/^\*\.//' \
  | sort -u > ct-names.txt

# Passive enumeration tools read the same logs and add a few sources
subfinder -d example.com -all -silent >> ct-names.txt
sort -u ct-names.txt -o ct-names.txt
```

Two properties of CT matter for reporting. First, it is historical: a name can appear in the logs years after the service behind it was retired, which is exactly how dangling records are found. Second, a wildcard certificate collapses many names into one entry, so a short list does not mean a small estate.

Keep a source column for every name. Later, "where did this hostname come from" is a question you will have to answer, and "I think it was a certificate" is not an answer.

**Discipline:** enumeration is passive, but the names it produces are not automatically in scope. This is the phase where out-of-scope assets usually appear. Do not resolve or probe a name you are not authorised to test.

**Artifact:** a hostname list with a source for each entry.

---

## 3. Live host probing

**Purpose:** find out which names are alive, what they serve, and whether two hostnames are the same application behind different names.

```bash
httpx -l ct-names.txt \
  -ports 80,443,8080,8443 \
  -status-code -title -tech-detect -follow-redirects \
  -rate-limit 5 \
  -o live-hosts.txt
```

Record for each host: the final URL after redirects, the status code, the page title, the server and framework hints, the certificate subject, and a screenshot. The title alone separates a login page from a marketing site from a default install page, and a default install page is usually the most interesting thing you will find all day.

**Discipline:** probing is testing. It sends a request to someone else's server, so the rate limits in the rules of engagement apply here, not only during exploitation. A host that redirects to a third-party service is a third-party service; stop and read phase 5 before you go further.

**Artifact:** a live host table.

---

## 4. URL inventory from historical archives

**Purpose:** recover the endpoints the current interface no longer links to.

Navigation shows what the application wants you to see. Archives show what it used to expose: old API versions, admin panels, debug endpoints, and parameterised endpoints that were removed from the UI but not from the server.

```bash
# Wayback Machine CDX index
curl -s 'http://web.archive.org/cdx/search/cdx?url=*.example.com&output=json&collapse=urlkey&fl=original&limit=20000' \
  | jq -r '.[1:][] | .[0]' | sort -u > archive-urls.txt

# Other archive and URL sources
gau --subs example.com >> archive-urls.txt
sort -u archive-urls.txt -o archive-urls.txt

# The parameterised subset is where the testable endpoints are
grep '?' archive-urls.txt | sort -u > parameterised.txt
```

An archived URL is a hypothesis, not a finding. Many will return 404 and some will return a cached page rather than a live one. The value is in the paths and parameter names, which tell you what features exist and what they are called internally.

**Artifact:** a deduplicated URL list, with the parameterised subset separated out.

---

## 5. Attack-surface triage

**Purpose:** turn thousands of URLs into a short list you can actually test in the time you have.

Rank by function and data, not by how many times a scanner mentioned something. A useful order:

- Authentication, session and password reset endpoints.
- Anything that returns or exports data: reports, invoices, attachments, CSV exports, API list endpoints.
- Object identifiers in paths and parameters. These are the raw material for access control testing.
- Uploads and file handling.
- Admin and internal-looking paths, including anything with `internal`, `staging`, `old` or a version number in the name.
- Third-party integrations and webhook receivers.
- Older API versions. A `v1` sitting next to a `v2` usually means `v1` was not retired and is not maintained.

Build a table: asset, function, authentication required, data sensitivity, hypothesis, priority.

**Artifact:** a ranked test plan, one line per candidate. If a candidate has no hypothesis, it is not ready to test.

---

## 6. Targeted manual testing

**Purpose:** prove or disprove one hypothesis at a time.

Rules that keep the evidence usable afterwards:

- Change one variable per request. Two changes and a different response tell you nothing about which change caused it.
- Keep the full request and the full response, not a screenshot of the interesting line.
- Use your own accounts and your own data first. Read your own record through someone else's identifier before you consider touching anyone else's.
- Stop at proof. Once you have shown the impact, stop. Collecting more data than the proof requires turns a demonstration into an incident.
- No destructive payloads, no denial of service, no persistence, and nothing that changes state outside your own test objects, unless the authorisation says otherwise in writing.

Coverage areas, in the order that usually pays:

1. **Authentication and session.** Login, logout, password reset, session lifetime, cookie attributes, token handling.
2. **Access control.** Horizontal (same role, different owner) and vertical (different role). This is the highest-yield area in most web applications and the one scanners are worst at.
3. **Input handling.** Injection classes, template injection, and how the application reflects or stores what you send.
4. **File handling.** Upload restrictions, download authorisation, path handling.
5. **Business logic.** Price, quantity, workflow order, replay of a completed step.
6. **Client-side.** DOM handling, postMessage, third-party script inclusion.
7. **Configuration.** Headers, cross-origin policy, TLS, error handling, exposed metadata.

A scanner output is a list of candidates. Every scanner hit either becomes a hypothesis you test or gets discarded with a reason. "The scanner said so" is not a finding and will be the first thing a client challenges.

**Artifact:** request and response pairs, one folder per hypothesis, plus the working log described below.

---

## 7. Classification

**Purpose:** decide what survives into the report, and in which class.

Every observation becomes exactly one of: confirmed, potential, informational, or discarded. The tests and the language for each are in [FINDINGS-TAXONOMY.md](FINDINGS-TAXONOMY.md).

The short version: confirmed means you reproduced it in scope with evidence you can show and an impact you can state in one sentence. Potential means there is a concrete signal but you did not demonstrate execution. Informational means it is true and has no demonstrated security impact.

**Artifact:** the findings list, in the order it will appear in the report.

---

## 8. Reporting and close-out

Write the report from the working log and the evidence files, not from memory. Follow [REPORT-TEMPLATE.md](REPORT-TEMPLATE.md).

Then handle the data. Keep what the client agreed you would keep, delete the rest, and tell them what you deleted and when. Evidence from an assessment is a liability the moment the report is accepted, and a tester who still holds a copy of a client's customer records six months later has a problem they created themselves.

**Artifact:** the report, the evidence index, and a short note on data retained and destroyed.

---

## What to keep while you work

The working log is what makes the report writable a week later.

| Time | Asset | Request | Hypothesis | Result | Evidence file |
|---|---|---|---|---|---|
| 10:42 | `portal.acme-portal.example` | `GET /api/v1/tickets/1041` as user B | object access is not scoped to the tenant | 200, record belongs to tenant A | `ev/F-01-1041.txt` |

Two rules for the log. Write the entry when you run the request, not when you write the report. And put the evidence file name in the log at the same moment, because a response you cannot find again is a response you cannot cite.

Evidence files: raw request and response, screenshots with the address bar visible, and tool output saved rather than scrolled past. Name files by finding ID so the evidence index writes itself.

## Time and coverage

Say how long you had and what you spent it on. "Five days: two on authentication and access control, one on input handling, one on configuration, one on reporting" is more useful to a client than "extensive testing", because it tells them where the report is strong and where it is thin.
