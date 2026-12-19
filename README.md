<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
<img alt="Maheen Joga — BSc Computer Science, GISMA Berlin, SAP BDC certified. SAP S/4HANA integration, AWS, data pipelines" src="assets/header-light.svg">
</picture>

<br>

**Looking for** · Werkstudent roles in Berlin now · internship from March 2027 · junior cloud and SAP integration roles<br>
**Focus** · SAP S/4HANA integration · AWS (Lambda, S3, DynamoDB, Terraform) · data pipelines · Python and SQL<br>
**Certified** · SAP Business Data Cloud<br>
**Contact** · [maheenger06@gmail.com](mailto:maheenger06@gmail.com) · [LinkedIn](https://www.linkedin.com/in/maheenjoga) · [Portfolio](https://maheen-joga.github.io)

I'm a computer science undergraduate in Berlin, working through a degree that runs from
networks and databases into cryptography and applied statistics. I'm drawn to problems
where correctness is checkable rather than aesthetic — an integration that never overwrites a
newer record, a schema that can't hold bad data, a key derivation that's actually right — and I
try to take things end to end instead of stopping at a demo.

Alongside my studies I work as an **HR Assistant at an Amazon fulfilment centre**, where I
received an Innovation Pin for a LEAN process improvement and a set of ergonomic
proposals. Operations work has made me better at the unglamorous half of engineering:
writing a process down so somebody else can run it, and checking whether a change actually
helped.

<br>

## Featured work

### [sap-aws-sync](https://github.com/Maheen-Joga/sap-aws-sync) · SAP S/4HANA to AWS · *live*

Syncs business partner master data from the **SAP S/4HANA OData V2** API into AWS the way
production integrations have to: server-driven paging, retries that honour Retry-After, delta
loads with a watermark that only moves after a full successful run, data-quality checks, and
**versioned conditional writes** to DynamoDB so an old record never overwrites a newer one. Raw
pages are archived to S3. Deploys with Terraform and GitHub OIDC, no stored AWS keys. Running on AWS
every six hours; the first live run loaded 7,695 business partners. Built in public, real bugs
and fixes included.

<sub>`Python` · `SAP OData` · `AWS Lambda` · `S3` · `DynamoDB` · `Terraform` · `GitHub Actions`</sub>

### [cap-procurement-service](https://github.com/Maheen-Joga/cap-procurement-service) · SAP CAP on BTP

Purchase requisition approvals as a side-by-side SAP extension on the **SAP Cloud Application
Programming Model**. An **OData V4** service prices requisitions on the server and routes them by
amount to an Approver or a Director. **Segregation of duties** stops anyone approving their own
spend, status changes use **optimistic concurrency** so two approvers can't both win, and every
step is written to an audit trail. Suppliers are imported from the S/4HANA **API_BUSINESS_PARTNER**
in pages, and partners blocked in S/4HANA can't be ordered from. 20 tests in CI.

<sub>`SAP CAP` · `CDS` · `OData V4` · `Node.js` · `S/4HANA API` · `GitHub Actions`</sub>

### [s4-order-analytics](https://github.com/Maheen-Joga/s4-order-analytics) · order-to-cash data pipeline

Turns S/4HANA sales orders, deliveries and invoices into the KPIs a sales operations team watches:
on-time delivery, days from order to cash, unbilled backlog. **dbt** models on **DuckDB** deduplicate
delta loads, parse OData `/Date()/` values, count an item as delivered only when every partial
delivery is in, and leave cancelled invoices out. **36 data tests** run on every build, one of them
flagging orders whose header total disagrees with their items. Synthetic data in S/4HANA format,
plus an extractor for the SAP API sandbox.

<sub>`dbt` · `DuckDB` · `SQL` · `Python` · `data quality` · `GitHub Actions`</sub>

### [SAP Event Bridge](https://github.com/Maheen-Joga/sap-event-bridge) · cloud integration

Ingests SAP purchase order events and routes them to **S3 and DynamoDB** via Lambda. Duplicate
events are rejected with a conditional write; malformed ones go to a dead-letter queue and
are still archived for review. Infrastructure is defined in CloudFormation. 62-test suite,
mock SAP source included, not yet deployed to production.

<sub>`Python` · `AWS Lambda` · `S3` · `DynamoDB` · `CloudFormation` · `pytest`</sub>

### [VaultKey](https://github.com/Maheen-Joga/vaultkey) · encrypted password manager

Credentials are stored as **AES-256-GCM** ciphertext with a fresh 96-bit IV per value, and keys
are derived with **PBKDF2-HMAC-SHA256** at 600,000 iterations. Login passwords use bcrypt at cost 12,
every query is scoped to the owner, and **CSRF protection** covers every POST. A 22-test suite runs
in CI, and a [threat model](https://github.com/Maheen-Joga/vaultkey/blob/main/docs/THREAT_MODEL.md)
states the limit plainly: the key comes from a server secret, so this is not zero-knowledge yet.
Deriving the key from the login password is the next change.

<sub>`Python` · `Flask` · `cryptography` · `bcrypt` · `pytest` · `GitHub Actions`</sub>

### [ArbZG Shift Check](https://github.com/Maheen-Joga/arbzg-shift-check) · HR compliance

Validates work rosters against the German Working Hours Act (**§ 5, § 6, § 9, § 11 ArbZG**):
11-hour rest periods, daily hour limits, break requirements, Sunday and night-work rules.
Covers all 16 German state public holiday calendars. 126 tests. Ships a not-legal-advice
disclaimer by design.

<sub>`Python` · `pytest` · `labour law`</sub>

### [Warehouse Slotting Optimizer](https://github.com/Maheen-Joga/warehouse-slotting-optimizer) · operations research

Models warehouse aisle layouts and calculates pick-walk distances using **return and s-shape
routing**. Built with Python's standard library — zero external dependencies. Designed to
compare slotting policies and backtest against demand forecasts.

<sub>`Python` · `algorithms` · `operations research`</sub>

<details>
<summary><b>More projects</b> (11)</summary>

- **[dsgvo-audit](https://github.com/Maheen-Joga/dsgvo-audit)** · GDPR scanner for websites and Python projects, 14 rules, each citing the law or ruling
- **[share-safe](https://github.com/Maheen-Joga/share-safe)** · masks secrets and personal data in logs before they're shared
- **[lebenslauf](https://github.com/Maheen-Joga/lebenslauf)** · German CV and cover letter from one JSON file, with a grade converter
- **[mietvertrag-check](https://github.com/Maheen-Joga/mietvertrag-check)** · flags rental contract clauses German courts have struck down
- **[nebenkosten-check](https://github.com/Maheen-Joga/nebenkosten-check)** · checks a German service-charge statement: deadlines, costs a landlord may not pass on, wrong sums *(in progress)*
- **[WortZug Kit](https://github.com/Maheen-Joga/wortzug-kit)** · structured German translation with formal and colloquial variants
- **[B205 Messenger](https://github.com/Maheen-Joga/Message-application)** · multi-threaded TCP chat on a custom length-prefixed protocol
- **[Employee Attrition Analysis](https://github.com/Maheen-Joga/Employee-Attribution)** · which factors predict attrition, with documented test selection, in R
- **[Clinic Management System](https://github.com/Maheen-Joga/Clinic-Management-System-DB)** · 3NF MySQL schema with integrity enforced in the database
- **[german-letters](https://github.com/Maheen-Joga/german-letters)** · formal German letters laid out to DIN 5008, with the deadline worked out
- **Gomoku Agent** · five-in-a-row agent for a university AI tournament (code not public yet, [play it on my site](https://maheen-joga.github.io/#work))

</details>

<br>

## Stack

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg">
<img alt="Python, SQL, AWS Lambda, S3, DynamoDB, Terraform, SAP S/4HANA OData, SAP CAP, Node.js, dbt, DuckDB, GitHub Actions, Flask, pytest" src="assets/stack-light.svg">
</picture>

<br>

## Currently

Running **sap-aws-sync** live on AWS, and extending **cap-procurement-service** and
**s4-order-analytics**, toward cloud, SAP integration and data work in the German market. **SAP Business Data Cloud** certified. Open to Werkstudent roles in Berlin
and an internship from March 2027. German at B1 and climbing.

<br>

---

<sub>
English · Hindi · Deutsch (B1) &nbsp;•&nbsp;
<a href="https://maheen-joga.github.io">Portfolio</a> &nbsp;•&nbsp;
<a href="https://www.linkedin.com/in/maheenjoga">LinkedIn</a>
</sub>
