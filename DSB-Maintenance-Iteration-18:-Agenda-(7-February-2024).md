## Meeting Details
- **Date and time:** 07/02/2024, 2:00pm – 4:00pm AEDT
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MThjMmE4MDgtNjIzYi00MTk3LWFjOGUtOTRkNzg4NjgwZDJh%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d)
- **Dial-in details:**
  - Meeting ID: 488 823 737 716  
  - Passcode: xiSk22
  - Dial In Number: +61 2 9161 1229
  - Phone Conference ID: 398246675#   
- **Chair:** Elizabeth Arnold, DSB
- **MI Solution Architect:** Brian Kirkpatrick, DSB
- **Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)
- **Maintenance issues:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues)
- **Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)
- **Maintenance Iteration Decision Proposal:** Consultation on [Decision Proposal 340 - Maintenance Iteration 18](https://github.com/ConsumerDataStandardsAustralia/standards/issues/340)
- **Maintenance Iteration meeting Plan and Minutes:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-18-Agenda-&-Minutes)

## Housekeeping
### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past and present and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda
- Introductions
- Release Plan
- Open Consultations and Pending Proposals
- Future Work Plan
- Maintenance Iteration Review
- Requirements Analysis
- Backlog Grooming for Maintenance Iteration 18
- Any other business

## Introductions
The purpose of this meeting is to:

- Undertake a Maintenance Iteration Review; 
- Update on Requirements Analysis for issues carried over from Maintenance Iteration 17; and
- Groom the backlog to consider candidates in Maintenance Iteration 18.

## Release Plan
* v1.29.0 was published on 21 December which incorporated the outcome MI17, a range of minor errata and [Decision Proposal 318 - Non-Bank Lending Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/318), [Decision Proposal 333 - Business Consumer Provisions](https://github.com/ConsumerDataStandardsAustralia/standards/issues/333), and [Decision Proposal 334 - Data Holder Dashboards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/334).
* There is a known issue with v1.29.0 where the [incorrect version for Energy Billing APIs was pulished](https://consumerdatastandardsaustralia.github.io/standards/#known-issues:~:text=Incorrect%20version%20of%20Energy%20Billing%20APIs).  This will be resolved at the earliest convenience.

## Open Consultations and Pending Proposals
A number of consultations are open for community feedback: See [issues open for feedback](https://github.com/ConsumerDataStandardsAustralia/standards/issues?q=is%3Aissue+is%3Aopen+label%3A%22Status%3A+Proposal+Pending%22%2C%22Status%3A+Open+For+Feedback%22).

## Future Work Plan
Review of January-March Quarter and new changes: See [DSB Future Work Plan Project board](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/23).

## Maintenance Iteration Review

In the past the DSB has conducted retrospectives on each iteration.  Mid 2023, due to declining contribution, the DSB made the decision to consult with the community on aspects of the Maintenance Iteration process that could be improved annually.  We'd like to take a few minutes in the first meeting to reassess the community's expectations of Maintenance Iterations.

https://miro.com/app/board/uXjVNzxv1Pk=/

## Requirements Analysis  

Domain | # | Issue | Comments
| - | - | - | - | 
CX | 616 | [Consumer's Data Holder(s) not available in ADR consent flow (potentially list not up-to-date)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/616)| DSB consulting with stakeholders, propose moving it to the backlog
CX | 563| [Recognition of corrected data in DH Dashboard](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/563)| DSB consulting with stakeholders
Common | 610 | [Addition of an (18 or over) Age Verification Flag](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/610) | In progress, no update
Errors | 412 | [Proposal to change specific error codes from MUSTs to SHOULDs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/412) | May be withdrawn, ANZ to update |
NFR | 604 | [Arrangements with large numbers (500+) of accounts](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/604) | NFR Working Group
NFR | 618 | [Modification Request for Stages of Get Metrics v5 "abandonmentsByStage" Object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/618) | Guidance required 
Documentation | 473 | [Add RFC8174 to list of normative references and update the use of Requirements Levels](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/473) | Move to backlog

## Backlog Grooming Maintenance Iteration 18 Candidates

Domain | # | Issue | Status 
| - | - | - | - | 
MI 18 | 629| [Maintenance Iteration 18 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/629) | | 
CX | 468 | [Secondary user approvals withdrawal standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/468) | | 
CX | 577 | [Withdrawal of a SUI by an Account Holder leaving an "Empty" Authorisation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/557) | | 
Security | 628 | [Addition of a DH-side endpoint for querying the status of a consent establishment flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/628) | | 
Banking | 630 |[Commercial Credit Card Structure under Get Account Details call](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/630) | | 
Admin | 626 | [AuthorisationMetricsV2 abandonmentsByStage property descriptions and CDS Guide](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/626) | | 
Documentation | 615 | [Plan Obligation Milestones for 2025](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/615) | | 

## Any other business
Participants are invited to raise topics related to the Consumer Data Standards that would benefit from the groups' consideration.