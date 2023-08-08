## Meeting Details
- **Date and time:** 25/07/2023, 2:00pm – 4:00pm AEST
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_M2RhMDE3N2MtMDczMS00NjY2LWFlMjktYTZlZmQyMzVmOTRj%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d)
- **Dial-in details:**
  - Meeting ID: 477 437 866 801 
  - Passcode: cJ5evt  
  - Dial In Number: +61 2 9161 1229
  - Phone Conference ID: 856 119 656#   
- **Chair:** Nils Berge, DSB
- **MI Solution Architect:** Brian Kirkpatrick, DSB
- **Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)
- **Maintenance issues:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues)
- **Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)
- **Maintenance Iteration Decision Proposal:** Consultation on [Decision Proposal 313 - Maintenance Iteration 16](https://github.com/ConsumerDataStandardsAustralia/standards/issues/313)
- **Maintenance Iteration meeting Plan and Minutes:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-16-Agenda-&-Minutes)

## Housekeeping

### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past and present and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda
- Introductions
- Release plan
- Open Consultations
- Future Work Plan
- Maintenance Iteration 16 candidates
- New Issues
- Any other business

## Introductions
The purpose of this meeting is to:
- Consult on iteration candidates for Maintenance Iteration 16 and check for new issues that may affect the iteration.

## Release plan
* Current version of the standards is 1.25.0 published on 8 July 2023, refer to the [release notes](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.25.0.html#v1-25-0-release-notes) for details.
* [Decision Proposal 322 - Update Get Metrics Endpoint Schedule](https://github.com/ConsumerDataStandardsAustralia/standards/issues/322) has been approved as an urgent change and is therefore currently undergoing a truncated consultation period.  It is likely it will be released as v1.26.0.

## Open consultations
The following consultations are open for community feedback: See [issues open for feedback](https://github.com/ConsumerDataStandardsAustralia/standards/labels/Status%3A%20Open%20For%20Feedback).

## Future Work Plan
Review of July-September Quarter and new changes: See [DSB Future Work Plan Project board](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/23).

## Maintenance Iteration 16 Candidates 

The following issues have been identified as candidates.
**NOTE:** Actions are denoted where a :bulb: appears and will be included in the discussion for the relevant issue.

Domain | # | Issue | Proposal Status | Change Proposed | Standards Staging link |
| - | - | - | - | - | - |
MI 16 | 599 | [Maintenance Iteration 16 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/599) | | | |
Banking | 229 | [Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) | :bulb: requires participant feedback to prioritise | | |
Banking | 593 | [Interest paid at maturity guidance for applicationFrequency in BankingProductDepositRate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/593) | Update description, Breaking change | Refer to issue | TBC |
Banking | 595 | [Use of additionalValue field in Product Eligibility Types](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/595) | Update descriptions, Non-breaking change | Refer to issue | [Link](https://github.com/ConsumerDataStandardsAustralia/standards-staging/compare/release/1.26.0...maintenance/595) |
Common | 376 | [Include FAX as CommonPhoneNumber purpose](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/376) | :bulb: requires participant feedback, if none it will be removed | | |
Schema | 469 | [Add isQueryParamUnsupported to MetaPaginated for schema validation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/469) | | | |
Errors | 412 | [Proposal to change specific error codes from MUSTs to SHOULDs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/412) | :bulb: requires participant feedback to determine if it should be included| | |

### New Issues 

- [issue 596](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/596) and use of `DOMESTIC` type for Payees that have details in an international format.
  - _Participant was requested to review the `INTERNATIONAL` schema as an alternative._ :bulb:
- 'Customer Present' and Performance Requirements of secondary data holders
  - _For customer present calls the `x-fapi-customer-ip-address` is not passed to the secondary data holder however the response time for those calls includes the secondary data holder which is consistently above 1.5 seconds._ 
  - _It was not DSBs intention to include the secondary data holder response times in Get Metrics for primary data holders._
  - Change Requests [#602](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/602) and [#605](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/605) have been raised and will be considered during this MI, raised with AEMO, and added to the agenda for NFR Workshops scheduled in August. :bulb:
- Expected behaviour for calls with large numbers of accounts
  - _e.g. 1,000, particularly C&I customers_
  - _DSB did not anticipate large numbers in these calls_
  - _Potential solution is to change the pagination limit for the API_
  - Change Request [#604](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/604) has been raised and will be considered for this MI, raised with AEMO, and added to the agenda for NFR Workshops scheduled in August. :bulb:
- Are primary data holders are expected to enforce thresholds for the secondary data holder?
  - _The secondary data holders have no visibility of consent, start time of session etc so are unable to manage this._
  - Change request [#603](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/603) has been raised and AEMO has been asked to investigate and advise on whether they can enforce the NFRs. :bulb:

## Any other business
Participants are invited to raise topics related to the Consumer Data Standards that would benefit from the groups' consideration.