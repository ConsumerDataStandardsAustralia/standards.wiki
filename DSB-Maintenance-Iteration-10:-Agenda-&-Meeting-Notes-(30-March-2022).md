
![image](https://user-images.githubusercontent.com/52149325/158479397-9626d32f-3949-464b-a7ba-01d7528ed736.png)


**Date and time:** 30/03/2022, 2:00pm – 4:00pm AEDT

NOTE: meeting duration is 2 hours to accommodate Information Security, Register, Banking and Energy.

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
* Open Decision Proposals: key consultation dates
* Iteration 10 issues
* Any other business


**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)


# Introductions
This week is the third call of the 10th maintenance iteration. 

The purpose of the meeting is to collaborate on issues targeted in the 10th maintenance iteration.

* Overview, purpose and intended outcomes of the meeting

## Outstanding Actions
* [ ] DSB will work through [Issue #464](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/464) to determine opportunities for improvement to address MI9 Retrospective.
* [ ] DSB to reach out to ADR contacts to assess priority of change for MI10 banking change requests [#291](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291) and [#292](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292).
* [ ] NAB to perform analysis on [Issue #229 Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) and advise on outcome in MI10 Meeting #2.
* [x] [Issue #438](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) A definition for Calculation Factor is required. Kingson EA to check and advise.  DSB will then draft up structure to accommodate proposed changes for comment.
* [ ] [Issue #439](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) DSB to propose solutions options to accommodate pricing models as an attribute of the charge instead of the contract.
* [ ] DSB to consider alignment of definition for BUSINESS DAYS and ENUM values for DAYS across sectors
* [x] [Issue #452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) DSB to propose deprecation dates on each new Register API version
* [x] [Issue #452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) DSB to model out scenarios for data holder behaviour when presented with unsupported authorisation scopes in the registration flows. This includes validating the assumption that Banking will not be impacted by the implementation of Energy.
* [ ] [Issue #472](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) DSB to raise new issue to assess consistent representation of ENUM values for 'days' across sectors and within energy endpoints
* [ ] [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) Biza/Participant to provide comments for further consideration
* [ ] [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent
* [ ] [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) DSB to include examples to describe the transition to FAPI 1.0
* [ ] [Issue #444](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) ACCC to publish a description of the new unauthenticated API on the issue and address industry requests.
* [x] [Issue #488](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488) DSB to set expectations for data holder behaviour when receiving registrations with unsupported authorisation scopes. 
* [ ] [Issue #488](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488) DSB to discuss internally what evidence can be presented to determine whether DHs will be non-compliant when scopes grow
* [x] [Issue #486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) DSB to work through what future controls on authorisation scopes are required and how stakeholders may manage them
* [x] [Issue #443](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443) DSB to document default position on SSA change management for the community to review


## Release plan
* 1.16.1 was released on the 22nd of March 2022. 
* MI 10 change requests will be published in release 1.17.0

## Obligation Dates
* Refer to the [obligation dates](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-10:-Agenda-&-Meeting-Notes-(16-March-2022)#obligation-dates-1) agreed on in MI10 Meeting #3. 

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

|DP #|	Closing date|	DP|
|--|--|--|
|229|	Placeholder|	[Decision Proposal 229 - CDR Participant Representation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229)|
|203|	No closing date|	[Normative Standards Review (2021)](https://github.com/ConsumerDataStandardsAustralia/standards/issues/203)|
|240|	No closing date|	[Decision Proposal 240 - ADR Metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/240)|
|245|	TBD|	Soon to be published: [Decision Proposal 245 - Enhancing Data Recipient Accreditation Negotiation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245)|


## Iteration 10 Issues
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)


### Iteration 10 Progress

The following change requests are currently in the design stage for this iteration
| Issue # | Sector | Change Request | Decision | Change Status | Future Dated<br>Obligation (FD) | Affected Schema<br>(if applicable) | Affected Endpoint<br>(if applicable) | Recommendation |
|---|---|---|---|---|---|---|---|---|
|  448 | Energy | [EnergyPlanDiscounts contains optional fields that should be conditional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/448) | Change Recommended | Non-breaking change | | [EnergyPlanDiscounts](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyplandiscounts)| | |
|  449 | Energy | [EnergyPlanSolarFeedInTariff days field should be mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/449) | Change Recommended | Non-breaking change | | [EnergyPlanSolarFeedInTariff](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyplansolarfeedintariff) | | |
|  457 | Energy | [Energy - Get Service Point Detail register suffix should be optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/457) | Change Recommended | Non-breaking change | | [EnergyServicePointDetail](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyservicepointdetail) | | |
| 423| Energy | [Review of demand charges in energy billing transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/423) | Under consultation | | | [EnergyBillingTransaction](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergybillingtransaction) | | |
| 438| Energy |  [Representing adjustment transactions within the Billing Payload for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) | Under consultation | | | [EnergyBillingOtherTransaction](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergybillingothertransaction)|  | |
| 439| Energy |  [Review Pricing Model & Time Zone attributes within Account Detail Payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) | Under consultation | | | | [Get Energy Account Detail](https://consumerdatastandardsaustralia.github.io/standards/#get-energy-account-detail) | |
|  472 | Energy | [Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) | Under consultation | | | [EnergyPlanControlledLoad](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyplancontrolledload) | | |
|  476 | Energy | [Modify Energy concessions structure to allow non-fixed (e.g. daily, monthly etc.) concessions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476) | Under consultation | | | [EnergyConcessionsResponse](https://consumerdatastandardsaustralia.github.io/standards/#tocSenergyconcessionsresponse) | | |
|  477 | Energy | [Secondary Data Holder Planned Outages and Status](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) | Under consultation | | | | | |
| 478 | Energy | [Energy Secondary Data Holder & Application Specific Errors](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/478) | Under consultation | | | | | |
| 453 | Register | [Consider an upper bound on trusting entity statuses when they go missing](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/453) | Change Recommended | Non-breaking change | | | | Specify no upper-bound |
| 465 | Register | [Confirm Register API 2022 release dates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/465) | Under consultation | | | | | |
| 452 | Register | [Deprecation and retirement dates for CDR Register superseded endpoint versions needs to be defined](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) | Change Recommended | Breaking Change | 07/04/2023 | N/A | [CDR Register APIs](https://consumerdatastandardsaustralia.github.io/standards/includes/endpoint-version-schedule/#cdr-register-apis)| | 
| 459 | Register | [Sector Agnostic Register APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/459) | Not Supported | No change | N/A | N/A | N/A | No change |
| 444 | Register |  [Add an unauthenticated GetDataHolderBrands endpoint exposed as a public API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) | In Progress | | | | | |
| 488 | Register | [Data holder behaviour clarification required when receiving registrations with unsupported authorisation scopes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488) | Change Recommended | Breaking change | 15/11/2022 | N/A | [Register Data Recipient oAuth Client](https://consumerdatastandardsaustralia.github.io/standards/#register-data-recipient-oauth-client), [Update Data Recipient Registration](https://consumerdatastandardsaustralia.github.io/standards/#update-data-recipient-registration) | Data Holder Brands should ignore unsupported authorisation scopes presented in the SSA for the creation and update of Client Registrations. |
| 486 | Register | [Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) | Continue consultation through DP245 | N/A | N/A | N/A | N/A | This topic is complex and requires dedicated consultation. DP 245 has been raised to continue this work |
| 443 | Register | [SSA definition: Deprecation of revocation_uri](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443) | Change Recommended | | | | [Get Software Statement Assertion (SSA)](https://consumerdatastandardsaustralia.github.io/standards/#get-software-statement-assertion-ssa) | This work contributes to the delivery of #444|
| 431 | Register | [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) | Deferred | | | | | |
| 498 | Register | [New Register Authenticated APIs versions require multiple authorisation scopes #498](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/498) | In Progress | | | | | |
| 405 | Infosec | [Alternative mechanisms for OTP](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/405) | | | | | | |
| 435 | Infosec | [Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) | | | | | | |
| 482 | Infosec | [JWT signing non-normative examples use unsupported signing algorithm](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/482) | Change Recommended | Non-breaking change | | | | Non-normative example update |


### Related Items
| Issue # | Sector/Domain | Change Request |	
|--|--|--|
| 484 | Register | [1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) |


### Backlog change requests

The following change requests had been proposed for this iteration however there isn't enough remaining capacity to accommodate them.  They will be prioritised for Maintenance Iteration 11 provided there is community support and no further issues with a higher priority emerge.

| Issue # | Sector/Domain | Change Request |	
|--|--|--|
| 418 | Register | [CDR Data Holders outbound connection whitelisting](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/418) |
| 480 | Register | [1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480) |
| 409 | NFR | [Dynamic Client Registration Response Time NFR](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/409) |
| 458 | InfoSec | [FAPI 1.0 Non Normative Examples](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) |
| 292 | Banking | [Credit card balance plans and payment hierarchy: inadequate information within the CDS](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292) |
| 291 | Banking | [Credit card loyalty program data: significant gaps and lack of structure](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291) |
| 462 | Banking | [Make additional account attributes available in bulk standards-maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/462)
| 463 | Banking | [Account holder name(s)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/463)
| 470 | Banking | [Overloading of banking language for scopes / data clusters](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/470)
| 471 | Banking | [Additional credit card fields standards-maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/471)
| 475| Energy | [Energy - Representation of Spot price based contracts for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/475) |
| 456 | Energy | [Updates required to a property and the example provided in EnergyPlanSolarFeedInTariff schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/456) |
| 467 | Energy | [Missing link between Account and Plan](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/474) |
| 474 | Energy | [Update description of energy API attributes (where applicable) to specify which rates are GST exclusive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/474) |

## Any other business

## Next Steps


# Meeting Minutes

## Notes

## Outcome of discussion on Outstanding Actions
* [ ] DSB will work through [Issue #464](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/464) to determine opportunities for improvement to address MI9 Retrospective.
  * Work continues to look for opportunities to improve interpretation of the Standards.
* [ ] DSB to reach out to ADR contacts to assess priority of change for MI10 banking change requests [#291](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291) and [#292](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292).
  * No progress to date, these items will be removed from MI10 and prioritised for MI11
* [ ] NAB to perform analysis on [Issue #229 Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) and advise on outcome in MI10 Meeting #2.
  * Mark to advise
* [x] [Issue #438](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) A definition for Calculation Factor is required. Kingson EA to check and advise.  DSB will then draft up structure to accommodate proposed changes for comment.
  * Kingson has commented, for discussion in this session.
* [x] [Issue #439](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) DSB to propose solutions options to accommodate pricing models as an attribute of the charge instead of the contract.
  * For discussion in this session.
* [ ] DSB to consider alignment of definition for BUSINESS DAYS and ENUM values for DAYS across sectors
  * For discussion in this session.
* [x] [Issue #452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) DSB to propose deprecation dates on each new Register API version
  * For discussion in this session.
* [x] [Issue #452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) DSB to model out scenarios for data holder behaviour when presented with unsupported authorisation scopes in the registration flows. This includes validating the assumption that Banking will not be impacted by the implementation of Energy.
  * For discussion in this session.
* [x] [Issue #472](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) DSB to raise new issue to assess consistent representation of ENUM values for 'days' across sectors and within energy endpoints
  * Duplicate of action mentioned above
* [x] [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) Biza/Participant to provide comments for further consideration
  * For discussion in this session.
* [ ] [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent
  * For discussion in this session.
* [ ] [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) DSB to include examples to describe the transition to FAPI 1.0
  * In progress, examples will be posted on the issue for review before the next meeting.
* [x] [Issue #444](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) ACCC to publish a description of the new unauthenticated API on the issue and address industry requests.
  * ACCCs published the description; for discussion in this session.
* [x] [Issue #488](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488) DSB to set expectations for data holder behaviour when receiving registrations with unsupported authorisation scopes. 
* [ ] [Issue #488](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488) DSB to discuss internally what evidence can be presented to determine whether DHs will be non-compliant when scopes grow
  * A separate Decision Proposal will be published to address the trust model in order to simplify the changes required in this MI.  [Decision Proposal 245: Enhancing Data Recipient Accreditation Negotiation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245) was published on Thursday 31/03/2022.
* [x] [Issue #486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) DSB to work through what future controls on authorisation scopes are required and how stakeholders may manage them
  * Refer [Decision Proposal 245: Enhancing Data Recipient Accreditation Negotiation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245) was published on Thursday 31/03/2022.
* [x] [Issue #443](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443) DSB to document default position on SSA change management for the community to review

## MI10 Candidates

### Energy
* Issues [448](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/448), [449](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/449) and [459](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/459)  
	* Changes as described are straight forward and will be recommended to the Chair.

* [Issue 438 - Representing adjustment transactions within the Billing Payload for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) 
 	* Feedback, carried over from MI9, has been incorporated into schema, no further change have been made.  Will remain open until the MI10 meeting on the 13th of April, if no further feedback is provided the change will be recommended as is to the Chair.

* [Issue 439 - Review Pricing Model & Time Zone attributes within Account Detail Payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) 
	* Agreement from participants that the current structure of schema can accommodate this requirement and the change will proceed with inclusion of optional timezone.
	* [ ] DSB to draft the proposal for review and if there is no further comment from participants the change will be recommended to the Chair. [439](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) 

* [Issue 472 - Modify Energy Plans structure to allow Time of Use based Controlled Load rates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472) 
	* The merits of including a meter identifier as part of this change were debated. The final outcome is to exclude meter id from the schema, however for flexibility to permit it to be included in the description.
	* ~~The [3 options](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476#issuecomment-1082558393) suggested by the DBS were discussed. Participants agreed with the DSB's recommendation of option 2.~~ 
	* ~~Participants to provide feedback on option 2 (including any changes to recommended ENUM values to the 'appliedTo' array).~~ 
	* ~~[ ] DSB to update option 2 with any feedback received and will recommend the change to the Chair. [472](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/472)~~ **Comment incorrectly captured against wrong Issue. Moved to Issue** 476

* [Issue 476 - Modify Energy concessions structure to allow non-fixed (e.g. daily, monthly etc.) concessions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476)
	* The [3 options](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476#issuecomment-1082558393) suggested by the DSB were discussed. Participants agreed with the DSB's recommendation of option 2.
	* Proposed addition of concession types such as domestic violence and life support resulted in explanation that these have been deliberately omitted due to he highly sensitive nature of the information.  If they were to be included it would require discussion with the Treasury Rules team.
	* If the information was communicated as free text based on case by case requirement it would be fine.
	* Participants to provide feedback on option 2 (including any changes to recommended ENUM values to the 'appliedTo' array).
	* [ ] DSB to remove "additionalValue" attribute and apply condition to "additionalInfo" attribute to be mandatory if type is "VARIABLE". [476](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476)
	* [ ] DSB to update option 2 with any feedback received and will recommend the change to the Chair. [476](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476)

	
* [Issue 477 - Secondary Data Holder Planned Outages and Status](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477)
	* An AEMO outage would cause partial outage for all Retailers however accounts, invoice and billing would still be available.  This means Retailers need a way to notify ADRs.
	* There was agreement on position to make AEMO publish get status and outage endpoints with a Future Dated Obligation (FDO).
	* [ ] DSB will put forth the position, for comments from industry, that retailers must consume and publish AEMO outage and status at an FDO yet to be determined.  If there are no objections the change will be recommended to the DSB Chair.

* [Issue 478 - Energy Secondary Data Holder & Application Specific Errors](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/478) 
	* Concern that errors returned from retailers to ADRs may not convey the true nature of a consumers individual circumstances making troubleshooting difficult.
	* For example, availability of NMI information, such as now extinct, temporary and new, when changes occur to an existing property is largely abstracted away from the Consumer where meter id is not available to obtain usage.
	* Retailers on call confirmed they do have access to service point (and consequently usage data) in a scenario where the associated property has undergone demolition which would result in new servicepointid or meters being issued.  This was also confirmed in a separate call with AEMO and the energy retailers (EA, Origin and AGL) held on 31/03/2022.
	* [ ] DSB to update proposal to specify the scenarios raised in the original CR where existing error codes will be applicable.  


### Register

* [Issue 453 - Consider an upper bound on trusting entity statuses when they go missing](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/453)
	* The Register in CTS does not behave like the Register in production therefore software products disappear between tests.  This behaviour has required participants to modify code in order to pass CTS.
	* Request for FDO to communicate change when CTS aligns with standards isn't warranted. FDO's are not used for project management. ACCC is responsible for delivery and operations and will set expectations of when CTS will align and enable testing
	* Proposed change to wording now potentially makes participants non-compliant to passing CTS.
	* [ ] ACCC to investigate operational issues with CTS to resolve discrepancies in Register behaviour.

* [Issue 459 - Sector Agnostic Register APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/459) 
	* Change not supported, refer to ticket for explanation.

* [Issue 465 - Confirm Register API 2022 release dates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/465)
	* A transitional period is required to move to mandatory x-v. Therefore, a change to x-v optional will be required
	* A minimum/default version needs to be defined if the x-v header is not provided.
	* Proposing to align the FDO with energy rollout and let ACCC drive the operational rollout. Operational considerations will need to align with industry testing.
	* Testing this series of changes is dependent on industry testing for Energy. 
	* Coordination of testing has been escalated to Treasury PMO to keep the important consideration of project management and delivery separate from the standards and FDOs.

* [Issue 452 - Deprecation and retirement dates for CDR Register superseded endpoint versions needs to be defined](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452)
	* The deprecation schedule proposed on the issue enables emerging changes to be adopted more quickly than would be possible if longer deprecation dates were needed.
	* Concern that participants are unaware of this change due to decreased engagement from banking sector participants.
	* [x] DSB to announce deprecation schedule for [#452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) at the next Implementation Call, however if teams have rolled off it is not DSBs responsibility to ensure participants are aware, the compliance obligations rests with them alone.

* [Issue 444 - Add an unauthenticated GetDataHolderBrands endpoint exposed as a public API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444)
	* BrandId is proposed as optional. 
	* Eager for industry participants to comment.
	* [ ] DBS to assess whether all consequences associated to [#444](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) have been considered and discuss at the meeting on 13 April 2022.

* An additional meeting has been scheduled for Wednesday 6/04/2022 @ 2:00PM AEST to discuss the following items. 
	* [Issue 486 - Allow ADRs to specify scopes for a Software Statement Assertion (SSA) to support cross industry software products](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486)
	* [Issue 488 - Data holder behaviour clarification required when receiving registrations with unsupported authorisation scopes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/488)
	* [Issue 443 - SSA definition: Deprecation of revocation_uri](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443)
	* [Issue 498 - New Register Authenticated APIs versions require multiple authorisation scopes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/498)

### Information Security
* An additional meeting has been scheduled for Wednesday 6/04/2022 @ 2:00PM AEST to discuss the following items.
	* [Issue 435 - Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435)
	* [Issue 482 - JWT signing non-normative examples use unsupported signing algorithm](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/482)

* CORRECTION 405 will not be discussed.

## New Actions
* [ ] DSB to draft the proposal for review and if there is no further comment from participants the change will be recommended to the Chair. [439](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) 
* [ ] DSB to update option 2 with any feedback received and will recommend the change to the Chair. [476](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476)
* [ ] DSB to remove "additionalValue" attribute and apply condition to "additionalInfo" attribute to be mandatory if type is "VARIABLE". [476](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/476)
* [ ] DSB will put forth the position, for comments from industry, that retailers must consume and publish AEMO outage and status at an FDO yet to be determined.  If there are no objections the change will be recommended to the DSB Chair. [#477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477).
* [ ] DSB to update proposal to specify the scenarios raised in the original CR where existing error codes will be applicable. [#478](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/478).
* [ ] ACCC to investigate operational issues with CTS to resolve discrepancies in Register behaviour regarding [#453](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/453).
* [x] DSB to announce deprecation schedule for [#452](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/452) at the next Implementation Call, however if teams have rolled off it is not DSBs responsibility to ensure participants are aware, the compliance obligations rests with them alone.
* [ ] DBS to assess whether all consequences associated to [#444](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) have been considered and discuss at the meeting on 13 April 2022.

## Any other business
None

## Next Steps
DSB to update each issue discussed in this meeting with the proposed solution to finalise items in Meeting #6 on 13 April 2022.