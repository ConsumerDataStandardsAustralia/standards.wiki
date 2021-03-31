## DSB Maintenance Iteration 6 - Agenda & Meeting Notes (2021-03-31)

**Date and time:** 31/03/2021, 1pm - 2pm AEST (2pm - 3pm AEDT)  
**Location:** WebEx  
**Dial-in details:**  
* https://csiro.webex.com/csiro/j.php?MTID=mb6275e281ee11c0a310b1accec9aee37 
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 165 089 2474  
* Quick Dial: +61262464433,1650892474%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 161](https://github.com/ConsumerDataStandardsAustralia/standards/issues/161)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Future Plan](#future-plan): Review of Q1 and new changes
* [Open Decision Proposals](#open-decision-proposals): key consultation dates
* Iteration candidates
    * #360 - Client Authentication improvements for Admin API
    * #368 - Define deprecation date for PRD v2
    * #372 - Define deprecation date for Get Metrics v1 
    * #345 - Review property requirements in Get Metrics schemas
    * DP154/155/156 Enhanced Error Handling Feedback

* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
- [x] Create change request for setting the Get Metrics v1 retirement

## Future Plan

Review of Q1 and new changes:
https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Open Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
169 | **02/04/2021** | [Noting Paper - White Label Conventions](https://github.com/ConsumerDataStandardsAustralia/standards/issues/169) |
164 | 09/04/2021 | [Decision Proposal 164 - Endpoint Metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/164) |
165 | 16/04/2021 | [Decision Proposal 165 - Brand aware metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/165) |
168 | No closing date | [Decision Proposal 168 - Separate Consents / Authorisation Withdrawal](https://github.com/ConsumerDataStandardsAustralia/standards/issues/168) |
162 | No closing date | [Decision Proposal 162 - CX Standards / Joint Accounts / Authorisation Flow](https://github.com/ConsumerDataStandardsAustralia/standards/issues/162) |
160 | No closing date | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |

### Recently closed
| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
156 | Closed | [Decision Proposal 156 - Enhanced Error Handling: Custom Error Code Discovery Service](https://github.com/ConsumerDataStandardsAustralia/standards/issues/156) |
155 | Closed | [Decision Proposal 155 - Enhanced Error Handling: Error Code Catalogue](https://github.com/ConsumerDataStandardsAustralia/standards/issues/155) |
154 | Closed | [Decision Proposal 154 - Enhanced Error Handling: Error Code Payload Structure and Transition Arrangements](https://github.com/ConsumerDataStandardsAustralia/standards/issues/154) |
153 | Closed | [Decision Proposal 153 - Technical Standards Changes to Accommodate V2 Rules](https://github.com/ConsumerDataStandardsAustralia/standards/issues/153) |
158 | Closed | [Decision Proposal 158 - Participant capability discovery](https://github.com/ConsumerDataStandardsAustralia/standards/issues/158) |

## Changes for review

### #360 - Client Authentication improvements for Admin API

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/360 

Drafted changes: http://ec2-18-224-29-97.us-east-2.compute.amazonaws.com/#client-authentication

Proposed changes: https://github.com/ConsumerDataStandardsAustralia/standards-staging/tree/maintenance/360--option-b

### #368 - Define deprecation date for PRD v2

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/368

Proposed changes: https://github.com/ConsumerDataStandardsAustralia/standards-staging/tree/maintenance/368

### #372 - Define deprecation date for Get Metrics v1 

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/372

### #345 - Review property requirements in Get Metrics schemas

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/345

Proposed changes: https://github.com/ConsumerDataStandardsAustralia/standards-staging/tree/maintenance/345

### DP154/155/156 Enhanced Error Handling Feedback
Review feedback from the community

## Any other business



***
<br/><br/><br/><br/><br/><br/>


# Meeting Minutes
## Notes

* **Action:** ACCC/DSB to clarify when the CDR Register will be updated to support the alternative methods of client authentication presented in Issue #360
* **Action:** DSB to publish the PDF on error handling feedback - this will be responded to against the DP issue #s and request for feedback open for a short consultation
* **Action:** DSB to check correctness of changes to address #345. There may be additional changes to handle Rejection and Invocation metrics to make this clearer (e.g. should a '0' value always be responded on TPS for high priority if no high priority calls were made in the response period)

## Other business

## Next Steps
