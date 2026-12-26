---
name: legal-practice-management-playbook
description: >-
  Build a free Legal Practice Management module on Semantius. Use for requests
  to build a Legal Practice Management, law firm, legal matter, legal billing
  or trust accounting system, in any wording. Typical entities: Client,
  Matter, Department, Location, Matter Type, Timekeeper, Time Entry, Invoice,
  Invoice Line, Expense Entry, Billing Rate, Payment, Payment Allocation,
  Client Trust Ledger, Trust Account, Trust Transaction, Conflict Check,
  Conflict Match, Contact, Matter Party, Prebill, Invoice Adjustment,
  Origination Credit, Deadline, Matter Event, Fee Arrangement, Timekeeper
  Target, Billing Code, Trust Reconciliation. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
---

# Legal Practice Management Playbook

Build a Legal Practice Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Matter management. Entities: Client, Matter, Department, Location, Matter
  Type, Timekeeper. Enums: Practice Area.
- Time tracking. Entities: Time Entry, Timekeeper. Enums: Activity Type.
- Invoicing. Entities: Invoice, Invoice Line, Expense Entry, Time Entry.
  Enums: Fee Arrangement Type.
- Billing rates. Entities: Billing Rate, Timekeeper. Enums: Timekeeper
  Level.
- Expense tracking. Entities: Expense Entry. Enums: Expense Type.
- Client payments. Entities: Payment, Payment Allocation, Invoice. Enums:
  Payment Method.
- Trust accounting. Entities: Client Trust Ledger, Trust Account, Trust
  Transaction, Invoice.
- Conflict checks. Entities: Conflict Check, Conflict Match, Contact, Matter
  Party. Enums: Party Role.
- Contacts and matter parties. Entities: Contact, Matter Party. Enums: Party
  Role.
- Prebill review. Entities: Prebill, Expense Entry, Invoice, Time Entry,
  Timekeeper.

**Common:**

- Write-offs and credits. Entities: Invoice Adjustment, Invoice. Enums:
  Write-Off Reason.
- Origination credit. Entities: Origination Credit, Timekeeper.
- Deadlines. Entities: Deadline, Timekeeper. Enums: Deadline Type.
- Matter calendar. Entities: Matter Event, Timekeeper. Enums: Event Type.
- Fee arrangements. Entities: Fee Arrangement. Enums: Fee Arrangement Type.
- Billable hour targets. Entities: Timekeeper Target, Time Entry,
  Timekeeper.
- Standard billing codes. Entities: Billing Code, Expense Entry, Time Entry.
- Trust reconciliation. Entities: Trust Reconciliation, Client Trust Ledger,
  Trust Account, Trust Transaction.

**Also available:**

- Matter teams. Entities: Matter Team Member, Timekeeper. Enums: Matter Team
  Role.
- New matter approval. Entities: Matter Opening Request.
- Rate tables. Entities: Rate Table, Rate Table Line.
- Court cases. Entities: Court, Court Case, Jurisdiction.
- Document templates. Entities: Document Template, Matter Document. Enums:
  Document Type.
- Electronic billing. Entities: Electronic Bill Submission, Billing Code,
  Invoice, Invoice Line.
- Client intake. Entities: Inquiry, Contact. Enums: Decline Reason, Lead
  Source, Practice Area.
- Matter documents. Entities: Matter Document. Enums: Document Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Engagement letters. Entities: Engagement Letter.
- Bank statement matching. Entities: Bank Statement Line, Client Trust
  Ledger, Trust Account, Trust Reconciliation, Trust Transaction.
- Collections follow-up. Entities: Collection Activity, Invoice.
- Communication log. Entities: Communication, Contact.
- Referral sources. Entities: Contact, Inquiry, Referral Source.
- Retainer requests. Entities: Client Trust Ledger, Retainer Request,
  Trust Account, Trust Transaction.
- Split billing. Entities: Contact, Invoice, Matter Payer.
- Contact relationships. Entities: Contact, Contact Relationship.
- Deadlines from court rules. Entities: Court, Court Rule Set, Deadline,
  Deadline Chain, Deadline Rule, Jurisdiction, Matter Event.
- Ethical walls. Entities: Ethical Wall, Ethical Wall Member, Timekeeper.
- Dated rate table changes. Entities: Rate Table, Rate Table Assignment,
  Rate Table Line.
- Electronic signatures. Entities: Contact, Matter Document, Signature
  Request, Signature Request Signer.
- Event attendees. Entities: Calendar Event Attendee, Contact, Matter
  Event, Timekeeper.
- Matter budgets. Entities: Billing Code, Expense Entry, Matter Budget,
  Matter Budget Line, Time Entry.
- Matter stages. Entities: Matter Stage.
- Matter templates. Entities: Deadline, Matter Template, Matter Template
  Step, Matter Type.
- Bar admissions. Entities: Bar Admission, Jurisdiction, Timekeeper.
- Client billing guidelines. Entities: Billing Guideline, Expense Entry,
  Time Entry.
- Evergreen retainers. Entities: Client Trust Ledger, Evergreen Retainer,
  Retainer Request, Trust Account, Trust Transaction.
- Paper files. Entities: Physical File.
- File retention and destruction. Entities: File Disposition, Retention
  Rule.
- Intake questionnaires. Entities: Inquiry, Intake Answer, Intake Form,
  Intake Question.
- Conflict waivers. Entities: Conflict Check, Conflict Match, Conflict
  Waiver, Contact.
- Court filings. Entities: Court, Court Case, Court Filing.
- Flat fee installments. Entities: Fee Installment, Invoice, Invoice Line.
- Judge records. Entities: Court, Court Case, Judge.
- Online form submissions. Entities: Contact, Inquiry, Intake Answer,
  Intake Form, Intake Form Submission, Intake Question.
- Recurring fees. Entities: Invoice, Invoice Line, Recurring Fee.
- Client screening. Entities: Client Screening.
- Continuing legal education. Entities: Continuing Education Credit,
  Jurisdiction, Timekeeper.
- Insurance claims. Entities: Contact, Insurance Claim.
- Interest on overdue invoices. Entities: Interest Charge, Invoice.
- Payment plans. Entities: Invoice, Payment, Payment Plan, Payment Plan
  Installment.
- Discovery requests. Entities: Court Case, Discovery Request.
- Settlements. Entities: Client Trust Ledger, Contact, Expense Entry, Fee
  Arrangement, Settlement, Settlement Disbursement, Trust Account, Trust
  Transaction.
- Settlement offers. Entities: Settlement Offer.
- Expert witnesses. Entities: Contact, Expert Engagement.
- Referral fees. Entities: Contact, Referral Fee Agreement.
- Claimed damages. Entities: Damage.
- Client property. Entities: Client Property Item.
- Exhibits. Entities: Court Case, Exhibit, Matter Document.
- Liens. Entities: Contact, Lien.
- Medical records and bills. Entities: Contact, Medical Bill, Medical
  Record Request.
- Medical treatment. Entities: Contact, Medical Bill, Medical Treatment.
- Grant-funded matters. Entities: Grant, Grant Funding Source, Time Entry.
- Large cash payment reports. Entities: Cash Payment Report, Payment.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Department, Location)
- Human Resources and Payroll (Department, Location)
- Document Management
- E-Discovery
- Legal research
- Legal Marketing and Business Development
- Payment processing
- Court e-filing

Similar products: Actionstep, Centerbase, Clio, Filevine, MyCase, CARET
Legal, Smokeball, Litify, PracticePanther, SurePoint Pro.

**Notes (modeling facts the build applies):**

- Fee Arrangement holds what a fixed fee covers in its terms.
- Contact records that a person or company asked for legal help as a
  prospective client (duties to prospective clients).
- Conflict Match records the date the affected client consented in writing
  (conflict of interest rules).
- Conflict Match records the lawyer screened from the matter, the start date
  and the date the former client was notified (screening rules).
- Matter records the scope of work, the date the client signed the fee
  agreement and the date of the closing statement for a contingent fee
  (attorney fee rules).
- Matter records the outside firm that shares the fee, its share and the
  date the client agreed in writing (fee sharing rules).
- Matter records the amount to repay to Medicare from a settlement (Medicare
  law).
- Matter records the date the client's papers and property were returned
  (duties at the end of the work).
- Payment records the date a large cash payment was reported to the tax
  authority and the date the payer was notified (cash reporting law).
- Client records the date and result of the sanctions check (sanctions law).
- Timekeeper records the main bar admission with state, number and renewal
  date, and the date continuing education was last reported (attorney
  licensing rules).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `legal-practice-management` ("Legal Practice Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Engagement letters, Bank statement matching, Collections follow-up,
   Communication log, Referral sources and 41 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Write-offs and credits,
   Origination credit, Deadlines, Matter calendar, Fee arrangements,
   Billable hour targets, Standard billing codes, Trust reconciliation), and
   apply any feature choices already named in the request. Also available
   features (Matter teams, New matter approval, Rate tables, Court cases,
   Document templates, Electronic billing, Client intake, Matter documents)
   are included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Legal Practice Management" with slug `legal-practice-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
