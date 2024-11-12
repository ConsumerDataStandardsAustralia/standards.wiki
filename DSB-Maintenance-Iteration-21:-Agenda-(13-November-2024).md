## Meeting Details
- **Date and time:** 13/11/2024, 2:00pm – 4:00pm AEDT
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MDlkM2ZlYTQtODgxZS00MjRlLWI5MTItOTcwNjg1NjkwMDYw%40thread.v2/0?context=%7b%22Tid%22%3a%22e99d2042-c1e3-4d13-a60e-20d3bb39177c%22%2c%22Oid%22%3a%2262e6f9ec-e9d9-4a08-8f58-0a9463fccac8%22%7d)
- **Dial-in details:**
  - Meeting ID:  464 316 549 421  
  - Passcode: NiYjec 
  - Dial In Number: +61 2 6188 4842
  - Phone Conference ID: 969 637 712# 
- **Chair:** Mark Verstege, DSB
- **MI Solution Architect:** Hemang Rathod
- **Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)
- **Maintenance issues:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues)
- **Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)
- **Maintenance Iteration Decision Proposal:** Consultation on [Decision Proposal 356 - Maintenance Iteration 21](https://github.com/ConsumerDataStandardsAustralia/standards/issues/356)
- **Maintenance Iteration Meeting Schedule, Agenda and Meeting Notes:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-21-Agenda-and-Meeting-Notes)

## Housekeeping
### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past and present and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

### Time management of Maintenance Iteration Meetings (if required)
- After the first meeting to groom the backlog, if the number of candidates and the anticipated complexity of them indicates  timeboxing discussions is required, these time management practices will be put in place:
   - 5 minute delay will be removed. Meetings will commence at 2:00PM AEST.
   - Each discussion will be timed, if the discussion is not concluded within the allotted time, the discussion will be taken offline.
      - Allotted time will be determined based on the number of candidates in the iteration.
      - If the discussion on all issues has concluded and time remains, any issues scheduled for offline discussion can be revisited.
   - Start times will be estimated for each Domain and advertised when the Agenda is published.

# Agenda
- 15 min
  - Introductions
  - Release Plan
  - Actions
- 100 min
  - Candidate Finalisation
- 5 min
  - Any other business

## Introductions

The purpose of this meeting is to confirm the candidates that will be proposed in MI21. Actions will be carried over to MI21 where necessary. The Decision Document with approved candidates will be drafted and sent to the Chair for approval.

## Release Plan
* Current version is 1.32.0 released on 21 October 2024.
* Changes resulting from this MI will be incorporated in a new standards version (e.g. 1.33.0)
* The next future release is not currently planned

## Actions

* DSB to provide use cases and expected outcomes for authorisations based on account removal scenarios :heavy_check_mark:
  * Scenarios outlined in [#669 - Guidance for accounts becoming unavailable](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/669) 
* [519: Billing API Change](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/519): DSB to assess whether this change has been resolved :heavy_check_mark:
* [508: Provide APIs to automate onboarding of software products and provisioning of certificates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/508): DSB shall follow up with ACCC to ascertain current support :heavy_check_mark:
* [518: Deliver V2 of the GetDataHolderBrandsSummary API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/518): DSB to refer the change back to ACCC :heavy_check_mark:
* [659 - Enhancing CDR Adoption: Streamlining Account Selection and Improving Data Transparency](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/659): The community to provide views on a mandatory 'select all' functionality in account selection
* [656 - A status of POSTED should indicate the final update for a transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656)
  * Data Holders to investigate and provide a response if the proposed changes would have any implementation considerations adopting the proposal.
  * Data Holders to investigate and provide a response whether the lifecycle of transactions results in changes to posted transactions and what occurs in reversal scenarios - does this result in a change to the same transaction, or creation of a new transaction?
* [660 - Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660): DSB to draft the options for consideration :heavy_check_mark:
  * Option 1: Detailed technical outage information via Get Outages (including technical explanation, list of affected endpoints, list of affected data clusters, list of affected products or product categories, coded list of Data Quality and PS11 impacts)
  * Option 2: Allow DHs to deny data sharing at the account level via a Temporarily Unavailable error that is updated to include PS11 data latency issues
  * Option 3: Provide additional detail in the meta{} object for transactions and accounts where data latency is an issue
  * Option 4: Provide additional consumer notifications via the ADR, DH or both

## Candidate discussion
Domain | # | Issue | Comments
| - | - | - | - | 
| MI21 | 663 | [Maintenance Iteration 21 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/663) | Non-breaking
| General | 661 | [Obligation milestones for 2026 and 2027](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/661) | Non-breaking
| CX Guidelines | 674 | [CX Guidelines: Updates stemming from 2024 Consent Review changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/674) | |
| CX and Technical | 659 | [Enhancing CDR Adoption: Streamlining Account Selection and Improving Data Transparency](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/659). | <ul><li>CX Guidelines: Non-Breaking change</li><li>CX Standards: Further analysis required</li><li>Technical Standards: No change proposed</li></ul> |
| Admin | 655 | [Get Metrics V5 error metrics documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/655). |  |
| Security | 666 | [Retirement of OIDC Hybrid Flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/666) | Breaking change - solution proposed |
| Security | 540 | [Data Recipient Software Product unable to indicate optional idtoken encryption requirement](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/540) | Related to 666 |
| Security | 667 | [Clean up of Refresh Token requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/667) | Breaking change - solution proposed |
| Security | 654 | [Clarify Transaction Security requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/654). |  Non-breaking change |
| Banking | 664 | [New Enums for Voluntary disclosure of additional service overlays](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/664). | Breaking change - solution proposed. Related to 229 and 636 |
| Banking | 229 | [Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229). | Related to 664 and 636 |
| NFRs | 660 | [Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660). |  Pertains to Outages reporting and availability requirements |
| Banking | 656 | [A status of POSTED should indicate the final update for a transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656). |  Related to 553 |
| Banking | 657 | [Addition of LVR in the enumerated values list for constraintType](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/657) | |
| Banking | 553 | [Running balance available under transaction detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553) | | 
| Documentation | 473 | [Add RFC8174 to list of normative references and update the use of Requirements Levels](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/473) | |
| Security | 8 | [Adoption of detached signatures](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/8). |  |
| Security | 649 | [Inconsistent JARM error responses](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/649) | |
| Security | 650 | [Weaken JARM Encryption Requirements for ADRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/650) <br> Waiting on information about data holders who require encryption on JARM responses. | Carry over to MI21

## Any other business
Participants are invited to raise topics related to the Data Standards that would benefit from the groups' consideration.
