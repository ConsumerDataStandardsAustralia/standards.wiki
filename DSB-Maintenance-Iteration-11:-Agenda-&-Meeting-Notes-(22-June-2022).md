**Date and time:** 22/06/2022, 2:00pm – 4:00pm AEST

**Location:** WebEx

**Dial-in details:**
* https://treasuryau.webex.com/treasuryau/j.php?MTID=m1d45159837de8df8bae6d3b8bb693cc3
* Dial In Number: +61 2 9338 2221
* Dial In Access Code: 2652 195 1973
* Quick Dial: +61-2-9338-2221,,26532937148## Australia Toll 

**Chair:** Hemang Rathod, DSB

**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)

**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 249](https://github.com/ConsumerDataStandardsAustralia/standards/issues/249)

### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda
* Introductions
* Outstanding Actions
* Release plan
* Open / Active Decision Proposals
* Iteration 11 issues
* CRs for discussion
* Any other business
* Next Steps

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

# Introductions
This week is the sixth and final call of the 11th maintenance iteration. 

The purpose of the meeting is to review and close out the candidates that have been consulted on in the 11th maintenance iteration.

* Housekeeping
   * **Note**: Tentative MI11 call planned for next week to cover issues missed today
* [CRs for discussion](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-11%3A-Agenda-%26-Meeting-Notes-%288-June-2022%29/_edit#crs-for-discussion)

## Outstanding Actions

### Energy

- [ ] **DSB/AEMO** [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) DSB and AEMO to meet offline and agreed on an FDO for [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477). 
- [ ] **Retailers** to raise a ticket on energy usage data covering multiple FRMPs.  DSB to table this in their discussions with AEMO.
- This was discussed in recent meeting with AEMO, Biza and big 3 retailers. AEMO presented their analysis which indicated the scenario accounted for less than 1%.  Retailers have taken action to conduct analysis on their own data. Pending outcome, ticket may be required. 

### InfoSec
- [ ] **DSB** (In Progress) [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent.
* [x] **DSB** to confirm PAR requirement for `scope` and `client_id` outside the request object through review of upstream specs. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:
* [x] **DSB** to raise a change request and stage a proof of concept minimising the OpenID Provider Configuration End Point section to strip out parameters already required by upstream specs so that the CDS doesn't redundantly repeat normative references. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:
* [ ] **CBA** to raise a change request to drop encryption for the JARM token response. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:

### Register
- [x] INDUSTRY to provide feedback to indicate when data holders with multiple sectors will need to be represented in the Register for [Issue 481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481). :bulb:
- [x] **ACCC** to advise on what iteration [issue #481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481) should be resolved in.
- [ ] **DSB** to post early analysis on [issue 484](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) to determine whether its covered in [DP245](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245) or whether there is further work outside of the Decision Proposal. :bulb:
- [ ] **ACCC** to advise on whether MI12 is an appropriate iteration to resolve [issue #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431). :bulb:

**Register / DCR**
- [ ] DSB to stage the change for [Issue 491](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/491) and consider a patch release.

**Other**
- [ ] **DSB/ACCC**: **DSB** to work with **ACCC** to explore opportunities to reconcile actions raised during the Maintenance Iteration. 
- [ ] **ACCC** to provide feedback to the community on what their release schedule will look like. 

### MI11 Holistic Feedback


## Release plan
* [Decision Proposal 237](https://github.com/ConsumerDataStandardsAustralia/standards/issues/237) for MI 10 was approved by the Chair on 12 May 2022.
* V1.17.0 of the standards is now published and live.

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

|DP #|	Closing date|	DP|
|--|--|--|
|229|	Placeholder|	[Decision Proposal 229 - CDR Participant Representation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229)|
|248|	No closing date|	[Noting Paper 248 - Energy PRD](https://github.com/ConsumerDataStandardsAustralia/standards/issues/248)|

## Future Plan
**Review of Q1 and new changes:** https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Iteration 11 Issues
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

### Iteration 11 Progress

The following change requests are proposed for this iteration.

#### CRs under consultation

| Issue # | Sector | Change Request | Proposed Outcome| Change Type | Future Dated<br>Obligation (FD) | Affected Schema<br>(if applicable) | Affected Endpoint<br>(if applicable) | 
|---|---|---|---|---|---|---|---|
| Issue 472 | Energy | [Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) | Change Recommended | Non-Breaking | 15 Nov 2022 | [EnergyPlanControlledLoad](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyplancontrolledload) | | |
| Issue 495| Energy | [GetAgreedPaymentSchedule API - manualPayment section should have paymentFrequency instead of billFrequency field](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/495) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 502 | Energy | [Review ENUM values for representation of days in Energy Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/502) | Change Recommended | Change Recommended | 15 Nov 2022 | | |
| Issue 515| Energy | [Clarity around GET Metrics for AER, DELWP and AEMO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/515) | Change Recommended | Non-Breaking | 15 Nov 2022 | | |
| Issue 514 | Energy | [Get Usage For ... Shared Responsibility APIs Payload size](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/514) | Change Recommended | Non-Breaking | 15 Nov 2022 | | |
| Issue 512 | Energy | [Distributor needed for EnergyPlan.geography object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/512) | Change Recommended | Non-Breaking | 1 Oct 2022 | | |
| Issue 505 | Energy | [Representation of time within EnergyPlanDetail Schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/505) | Change Recommended | Non-Breaking | 15 Nov 2022 | | |
| Issue 499 | Energy | [Unknown field in Energy Secondary Data Holder OpenAPI spec](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/499) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 493 | Energy | [Get Transaction Detail - Client Error documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/493) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 461 | Energy | [Documentation Improvement: EnergyPlanContract.variation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/461) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 485 | CX | [Common Data Clusters altered for Energy Data Language](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 427 | CX | [Standards & Guidelines regarding Sponsored Accreditation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/427) |  See latest post in Issue 427 for more detail about what will be addressed in [DP229](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) and what has been covered by the CX Guidelines. | | | | |
|Issue 480 | Register | [1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480) | Under Consultation | | | | |
|Issue 484 |	Register | [1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) | Under Consultation | | | | |
| Issue 481 | Register | [Provide timeline of when multiple sectors per data holder brand will be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481) | Change Recommended | Non-breaking change | | | |
|Issue 486 |	Register | [Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) | Under Consultation | | | | |
|Issue 431 |	Register | [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) | Defer Proposed | | | | |
|Issue 507 |	Register | [FDO for data holders ignoring unsupported authorisation scopes to be set earlier than energy release date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507) | Under Consultation | | | | |
|Issue 510 |	Register | [Register API error codes need to be aligned with the CDS standardised error codes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510) | Change Recommended | Non-breaking change | | | |
| Issue 491 | Register / DCR | [ID Token algorithm support requirements are ambiguous](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/491) |  Documentation fix | Non-breaking change | | | |
| Issue 435 | InfoSec | [Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) | | | | | |
| Issue 458 | InfoSec | [FAPI 1.0 Non Normative Examples](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) | | | | | |
| Issue 172 | InfoSec | [Validation of client_id parameter in client authentication requests](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/172) | | | | | |
| Issue 200 | InfoSec | [Documentation defect in the non-normative example - DH calling the DR Revocation Endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/200) | Close issue | No change | | | |
| Issue 500 | InfoSec | [ADR should not initiate Authorisation Code Flow with PKCE if the Data Holder does not support this flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/500) | | | | | |
| Issue 447 | InfoSec | [CORS typos in CDR](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/447) | | | | | |
| Issue 479 | InfoSec | [Clarification on Minimum Algorithm Required for JARM](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/479) | Options presented | To be determined | | | |
| Issue 487 | InfoSec | [DCR APIs non-normative examples would benefit from clarification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/487) | Documentation fix |  Non-breaking change | | | |
| Issue 489 | InfoSec | [v1.15.0 More ambiguity into x-fapi-auth-date not less](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/489) | Documentation fix | Non-breaking change  | | | |
| Issue 411 | High Level Standards | [Clarification of x-fapi-interaction-id header](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/411) | Under Consultation | | | | |
| Issue 494 | High Level Standards | [Response payload structure description error](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/494) |  Documentation fix | Non-breaking change | | | |
| Issue 497 | Common APIs | [CommonEmailAddress - address format documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/497) |  Documentation fix | Non-breaking change | | | |
| Issue 409 | Non-Functional Requirements | [Dynamic Client Registration Response Time NFR](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/409) | Non-breaking change | | | | | 
| Issue 490 | Admin APIs | [Admin CDR OpenAPI specification missing error definitions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/490) |  Documentation fix | Non-breaking change | | | |
| Issue 492 | Admin APIs | [Admin API Definitions Request Body Incorrectly Nested](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/492) |  Documentation fix | Non-breaking change | | | |

#### Closed CRs
| Issue # | Sector | Change Request | Outcome | 
|---|---|---|---|
| Issue 78 | High Level Standards | [HTTP Header to be returned in the case where the request is not entirely well formed and a large page size is requested](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/78) | Close issue - No change | 

## CRs for discussion

### InfoSec
**(Urgent) [#521 Transition of required parameters in the CDR Arrangement JWT](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521)**

- For discussion
### Energy 

**[#495 GetAgreedPaymentSchedule API - manualPayment section should have paymentFrequency instead of billFrequency field](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/495)**
- Review feedback and agree on next steps
- **Summary of feedback**
   - Placement of `calculationType` and `paymentFrequencey`
   - Inclusion of `servicePointId`
      - Included as part of addressing the feedback to cater for scenarios where a single account may cover multiple service/connection points, each with its own distinct payment agreement. 
      - For example a customer having direct debit setup for property/connection point A and manual payments for property/connection point B. In this scenario, servicePointId would be used to identify which connection point the agreement is related to. 
      - If same payment agreement is used for all connection points within an account, servicePointId is not required. 
   - Access to `servicePointId`

**[#512 Distributor needed for EnergyPlan.geography object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/512)**
- Review feedback and agree on next steps

### CX
**[#485 Common Data Clusters altered for Energy Data Language](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485)**

- To discuss 

### Register
**[#486 Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486)**

- Review proposal

**[#507 FDO for data holders ignoring unsupported authorisation scopes to be set earlier than energy release date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507)**

- Discuss problem space and next steps


**[#480 1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)**

- Discuss problem space and next steps

**[#484 1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484)**

- Discuss problem space and next steps

**[#431 Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431)**

- Review Deferral

**[#481 Provide timeline of when multiple sectors per data holder brand will be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481)**

- Review Proposal

**[#510 Register API error codes need to be aligned with the CDS standardised error codes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510)

- Review Proposal


### MI11 Holistic Feedback
**[#511 Iteration 11 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/511)**

- Update on contributions to date


## Any Other Business


# Meeting Minutes
## Notes

### Progress on Outstanding Action Items


#### Energy

- [ ] **DSB/AEMO** [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) DSB and AEMO to meet offline and agreed on an FDO for [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477). 
	- This action will be carried over to the next MI
- [ ] **Retailers** to raise a ticket on energy usage data covering multiple FRMPs.  DSB to table this in their discussions with AEMO.
	- This action will be carried over to the next MI


#### InfoSec
- [ ] **DSB** (In Progress) [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent.
	- No details for secondary user will be made available however a flag for complex/joint accounts will be incorporated in a later MI.


#### Register
- [x] **INDUSTRY** to provide feedback to indicate when data holders with multiple sectors will need to be represented in the Register for [Issue 481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481). 
- [x] **ACCC** to advise on what iteration [issue #481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481) should be resolved in.
	- [Issue #481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481)  has been resolved, refer to GitHub for details.

#### Register / DCR
- [ ] DSB to stage the change for [Issue 491](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/491) and consider a patch release.
	- A patch release hasn't been necessary; the update will be addressed in [DP249]( https://github.com/ConsumerDataStandardsAustralia/standards/issues/249)

#### Other
- [ ] **DSB/ACCC**: **DSB** to work with **ACCC** to explore opportunities to reconcile actions raised during the Maintenance Iteration. 
	-	No update
- [x] **ACCC** to provide feedback to the community on what their release schedule will look like. 
	- This item will be moved to the Implementation Call. 


## CRs for discussion

### InfoSec
**(Urgent) [#521 Transition of required parameters in the CDR Arrangement JWT](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521)**

 - Discussed new options presented by the community.
 - Considered minimising cutover impact by continuing support for both methods without penalising shipping the form parameter. It was confirmed that ADRs are currently supporting this
 - Discussed relaxing the MUST for Self-Signed JWT claims validation to a SHOULD. This would mean ADRs must validate everything in the JWT but expect only the `cdr_arrangement_id` from some Data Holders
 - It would then leave the onus on Data Holders to uplift to ship all claims at a future date to improve their security posture.
 - Agreed that the DSB would write up the requirements for review and publish to the issue.

### Energy 

**[#495 GetAgreedPaymentSchedule API - manualPayment section should have paymentFrequency instead of billFrequency field](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/495)**
 - There were a number of issues raised in this CR resulting in the following outcomes:
	 - The intent of the endpoint was re-iterated - it is to provide details on how a consumer has elected to make payment/s
	 - Debate on inclusion of servicePoint due to the concern this change would force transformation of data which may not be possible with UTYPES and requires further Standards consultation in order to adopt a new feature.
		 - Preference is to retain the value as an array.
		 - [ ] **DSB** to assess if viable to remove servicePoint and keep the response as an array.

**[#512 Distributor needed for EnergyPlan.geography object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/512)**
 - There was agreement from participants on the call to introduce distributor as mandatory field, given that it only directly impacts EnergyPlan schema.
 - This change will be recommended to the Chair for approval.

**[#505 Representation of time within EnergyPlanDetail Schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/505)**
 - Concern that changing the timeString could have an impact on banking, refer [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339) as it already caters for it.
 - There was agreement from participants on the call to not update timestring as it impacts banking sector as well. If required in the future, it can be addressed via a separate CR.
 - This change will be recommended to the Chair for approval.

The following Energy CRs, in addition to a number of documentation fixes, have been consulted on and the proposed changes  documented on each ticket will be recommended to the Chair:
 - [#472 Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472)
 - [#502 Review ENUM values for representation of days in Energy Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/502)
 - [#515 Clarity around GET Metrics for AER, DELWP and AEMO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/515)
 - [#514 Get Usage For ... Shared Responsibility APIs Payload size](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/514)

### CX
**[#485 Common Data Clusters altered for Energy Data Language](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485)**

 - This proposal is limited to reorganising where data language for common customer sits within the CX standards, it does not change the corresponding technical standards.
 - This reorganisation involves aligning common customer language for Energy with Banking by removing the sector specificity and listing the details in a common section.
 - DSBs interprets this change as having no impact, however requests Banking participants consider this and advise.
 - With this additional clarification provided in the call Option 2 was supported, however there was some confusion where one participant preferred Option 1 to make no change.
	- The confusion is believed to stem from the mandatory nature of some fields that are not held about organisations in the Energy sector, however while these fields are mandatory an empty array is permitted.  These fields are required in the technical standards regardless of this change to the CX standards.
 - This change has been requested to be marked as urgent to support Energy sector testing commencing in July.
 - [ ] **DSB** to consider further and seek input from the Banking sector before finalising the recommendation on 29 June 2022.

### Register

**[#510 Register API error codes need to be aligned with the CDS standardised error codes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510)**

 - Concern there is insufficient time to make the changes proposed on this CR to meet Energy testing timeframes, both for the Register and participants.
 - Preference is to go live with the known inconsistencies in error codes and address this change at a later stage.
 - [ ] **DSB** to work with ACCC on appropriateness of bringing this in now  and provide commentary on the CR.

There was insufficient time in the call to discuss the Register issues listed, these will now be discussed when the Approvals and Documentation call is reconvened on 29 June.  

 - [#486 Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486)
 - [#507 FDO for data holders ignoring unsupported authorisation scopes to be set earlier than energy release date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507)
 - [#480 1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)
 - [#484 1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484)
 - [#431 Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431)
 - [#481 Provide timeline of when multiple sectors per data holder brand will be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481)

### MI11 Holistic Feedback
**[#511 Iteration 11 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/511)**

- Not discussed

### Any other business
 - N/A

### New Actions

#### Energy
 - [ ] **DSB** to assess if viable to remove servicePoint from [Issue #495](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/495) and keep the response as an array.

#### CX
 - [ ] **DSB** to consider [Issue #485](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485) further and seek input from the Banking sector before finalising the recommendation on 29 June 2022.

#### Register

 - [ ] **DSB** to work with ACCC on appropriateness of bringing [Issue #510](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510) in now and provide commentary on the CR.

### Next Steps

Resolve urgent Change Requests and reconvene the Approvals and Documentation call on 29 June 2022 to close out MI11.
