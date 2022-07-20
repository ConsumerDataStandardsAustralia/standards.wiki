**Date and time:** 20/07/2022, 2:00pm – 4:00pm AEST

**Location:** Microsoft Teams Meeting

**Dial-in details:**
* https://teams.microsoft.com/l/meetup-join/19%3ameeting_MjAyMzg2M2EtNTE2Zi00YmJiLWI1NWYtYjg3ZWFiYTI0MWM2%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d
* Dial In Number: +61 2 9161 1229
* Phone Conference ID: 222 556 244# 
* Quick Dial: +61291611229,,222556244#,,(tel:+61291611229,,222556244#) Australia, Sydney 

**Chair:** James Bligh, DSB

**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)

**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 259: Maintenance Iteration 12](https://github.com/ConsumerDataStandardsAustralia/standards/issues/259)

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
* Maintenance Iteration 12 Issues
* Maintenance Iteration 11 Retrospective
* Any other business
* Next Steps


**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This week is the first meeting of Maintenance Iteration 12. The DSB has purposefully not curated the backlog to keep this iteration small, calling on industry to propose items for consideration.  

## Outstanding Actions 

### Energy

- [ ] DSB/AEMO [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) DSB and AEMO to meet offline and agreed on an FDO for [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477).
    * This action will be carried over to the next MI
- [ ] Retailers to raise a ticket on energy usage data covering multiple FRMPs. DSB to table this in their discussions with AEMO.
    * This action will be carried over to the next MI

### InfoSec
- [ ] **DSB** (In Progress) [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent.
* [ ] **CBA** to raise a change request to drop encryption for the JARM token response. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) 
* [x] **DSB** to update the proposal on [#521](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521) to incorporate the outcome of the discussion
* [x] **BIZA** to advise DSB offline on behaviour of 30 Mutuals regarding [#521](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521)
* [x] **CBA** confirm whether or not validation is occurring if both methods are present, level of effort involved to make the change if not and whether the November timeframe is achievable with regard to [#521](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/521)?

### Register
- [x] **DSB** to post early analysis on [issue 484](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) to determine whether its covered in [DP245](https://github.com/ConsumerDataStandardsAustralia/standards/issues/245) or whether there is further work outside of the Decision Proposal. 
- [x] **ACCC** to advise on whether MI12 is an appropriate iteration to resolve [issue #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431). 
 - [x] **DSB** to work with ACCC on appropriateness of bringing [Issue #510](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510) in now and provide commentary on the CR. 
* [ ] **ACCC and DSB** to post a response on issue [#486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) that describes default behaviour on how versioning will work.
* [ ] **DSB** to include v1 of Get Software Statement Assertion (SSA) in the [Endpoint Version Schedule](https://consumerdatastandardsaustralia.github.io/standards/includes/endpoint-version-schedule/#admin-apis) as a deprecation date has not been set for this version to facilitate changes associated to [#486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486).
* [x] DSB to look at SSA versioning in [issue #486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486), overlapping with the discussion on [issue #484](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484). 
* [x] **ACCC** requesting input from industry on [issue #507](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507).
* [x] **ACCC** to post a clarification on the need for the FDO for [issue #507](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/507) to be brought forward if the purpose is not to enable enforcement action and to confirm dates the change will take effect.
* [x] **ACCC** to provide commentary on the [issue #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) that the combination of statuses is not valid and to confirm there will be no unintended consequence resulting from of the proposed documentation change.
* [x] **DSB** to update the proposal for [issue #431](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431). If the Revoked Inactive combination is not a valid state, the [proposed change](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431#issuecomment-983137303) is no longer relevant.
* [x] **DSB** to remove the statement "*Please note that the CDR Register entity model is constrained to one industry per brand which is planned to be relaxed in the future.*" from [ResponseDataHoldersBrandSummaryList](https://consumerdatastandardsaustralia.github.io/standards/#tocSresponsedataholdersbrandsummarylist) to address [issue #481](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/481)
* [x] **DSB** to discuss the change set with the team in order to consider whether any change to address [issue #510](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/510) should be adopted in this MI. If they cannot be adopted they will be moved to a later MI when new Register versions can incorporate the change.
* [ ] DSB to investigate original proposals in [Issue #427](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/427) to consider how to progress [issue #480](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)
* [x] DSB to determine how to continue this [issue #480](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480) post MI11
* [x] DSB to consider withdrawing [issue #484](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484) from MI11 and to address this issue, along with issue 443, as a dedicated decision proposal.

**Register / DCR**
- [x] DSB to stage the change for [Issue 491](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/491) and consider a patch release.

**Other**
- [x] **DSB/ACCC**: **DSB** to work with **ACCC** to explore opportunities to reconcile actions raised during the Maintenance Iteration. 


## Release plan 
* [Decision Proposal 249: Maintenance Iteration 11](https://github.com/ConsumerDataStandardsAustralia/standards/issues/249) is scheduled to go to the Chair at the end of the week for consideration and approval. MI11 change requests will then be published in release 1.18.0. 

## Open / Active Decision Proposals 
The following decision proposals are open for community feedback

|DP #| Decision Proposal | Closing date |
|--|--|--|
| Consultation | Decision Proposal 229 - CDR Participant Representation | Placeholder: no close date <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) |
| Noting Paper | Noting Paper 255 - Approach to Telco Sector Standards | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/255) |
| Consultation | Decision Proposal 256 - Telco Endpoints <br> **Feedback closes:** 5th of August 2022 | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/256) |
| Consultation | Decision Proposal 257 - Customer Data Payloads for Telco <br> **Feedback closes:** 5th of August 2022 | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/257) |
| Noting Paper | Noting Paper 258 - Independent Information Security Review | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/258) |
| Workshop | DSB - Energy Sector: Historical Data Sharing - Workshop | Link to Registration: [Eventbrite](https://www.eventbrite.com.au/e/dsb-energy-sector-historical-data-sharing-workshop-tickets-383862271387) |

## Future Plan
**Review of July-September Quarter and new changes:** https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Maintenance Iteration 12 Issues 
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

## Maintenance Iteration 11 Retrospective

The community can provide feedback on the process for Maintenance Iteration 11 in [Miro](https://miro.com/app/board/uXjVOkqPrLc=/?share_link_id=418022539682)

## Any Other Business


# Meeting Minutes
## Notes

## Outstanding actions

## Iteration 12 Issues 

## Iteration 12 Candidates

## Retrospective

## Any Other Business

## New Actions

## Next Steps
