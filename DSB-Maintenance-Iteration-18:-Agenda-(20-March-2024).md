## Meeting Details
- **Date and time:** 20/03/2024, 2:00pm – 4:00pm AEDT
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MThjMmE4MDgtNjIzYi00MTk3LWFjOGUtOTRkNzg4NjgwZDJh%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d)
- **Dial-in details:**
  - Meeting ID: 488 823 737 716  
  - Passcode: xiSk22
  - Dial In Number: +61 2 9161 1229
  - Phone Conference ID: 398246675#   
- **Chair:** Elizabeth Arnold, DSB
- **MI Solution Architect:** Hemang Rathod, DSB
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
- Requirements analysis
- Maintenance Iteration 18 Candidates
- Any other business

## Introductions
The purpose of this meeting is to:

- Discuss proposed solutions for Maintenance Iteration 18 candidates.

## Release Plan
* Staging MI18 candidates has commenced and will be published in v1.30.0.

## Open Consultations and Pending Proposals
A number of consultations are open for community feedback: See [issues open for feedback](https://github.com/ConsumerDataStandardsAustralia/standards/issues?q=is%3Aissue+is%3Aopen+label%3A%22Status%3A+Proposal+Pending%22%2C%22Status%3A+Open+For+Feedback%22).

## Future Work Plan
Review of January-March Quarter and new changes: See [DSB Future Work Plan Project board](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/23).

## Requirements analysis  

Domain | # | Issue | Comments
| - | - | - | - | 
Common | 610 | [Addition of an (18 or over) Age Verification Flag](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/610) | In progress, no update
Errors | 412 | [Proposal to change specific error codes from MUSTs to SHOULDs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/412) | May be withdrawn, ANZ to update |
| Security | 628 | [Addition of a DH-side endpoint for querying the status of a consent establishment flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/628) | In discussion with ADRs | 

## Maintenance Iteration 18 Candidates

The [Project Board](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19) shows the status of each candidate.
Domain | # | Issue | Change Type
| - | - | - | - | 
| Energy | 623 | [Add new pricing models to EnergyPlanContractV2](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/623) <br> **ACTION** Participants to review and comment on the issue. | Non-breaking | 
| Energy | 624 | [Improved structure for Solar Time Varying Tariffs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/624) | Breaking | 
| Energy | 625 | [Additional field to support Step Tariff calculations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/625) <br> **ACTION** DSB to describe proposed solution. | Breaking | 
| Energy | 627 | [EnergyPlanTariffPeriod - Change to daily supply charge](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/627) <br> **ACTION** Participants to review Option 2 and provide feedback on the issue. | Breaking | 
| MI 18 | 629 | [Maintenance Iteration 18 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/629) | Non-breaking | 
| CX | 557 | [Withdrawal of a SUI by an Account Holder leaving an "Empty" Authorisation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/557) | Non-breaking | 
| CX | 633 | [Collection Consents - Authorisation Amendment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/633) | Non-breaking | 
| Security | 543 | [refresh_token_expires_at and sharing_expires_at claims listed as MUST be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/543) <br> **ACTION** CBA to share findings on whether the claim is being used and what proportion of ADRs immediately introspect to determine the expiry when a token is issued. | To be determined | 
| Security | 631 | [Updates to 'Revoking consent' Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/631) | Non-breaking | 
| Security | 632 | [Concurrent consent support and cdr_arrangement_id](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/632) | Non-breaking | 
| Admin | 626 | [AuthorisationMetricsV2 abandonmentsByStage property descriptions and CDS Guide](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/626) | To be determined | 

## Any other business
Participants are invited to raise topics related to the Consumer Data Standards that would benefit from the groups' consideration.