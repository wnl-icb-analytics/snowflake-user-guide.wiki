# Peer Review Process - Draft
🛑 **Note this is only a draft** 🛑

## Purpose
To ensure high-quality, robust, and maintainable code in the Snowflake environment through a structured peer review process. This process is essential to embedding a culture of accountability, learning, and continuous improvement.

## Core Principles
* No changes to production-level code without peer review
    * Includes all new objects, edits to existing objects, and reporting outputs
* Peer review must be documented
    * At minimum: reviewer, date, and brief summary
* Code comments and version logs are acceptable at this stage
    * All stakeholder-facing outputs must have a dedicated, peer-reviewed reporting layer (view)

## When to Review
* Prior to any promotion to production or shared environments
* For all stakeholder-facing outputs
* Code that materially changes logic, structure, or outputs

## Who Can Review
* Must be another analyst with sufficient familiarity
* Encouraged to be outside one’s immediate team where possible, but not mandatory
* Reviewer cannot be the original author or co-author

## How to Review
A brief but structured approach is encouraged:
* **Functionality**: Does the code do what it claims to do?
* **Clarity**: Is it understandable? Are comments and naming conventions followed?
* **Reproducibility**: Can someone else run it successfully?
* **Efficiency**: Are there any performance issues or unnecessary complexity?
* **Security & Governance**: Are data access, storage, and schema usage appropriate?

A short checklist or template will be developed to support this.

## Logging & Audit
* Peer review evidence to be stored within the project repo or shared folder
* In future: integrate with Git for version control and traceability

## Next Steps
* Open group discussion on how best to operationalise this
* Nominate a small group or individual to draft the checklist/template
* Pilot the process over the next sprint and refine

### Source
[Best Practice and Impact - Peer Review](https://best-practice-and-impact.github.io/qa-of-code-guidance/peer_review.html)