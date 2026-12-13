<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
<img alt="Maheen Joga — BSc Computer Science, GISMA Berlin" src="assets/header-light.svg">
</picture>

<br>

I'm a computer science undergraduate in Berlin, working through a degree that runs from
networks and databases into cryptography and applied statistics. I'm drawn to problems
where correctness is checkable rather than aesthetic — key derivation, protocol framing,
schema normalisation — and I try to take things end to end instead of stopping at a demo.

Alongside my studies I work as an **HR Assistant at an Amazon fulfilment centre**, where I
received an Innovation Pin for a LEAN process improvement and a set of ergonomic
proposals. Operations work has made me better at the unglamorous half of engineering:
writing a process down so somebody else can run it, and checking whether a change actually
helped.

<br>

## Selected work

### [sap-aws-sync](https://github.com/Maheen-Joga/sap-aws-sync) · SAP S/4HANA to AWS · *live*

Syncs business partner master data from the **SAP S/4HANA OData V2** API into AWS the way
production integrations have to: server-driven paging, retries that honour Retry-After, delta
loads with a watermark that only moves after a full successful run, data-quality checks, and
**versioned conditional writes** to DynamoDB so an old record never overwrites a newer one. Raw
pages are archived to S3. Deploys with Terraform and GitHub OIDC, no stored AWS keys. Running on AWS
every six hours; the first live run loaded 7,695 business partners. Built in public, real bugs
and fixes included.

<sub>`Python` · `SAP OData` · `AWS Lambda` · `S3` · `DynamoDB` · `Terraform` · `GitHub Actions`</sub>

### [VaultKey](https://github.com/Maheen-Joga/vaultkey) · encrypted password manager

Credentials are stored as **AES-256-GCM** ciphertext with a fresh 96-bit IV per value, and keys
are derived with **PBKDF2-HMAC-SHA256** at 600,000 iterations. Login passwords use bcrypt at cost 12,
every query is scoped to the owner, and **CSRF protection** covers every POST. A 22-test suite runs
in CI, and a [threat model](https://github.com/Maheen-Joga/vaultkey/blob/main/docs/THREAT_MODEL.md)
states the limit plainly: the key comes from a server secret, so this is not zero-knowledge yet.
Deriving the key from the login password is the next change.

<sub>`Python` · `Flask` · `cryptography` · `bcrypt` · `pytest` · `GitHub Actions`</sub>

### [Warehouse Slotting Optimizer](https://github.com/Maheen-Joga/warehouse-slotting-optimizer) · operations research

Models warehouse aisle layouts and calculates pick-walk distances using **return and s-shape
routing**. Built with Python's standard library — zero external dependencies. Designed to
compare slotting policies and backtest against demand forecasts.

<sub>`Python` · `algorithms` · `operations research`</sub>

### [WortZug Kit](https://github.com/Maheen-Joga/wortzug-kit) · structured German translation

A Python package that outputs **formal and colloquial** German variants alongside a word-by-word
lexicon. Strict schema validation ensures every result is machine-parseable. Built for
integration with LLM providers.

<sub>`Python` · `NLP` · `schema validation`</sub>

### [SAP Event Bridge](https://github.com/Maheen-Joga/sap-event-bridge) · cloud integration

Ingests SAP purchase order events and routes them to **S3 and DynamoDB** via Lambda. Duplicate
events are rejected with a conditional write; malformed ones go to a dead-letter queue and
are still archived for review. Infrastructure is defined in CloudFormation. 62-test suite,
mock SAP source included, not yet deployed to production.

<sub>`Python` · `AWS Lambda` · `S3` · `DynamoDB` · `CloudFormation` · `pytest`</sub>

### [ArbZG Shift Check](https://github.com/Maheen-Joga/arbzg-shift-check) · HR compliance

Validates work rosters against the German Working Hours Act (**§ 5, § 6, § 9, § 11 ArbZG**):
11-hour rest periods, daily hour limits, break requirements, Sunday and night-work rules.
Covers all 16 German state public holiday calendars. 126 tests. Ships a not-legal-advice
disclaimer by design.

<sub>`Python` · `pytest` · `labour law`</sub>

### [dsgvo-audit](https://github.com/Maheen-Joga/dsgvo-audit) · GDPR scanner

Static scanner for GDPR/DSGVO problems in HTML and Python projects. Fourteen rules: Google
Fonts loaded from Google's CDN, trackers without consent tooling, embeds that fire on page
load, plain-HTTP form targets, and more. Runs as a Claude skill or as a standalone CLI.
Each finding cites the relevant court decision or article.

<sub>`Python` · `Claude skill` · `static analysis`</sub>

### [share-safe](https://github.com/Maheen-Joga/share-safe) · log redactor

Masks secrets and personal data before logs leave a machine. Catches GitHub tokens,
passwords in connection strings, email addresses, and IP addresses with pattern rules, and
marks each redaction by category so reviewers know what was removed. Zero dependencies,
runs as a Claude skill.

<sub>`Python` · `Claude skill`</sub>

### [lebenslauf](https://github.com/Maheen-Joga/lebenslauf) · German CV and cover letter

Builds a German Lebenslauf and matching Anschreiben from one JSON file: tabular, newest first,
CEFR language levels, availability at the top for Werkstudent roles. Checks what recruiters
check, compares the CV with a job ad, and converts foreign grades with the **modified Bavarian
formula**. 67 tests, no dependencies, runs as a Claude skill or a CLI.

<sub>`Python` · `Claude skill` · `pytest`</sub>

### [mietvertrag-check](https://github.com/Maheen-Joga/mietvertrag-check) · rental contract checker

Reads a German lease and flags clauses courts have struck down: fixed renovation schedules,
deposits above three months' rent, oversized small-repair caps, blanket pet bans. **27 rules**,
each quoting the clause and citing the BGH ruling or BGB section, in English or German. 73 tests.

<sub>`Python` · `Claude skill` · `German tenancy law`</sub>

### [Gomoku Agent](https://github.com/Maheen-Joga/gomoku-engine) · game AI

A five-in-a-row agent written for a university AI tournament. Scores positions with a
heuristic that weighs line length and open ends, plays on a 9 × 9 board, and runs fully
in the browser as part of the portfolio site.

<sub>`Python` · `heuristic search` · `game AI`</sub>

### [B205 Messenger](https://github.com/Maheen-Joga/Message-application) · multi-threaded TCP chat

A client/server messenger on a **custom wire protocol** — an 8-byte length prefix framing a
UTF-8 JSON envelope over TCP. Group rooms, presence tracking, offline delivery and file
transfer, with a threaded server and SQLite persistence. Standard library only, no
third-party packages.

<sub>`Python` · `sockets` · `SQLite` · `Tkinter`</sub>

### [Employee Attrition Analysis](https://github.com/Maheen-Joga/Employee-Attribution) · applied statistics

Which factors actually predict attrition. The interesting part is test selection: chi-square
for the categorical pairing, **Mann-Whitney U** once income failed normality, Welch's t-test
where variances diverged — with the assumption checks documented rather than assumed.

<sub>`R`</sub>

### [Clinic Management System](https://github.com/Maheen-Joga/Clinic-Management-System-DB) · relational design

An outpatient clinic schema in **3NF**: 11 tables, ICD-10 coded diagnoses, two M:N bridge
tables, a circular FK resolved post-creation, and a cross-column CHECK keeping paid amounts
within billed amounts at the database layer rather than in application code.

<sub>`MySQL 8.0`</sub>

<br>

## Stack

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg">
<img alt="Python, R, MySQL, Flask, SQLite, TCP sockets, LaTeX, Git" src="assets/stack-light.svg">
</picture>

<br>

## Currently

Building **sap-aws-sync**, an SAP S/4HANA to AWS integration, toward cloud and integration work
in the German market. **SAP Business Data Cloud** certified. Open to Werkstudent roles in Berlin
and an internship from March 2027. German at B1 and climbing.

<br>

---

<sub>
English · Hindi · Deutsch (B1) &nbsp;•&nbsp;
<a href="https://maheen-joga.github.io">Portfolio</a> &nbsp;•&nbsp;
<a href="https://www.linkedin.com/in/maheenjoga">LinkedIn</a>
</sub>
