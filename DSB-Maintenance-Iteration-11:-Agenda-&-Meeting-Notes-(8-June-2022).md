**Date and time:** 08/06/2022, 2:00pm – 4:00pm AEST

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
This week is the fourth call of the 11th maintenance iteration. 

The purpose of the meeting is to confirm the candidates that we anticipate completing in the 11th maintenance iteration.

* Housekeeping
* Update on Energy specific iteration candidates for MI11 (to be discussed during Energy specific MI call on 14th of June)
* [CRs for discussion](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-11%3A-Agenda-%26-Meeting-Notes-%288-June-2022%29/_edit#crs-for-discussion)

## Outstanding Actions

### Energy

- [ ] **DSB/AEMO** [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) DSB and AEMO to meet offline and agreed on an FDO for [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477). 
- [ ] **Retailers** to raise a ticket on energy usage data covering multiple FRMPs.  DSB to table this in their discussions with AEMO.
- This was discussed in recent meeting with AEMO, Biza and big 3 retailers. AEMO presented their analysis which indicated the scenario accounted for less than 1%.  Retailers have taken action to conduct analysis on their own data. Pending outcome, ticket may be required. 
- [x] **DSB** to discuss ~~Solar Sponge requirements~~ controlled loads that have non-specific time of use description with EME and Red Energy.[Issue #472](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472).
- [x] **DSB** will raise a CR to address stepped solar feed in tariffs separate to [Issue #472](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472). 
   - [Issue # 520](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/520) raised.
- [x] **DSB** to prioritise [Issue #514](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/514) for discussion on 8/06/2022
- [x] **DSB** to assess and re-prioritise energy items that are more important for go-live and also consider the need to schedule an out of session energy specific MI call to resolve items required before Go Live.
   - An additional meeting has been scheduled to discuss Energy CRs on Tuesday 14/06/2022, the list of CRs to be discussed in captured in **[CRs under consultation](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-11%3A-Agenda-%26-Meeting-Notes-%288-June-2022%29/_edit#crs-under-consultation)** table.

### InfoSec
- [ ] **DSB** (In Progress) [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent.
* [ ] **DSB** to confirm PAR requirement for `scope` and `client_id` outside the request object through review of upstream specs. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:
* [ ] **DSB** to raise a change request and stage a proof of concept minimising the OpenID Provider Configuration End Point section to strip out parameters already required by upstream specs so that the CDS doesn't redundantly repeat normative references. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:
* [ ] **CBA** to raise a change request to drop encryption for the JARM token response. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) :bulb:

### Register
- [ ] ACCC to share the details of their plan to support [Issue 481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481). :bulb:
- [ ] INDUSTRY to provide feedback to indicate when data holders with multiple sectors will need to be represented in the Register for [Issue 481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481). :bulb:
 - [ ] **DSB** to determine whether [Issue #480](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480) might be better suited to a Decision Proposal and advise accordingly. :bulb:
- [ ] **DSB** to post early analysis on the [issue](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) to determine whether its covered in [DP245](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245)  or whether there is further work outside of the Decision Proposal. :bulb:
- [x] **DSB** to prioritise [Issue #486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) for discussion on 8/06/2022. 
- [x] **DSB** to prioritise [Issue #507](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507) for discussion on 8/06/2022.

**Register / DCR**
- [ ] DSB to stage the change for [Issue 491](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/491) and consider a patch release.

**Other**
- [ ] **DSB/ACCC**: **DSB** to work with **ACCC** to explore opportunities to reconcile actions raised during the Maintenance Iteration. 
- [ ] **ACCC** to provide feedback to the community on what their release schedule will look like. 


## Release plan
* [Decision Proposal 237](https://github.com/ConsumerDataStandardsAustralia/standards/issues/237) for MI 10 was approved by the Chair on 12 May 2022.
* V1.17.0 of the standards is now published and live.

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

|DP #|	Closing date|	DP|
|--|--|--|
|229|	Placeholder|	[Decision Proposal 229 - CDR Participant Representation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229)|
|240|	27 May 2022 |	[Decision Proposal 240 - ADR Metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/240)|
|245|	27 May 2022|	[Decision Proposal 245 - Enhancing Data Recipient Accreditation Negotiation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245)|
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
| Issue 472 | Energy | [Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) | Under consultation | Non-Breaking | 15 Nov 2022 | [EnergyPlanControlledLoad](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyplancontrolledload) | | |
|  ~Issue 477~ | ~Energy~ | ~[Secondary Data Holder Planned Outages and Status](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477)~ | ~Under consultation~ **Move to MI12** | Non-Breaking | ~15 Nov 2022~ **TBC** | | |
| Issue 495| Energy | [GetAgreedPaymentSchedule API - manualPayment section should have paymentFrequency instead of billFrequency field](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/495) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 502 | Energy | [Review ENUM values for representation of days in Energy Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/502) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 515| Energy | [Clarity around GET Metrics for AER, DELWP and AEMO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/515) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 514 | Energy | [Get Usage For ... Shared Responsibility APIs Payload size](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/514) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 512 | Energy | [Distributor needed for EnergyPlan.geography object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/512) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 505 | Energy | [Representation of time within EnergyPlanDetail Schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/505) | Under consultation | Non-Breaking | 15 Nov 2022 | | |
| Issue 499 | Energy | [Unknown field in Energy Secondary Data Holder OpenAPI spec](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/499) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 493 | Energy | [Get Transaction Detail - Client Error documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/493) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 461 | Energy | [Documentation Improvement: EnergyPlanContract.variation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/461) | Documentation fix | Non-Breaking | 15 Nov 2022 | | |
| Issue 485 | CX | [Common Data Clusters altered for Energy Data Language](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485) | In progress with TSY | | | | |
| Issue 427 | CX | [Standards & Guidelines regarding Sponsored Accreditation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/427) |  See latest post in Issue 427 for more detail about what will be addressed in [DP229](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) and what has been covered by the CX Guidelines. | | | | |
|Issue 480 | Register | [1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480) | | | | | |
|Issue 484 |	Register | [1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) | | | | | |
| Issue 481 | Register | [Provide timeline of when multiple sectors per data holder brand will be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481) | | | | | |
|Issue 486 |	Register | [Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) | | | | | |
|Issue 431 |	Register | [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) | | | | | |
|Issue 507 |	Register | [FDO for data holders ignoring unsupported authorisation scopes to be set earlier than energy release date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507) | | | | | |
|Issue 510 |	Register | [Register API error codes need to be aligned with the CDS standardised error codes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510) | | | | | |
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


### CX
**[#485 Common Data Clusters altered for Energy Data Language](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/485)**

- Consult on scope and timing required for any proposed changes to customer data language for the energy sector. 

### InfoSec
**(NEW) [Transition of required parameters in the CDR Arrangement JWT](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521)**
* General discussion

**[#458 FAPI 1.0 Non Normative Examples](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458)**

* Discuss OIDD and SSA changes
* Discuss sequence diagram

### Register
**[#507 FDO for data holders ignoring unsupported authorisation scopes to be set earlier than energy release date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507)**

- Describe the cost, benefit and impact on stakeholders, of moving the obligation date

**[#486 Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486)**

- Establish the priority of having a technical control considering other controls


**[#480 1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)**

- Discuss problem space and establish priority


**[#484 1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484)**

- Discuss problem space and establish priority

**[#431 Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431)**

- Establish priority

**[#481 Provide timeline of when multiple sectors per data holder brand will be supported](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481)**

- Establish priority


### Energy 
The following Energy issues will be discussed in today's call if time permits. Alternatively they will be covered in the Energy specific MI call on the 14th of June, along with the additional Energy issues that have been added to the **[CRs under consultation](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-11%3A-Agenda-%26-Meeting-Notes-%288-June-2022%29/_edit#crs-under-consultation)** table.

**[#505 Representation of time within EnergyPlanDetail Schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/505)**
- Recommendation to update the following fields to TimeString format
  * `timeOfUseRates.timeOfUse.startTime`
  * `timeOfUseRates.timeOfUse.endTime`
  * `demandCharges.startTime`
  * `demandCharges.endTime`

**[#502 Review ENUM values for representation of days in Energy Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/502)**
- Discuss options presented in [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/502#issuecomment-1145585541)

### MI11 Holistic Feedback
**[#511 Iteration 11 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/511)**

- Update on contributions to date


## Any Other Business




# Meeting Minutes
## Notes

### Progress on Outstanding Actions

### CRs for discussion

### Other Business

### New Actions

### Next Steps
