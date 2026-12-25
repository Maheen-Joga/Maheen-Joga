<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
<img alt="Maheen Joga, BSc Computer Science at GISMA Berlin. SAP S/4HANA integration, AWS, data pipelines" src="assets/header-light.svg">
</picture>

I'm a computer science student in Berlin. I build tested software that moves business data between
SAP S/4HANA, AWS and the reports people rely on. Alongside my studies I work in HR at an Amazon
warehouse, where I started on the sorting floor.

**Available:** Werkstudent from February 2027 (up to 20 hours a week in the semester), internship from March 2027<br>
**Contact:** [maheenger06@gmail.com](mailto:maheenger06@gmail.com), [LinkedIn](https://www.linkedin.com/in/maheenjoga), [CV](https://maheen-joga.github.io/Maheen-Joga-CV.pdf)<br>
**Try the projects in your browser:** [maheen-joga.github.io](https://maheen-joga.github.io)

## Featured projects

<!-- project:sap-aws-sync -->
### [sap-aws-sync](https://github.com/Maheen-Joga/sap-aws-sync): SAP S/4HANA to AWS, live

Copies business partner data from the SAP S/4HANA sandbox into DynamoDB and S3 every six hours. It
handles paging, throttling and delta loads, and an old record never overwrites a newer one. The first
live run loaded 7,695 business partners. 54 tests, deployed with Terraform and no stored AWS keys.

`Python` `OData V2` `AWS Lambda` `DynamoDB` `S3` `Terraform` `GitHub Actions`

<!-- project:cap-procurement-service -->
### [cap-procurement-service](https://github.com/Maheen-Joga/cap-procurement-service): approvals on SAP CAP

Purchase requisition approvals as an SAP side-by-side extension. The server prices each requisition,
checks the cost-center budget and routes it by amount. You cannot approve your own request, and two
approvers clicking at once cannot both win. 23 tests.

`SAP CAP` `CDS` `OData V4` `Node.js`

<!-- project:s4-order-analytics -->
### [s4-order-analytics](https://github.com/Maheen-Joga/s4-order-analytics): order-to-cash data pipeline

Turns S/4HANA orders, deliveries and invoices into on-time delivery, days to cash and unbilled backlog.
36 data tests run on every build. Uses synthetic data in S/4HANA format.

`dbt` `DuckDB` `SQL` `Python`

<!-- project:vaultkey -->
### [VaultKey](https://github.com/Maheen-Joga/vaultkey): encrypted password manager

AES-256-GCM encryption, PBKDF2 key derivation, bcrypt logins and CSRF protection, with 22 tests. The
[threat model](https://github.com/Maheen-Joga/vaultkey/blob/main/docs/THREAT_MODEL.md) says plainly what
it does not protect against yet.

`Python` `Flask` `cryptography`

## More projects

**Cloud, operations and HR**
- [SAP Event Bridge](https://github.com/Maheen-Joga/sap-event-bridge): purchase order events into S3 and DynamoDB, each stored once. 76 tests on mocked AWS, not deployed
- [Warehouse Slotting Optimizer](https://github.com/Maheen-Joga/warehouse-slotting-optimizer): 53% less walking per order on its synthetic benchmark, standard library only
- [ArbZG Shift Check](https://github.com/Maheen-Joga/arbzg-shift-check): checks shift rosters against the German Working Hours Act. 126 tests

**Privacy and everyday Germany**
- [dsgvo-audit](https://github.com/Maheen-Joga/dsgvo-audit): finds common GDPR problems in websites and Python projects
- [share-safe](https://github.com/Maheen-Joga/share-safe): masks secrets and personal data before you share a log
- [mietvertrag-check](https://github.com/Maheen-Joga/mietvertrag-check): flags rental contract clauses that German courts have struck down
- [nebenkosten-check](https://github.com/Maheen-Joga/nebenkosten-check): checks a German service-charge statement *(in progress)*
- [german-letters](https://github.com/Maheen-Joga/german-letters): formal German letters with the deadline worked out
- [lebenslauf](https://github.com/Maheen-Joga/lebenslauf): German CV and cover letter from one JSON file
- [WortZug Kit](https://github.com/Maheen-Joga/wortzug-kit): German translation with formal and colloquial versions

**University**
- [B205 Messenger](https://github.com/Maheen-Joga/Message-application): multi-user TCP chat on its own message protocol
- [Employee Attrition Analysis](https://github.com/Maheen-Joga/Employee-Attribution): which factors predict attrition, in R
- [Clinic Management System](https://github.com/Maheen-Joga/Clinic-Management-System-DB): normalised MySQL schema

## Background

- **Languages:** English (fluent), Hindi (native), German (B1)
- **Work:** HR Assistant at Amazon Berlin since February 2026. Python and Django internship at Data Vision in 2025
- **Courses:** [Introducing SAP Business Data Cloud](https://badger.learning.sap.com/verify/xakic-doheb-rifut-hober-nimug), Fundamentals of Architecting on AWS
