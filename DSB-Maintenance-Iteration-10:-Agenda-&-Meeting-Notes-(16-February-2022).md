
**Date and time:** 16/02/2022, 2:00pm – 4:00pm AEDT

NOTE: meeting duration has been extended to 2 hours to accommodate Information Security, Register, Banking and Energy.

**Location:** WebEx

**Dial-in details:**
* https://treasuryau.webex.com/treasuryau/j.php?MTID=mf148de6a206fb95e1d25055ee9b7c90d
* Dial In Number: +61 2 9338 2221
* Dial In Access Code: 2653 293 7148
* Quick Dial: +61-2-9338-2221,,26532937148## Australia Toll 

**Chair:** Ivan Hosgood, DSB

**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)

**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 237](https://github.com/ConsumerDataStandardsAustralia/standards/issues/237)

### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only.  All recordings are kept securely, as are the transcripts which may be made from them.  No identifying material will be provided without the participant's consent.  Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.<br>We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda
* Introductions
* Outstanding Actions
* Release plan
* Obligation Dates
* Maintenance / Release Process Changes
* Open Decision Proposals: key consultation dates
* Future Plan
* Retrospective on Iteration 9
* Iteration 10 backlog
* Any other business


## Meeting notes
* Meeting Notes
* Next steps


# Introductions
This week is the first call of the 10th maintenance iteration. 

The purpose of the meeting is to perform a retrospective of the 9th maintenance iteration and to identify iteration candidates for the 10th maintenance iteration

* Housekeeping
* Overview, purpose and intended outcomes of the meeting


## Outstanding Actions
* [x] ANZ to create a change request to better support cursors for returning large result sets. - Closing, request deprioritised
* [x] (Issue #292) [IN PROGRESS] DSB to propose strawman solution - To be prioritised as part of MI #10
* [x] (Issue #291) [IN PROGRESS] DSB to propose strawman solution - To be prioritised as part of MI #10
* [x] (Issue #418) DSB will consult on a long-term strategic solution to resolve this issue however a short-term solution needs to be embedded to supports ADRs and DHs during the transition - Iteration candidate for MI #10
* [x] (Issue #418) DSB to verify that the ACCC can or is providing an operational process to distribute ADR domain lists to DHs ahead of activation and DCR requests - Participants encouraged to engage with ACCC's operations team via the [CDR Service Management Portal](https://cdrservicemanagement.atlassian.net/servicedesk/customer/portals) or via the [CDR Technical Operations Mailbox](mailto:CDRTechnicalOperations@accc.gov.au).
* [x] (Issue #426) [IN PROGRESS] DSB to discuss with ADRs whether any are currently allowing token reuse - Addressed in v1.15.0
* [x] (Issue #428) [IN PROGRESS] DSB to discuss CTS support for audience claim value for DHs calling the ADR revocation endpoint  - Addressed in v1.15.0
* [ ] (Issue #428) [IN PROGRESS] DSB to confirm that the ACCC is updating the CTS to test the proposed wording, not the current wording
* [x] (Issue #433) [IN PROGRESS] DSB to continue discussions with the ACCC on the CTS changes and provide a response back to the community - closed however [issue #453](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/453) has been raised to discuss the upper limits



## Release plan
* v1.16.0: Released 04/02/2022 incorporating [DP 222](https://github.com/ConsumerDataStandardsAustralia/standards/issues/222) and addressing defects from 1.15.0
* Future release dates yet to be confirmed

## Obligation Dates
Proposed obligation windows for 2022
| 2022 | |
|--|--|
| |	14th March|
| |	9th May|
| |	11th July|
| |	12th Sep|
| |	14th Nov|


| 2023 | |	
|--|--|
| |	13th March|
| |	8th May|
| |	10th July|
| |	11th Sep|
| |	13th Nov|

## Maintenance / Release Process Changes
* OAS 3.0 files will be published in parallel to OAS 2.0

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

|DP #|	Closing date|	DP|
|--|--|--|
|229|	Placeholder|	[Decision Proposal 229 - CDR Participant Representation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229)|
|225|	18/02/2022|	[Decision Proposal 225 - Data Recipient Security Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/225)|
|211|	Pending|	[Decision Proposal 211 - Scope of Risk-based Authentication and Identity Proofing Framework, Threat and Attack Model](https://github.com/ConsumerDataStandardsAustralia/standards/issues/211)|
|210|	Pending|	[Decision Proposal 210 - Transition to FAPI 2.0 Profile](https://github.com/ConsumerDataStandardsAustralia/standards/issues/210)|
|203|	No closing date|	[Normative Standards Review (2021)](https://github.com/ConsumerDataStandardsAustralia/standards/issues/203)|


## Future Plan
**Review of Q1 and new changes:** https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Iteration 9 Retrospective
Opportunity for the community to provide feedback on the [Iteration #9](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-9-agenda-&-minutes) process

Feedback recevied: [Extra information in the release notes #464](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/464)

## Iteration 10 Backlog
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)


### Iteration 10 Candidates

The following changes have been carried over from Iteration #9

| # | Sector/Domain | Change Request |	
|--|--|--|
|Issue 465 |	Register | [Confirm Register API 2022 release dates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/465) |
|Issue 452 | Register | [Deprecation and retirement dates for CDR Register superseded endpoint versions needs to be defined](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) |
|Issue 444 | Register |  [Add an unauthenticated GetDataHolderBrands endpoint exposed as a public API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) |
|Issue 443 | Register | [SSA definition: Deprecation of revocation_uri](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443) |
|Issue 431 | Register | [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) |
|Issue 418 | Register | [CDR Data Holders outbound connection whitelisting](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/418) |
|Issue 405 | Infosec | [Alternative mechanisms for OTP](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/405) |
|Issue 435 | Infosec |  [Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) |
|Issue 423| Energy | [Review of demand charges in energy billing transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/423) |
|Issue 438| Energy |  [Representing adjustment transactions within the Billing Payload for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) |
|Issue 439| Energy |  [Review Pricing Model & Time Zone attributes within Account Detail Payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) |


### Proposed change requests

The following change requests have been proposed for this iteration:

| # | Sector/Domain | Change Request |	
|--|--|--|
| Issue 459 | Register | [Sector Agnostic Register APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/459) |
| Issue 292 | Banking | [Credit card balance plans and payment hierarchy: inadequate information within the CDS](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292) |
| Issue 291 | Banking | [Credit card loyalty program data: significant gaps and lack of structure](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291) |
| Issue 462 | Banking | [Make additional account attributes available in bulk standards-maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/462)
| Issue 463 | Banking | [Account holder name(s)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/463)
| Issue 470 | Banking | [Overloading of banking language for scopes / data clusters](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/470)
| Issue 471 | Banking | [Additional credit card fields standards-maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/471)
| Issue 448 | Energy | [EnergyPlanDiscounts contains optional fields that should be conditional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/448) |
| Issue 449 | Energy | [EnergyPlanSolarFeedInTariff days field should be mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/449) |
| Issue 456 | Energy | [Updates required to a property and the example provided in EnergyPlanSolarFeedInTariff schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/456) |
| Issue 457 | Energy | [Energy - Get Service Point Detail register suffix should be optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/457)
| Issue 472 | Energy | [Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) |
| Issue 475| Energy | [Energy - Representation of Spot price based contracts for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/475) |
| Issue 474 | Energy | [Update description of energy API attributes (where applicable) to specify which rates are GST exclusive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/474) |
| Issue 476 | Energy | [Modify Energy concessions structure to allow non-fixed (e.g. daily, monthly etc.) concessions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476) |




## Any other business

* Address any other business arising from the community
