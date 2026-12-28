---
name: legal-practice-management-playbook
description: >-
  Build a free Legal Practice Management module on Semantius. Use for requests
  to build a Legal Practice Management, law firm, legal matter, legal billing
  or trust accounting system, in any wording. Typical entities: Clients,
  Matters, Contacts, Invoice Lines, Invoices, Expenses, Time Entries,
  Timekeepers, Conflict Check Results, Conflict Checks, Matter Parties,
  Deadlines, Payment Allocations, Payments, Trust Accounts, Trust
  Transactions, Billing Rates, Calendar Events, Prebills, Trust
  Reconciliations, Invoice Adjustments, Engagement Letters, Matter Team
  Members, Court Cases, Courts, Judges, Locations, Document Templates,
  Origination Credits, New Matter Requests. Agent-first system of record:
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

- Matter management. Entities: Clients, Matters, Contacts. Enums: Practice
  Area.
- Invoicing. Entities: Invoice Lines, Invoices, Clients, Expenses, Time
  Entries.
- Time tracking. Entities: Time Entries, Timekeepers.
- Conflict checks. Entities: Conflict Check Results, Conflict Checks,
  Clients, Contacts, Matter Parties. Enums: Party Role.
- Deadline tracking. Entities: Deadlines. Enums: Deadline Type.
- Expense tracking. Entities: Expenses. Enums: Expense Category.
- Payments. Entities: Payment Allocations, Payments, Clients, Invoices.
  Enums: Payment Method.
- Trust accounting. Entities: Trust Accounts, Trust Transactions, Clients.
- Billing rates. Entities: Billing Rates, Clients, Timekeepers. Enums:
  Timekeeper Class.
- Matter parties. Entities: Matter Parties, Contacts. Enums: Party Role.
- Matter calendar. Entities: Calendar Events. Enums: Event Type.
- Prebill review. Entities: Prebills, Expenses, Time Entries, Timekeepers.
- Trust reconciliation. Entities: Trust Reconciliations, Trust Accounts,
  Trust Transactions.

**Common:**

- Invoice adjustments. Entities: Invoice Adjustments, Invoices. Enums:
  Adjustment Reason.
- Engagement letters. Entities: Engagement Letters.
- Matter teams. Entities: Matter Team Members, Timekeepers. Enums: Matter
  Role.
- Court cases. Entities: Court Cases, Courts, Judges.
- Locations. Entities: Locations.
- Document templates. Entities: Document Templates. Enums: Document Type.
- Origination credits. Entities: Origination Credits, Timekeepers.
- New matter approval. Entities: New Matter Requests, Clients. Enums:
  Decline Reason.

**Also available:**

- Client intake. Entities: Leads, Contacts. Enums: Decline Reason, Lead
  Source, Practice Area.
- Billing codes. Entities: Billing Codes, Expenses, Time Entries.
- Retainer requests. Entities: Retainer Requests, Trust Accounts, Trust
  Transactions.
- File retention. Entities: File Dispositions, Retention Policies. Enums:
  Practice Area.
- Matter templates. Entities: Matter Template Tasks, Matter Templates,
  Deadlines. Enums: Practice Area.
- Communication log. Entities: Communications, Contacts.
- Court rule deadlines. Entities: Court Rule Sets, Deadline Rules, Courts,
  Deadline Chains, Deadlines. Enums: Deadline Type.
- Rate tables. Entities: Rate Table Rates, Rate Tables.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Conflict waivers. Entities: Clients, Conflict Checks, Conflict Waivers.
- Ethical walls. Entities: Ethical Wall Members, Ethical Walls,
  Timekeepers.
- Fee arrangements. Entities: Fee Arrangements.
- Matter budgets. Entities: Expenses, Matter Budget Lines, Matter Budgets,
  Time Entries.
- Matter documents. Entities: Matter Documents.
- Check requests. Entities: Check Requests.
- Contact relationships. Entities: Contact Relationships.
- Flat fees. Entities: Flat Fees.
- Billable hour targets. Entities: Billable Hour Targets, Time Entries,
  Timekeepers.
- Intake forms. Entities: Intake Form Answers, Intake Form Questions,
  Intake Forms, Leads.
- Matter types. Entities: Matter Types.
- Collections follow-up. Entities: Collection Activities, Invoices.
- Matter stages. Entities: Matter Stages.
- Billing guidelines. Entities: Billing Guidelines, Clients.
- Split billing. Entities: Billing Splits, Invoices.
- E-billing submissions. Entities: E-Billing Submissions, Invoices.
- E-signatures. Entities: Contacts, Matter Documents, Signature Requests,
  Signers.
- Matter closing. Entities: Closing Checklist Items.
- Bar admissions. Entities: Bar Admissions, Timekeepers.
- Docket entries. Entities: Court Cases, Courts, Docket Entries.
- Matter status updates. Entities: Matter Status Updates.
- Settlement offers. Entities: Settlement Offers.
- Referral tracking. Entities: Contacts, Referrals.
- Settlements. Entities: Expenses, Settlement Distributions, Settlements,
  Trust Accounts, Trust Transactions.
- Discovery requests. Entities: Discovery Requests.
- Physical files. Entities: Physical Files.
- Activity codes. Entities: Activity Codes.
- Audit response letters. Entities: Audit Response Letters.
- Client messages. Entities: Client Messages.
- Payment plans. Entities: Invoices, Payment Plan Installments, Payment
  Plans, Payments.
- Vendor bills. Entities: Expenses, Vendor Bills, Vendors.
- Safekeeping items. Entities: Safekeeping Items.
- Client risk assessments. Entities: Client Risk Assessments.
- Medical records. Entities: Contacts, Medical Bills, Medical Records.
- Damages. Entities: Damages.
- Insurance claims. Entities: Contacts, Insurance Claims.
- Liens. Entities: Contacts, Liens.
- CLE credits. Entities: Bar Admissions, CLE Credits, Timekeepers.
- Depositions. Entities: Depositions.
- Interest charges. Entities: Interest Charges, Invoices.
- Recurring fees. Entities: Recurring Fees.
- Sanctions screening. Entities: Contacts, Matter Parties, Sanctions
  Screenings.
- Exhibits. Entities: Exhibits.
- Cash payment reports. Entities: Cash Payment Reports, Payments, Trust
  Accounts, Trust Transactions.
- Grants. Entities: Grant Funding Sources, Grants.
- Bank statement lines. Entities: Bank Statement Lines, Trust Accounts,
  Trust Reconciliations, Trust Transactions.
- Calendar event attendees. Entities: Calendar Event Attendees, Calendar
  Events, Contacts, Timekeepers.
- Conflict check names. Entities: Conflict Check Names, Conflict Check
  Results, Conflict Checks.
- Departments. Entities: Departments.
- Intake form submissions. Entities: Intake Form Answers, Intake Form
  Questions, Intake Form Submissions, Intake Forms, Leads.
- Physical file checkouts. Entities: Physical File Checkouts, Physical
  Files.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Clients, Contacts, Departments, Locations, Vendors)
- Document management (Clients)
- eDiscovery
- Marketing and business development (Clients, Contacts)
- Human resources and payroll (Departments, Locations)
- Legal research

Similar products: Actionstep, Centerbase, Clio, Filevine, MyCase, Smokeball.

**Notes (modeling facts the build applies):**

- Conflict Check Result records the date of the affected client's written
  consent (conflict of interest rules).
- Conflict Check Result records the screened attorney, the screening date
  and the date of the notice to the former client (conflict of interest
  rules).
- Matter records the date the contingent fee closing statement was sent to
  the client (attorney fee rules).
- Matter records the outside attorney a fee is shared with, each share and
  the date of the client's written consent (attorney fee rules).
- Payment and Trust Transaction record whether the money was cash, the date
  Form 8300 was filed and the date the payer was told (cash reporting law).
- Client records the date and result of the last sanctions check (sanctions
  law).
- Matter records the date and result of the last client due diligence review
  (attorney conduct rules).
- Matter records the client property held, where it is kept and the date it
  was returned (client property rules).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Calendar sync (Calendar Events, Deadlines): Keep matter events and
  deadlines the same in the system and in each person's Outlook or Google
  calendar.
- Online card and bank payments (Invoices, Payments, Trust Transactions):
  Let clients pay invoices and trust deposits online by card or bank
  transfer through a payment processor.
- Accounting system sync (Expenses, Invoices, Payments): Send invoices,
  payments and trust transactions to the accounting system.
- Electronic signature (Engagement Letters): Send engagement letters and
  other documents for signature and take back the signed copy.
- Email filing (Communications, Matters): Save emails from Outlook or
  Gmail to the matter they belong to.
- Document generation (Document Templates, Matters): Fill a document
  template with the facts of a matter and save the finished document.
- Electronic billing files (Billing Codes, Invoice Lines, Invoices): Write
  invoices in the LEDES format that corporate clients' billing systems read.
- Document system link (Matters): Create and link a workspace for each
  matter in the firm's document management system.
- Bank feed (Trust Accounts, Trust Transactions): Take trust account
  transactions from the bank for the reconciliation.
- Court rules service (Court Rule Sets, Deadline Rules, Deadlines): Take
  current court rules from a rules service and calculate the deadlines of a
  matter.
- Automatic time capture (Time Entries): Watch work in email, documents
  and calls and propose time entries.
- Client portal (Communications, Invoices, Matters): Let clients see
  shared files, messages and invoices of their matter in a secure website.
- Court docket updates (Court Cases, Docket Entries): Take new docket
  entries of a case from the court's electronic system.
- Text messages with clients (Communications, Contacts): Send and receive
  text messages with clients and keep them on the matter.
- Online intake forms (Leads): Turn a form on the firm's website into a
  new lead.
- Electronic court filing (Court Cases, Docket Entries): Send documents to
  a court electronically and take back the filed copy.
- Document summaries by AI (Matters, Medical Records): Read documents on a
  matter with an AI model and write a summary with key facts and dates.
- Interest on overdue invoices (Invoice Lines, Invoices): Add interest to
  unpaid invoices on a schedule.
- Card charges to matters (Expenses): Bring charges on the firm's payment
  cards in and post each to its matter as an expense.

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
   Conflict waivers, Ethical walls, Fee arrangements, Matter budgets, Matter
   documents and 46 more. Just ask if you want to see the full list." This
   is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Invoice adjustments, Engagement
   letters, Matter teams, Court cases, Locations, Document templates,
   Origination credits, New matter approval), and apply any feature choices
   already named in the request. Also available features (Client intake,
   Billing codes, Retainer requests, File retention, Matter templates,
   Communication log, Court rule deadlines, Rate tables) are included only
   when the request or questionnaire chooses them.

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

   Before that response, write
   `legal-practice-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
