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

## Introduction

The DSB will run this MI differently, making change close to upcoming compliance dates is not conducive to standards development.  As a principle, changes that affect 1 October, 1 November and 15 November obligation dates will be avoided.  Exceptions will only be made for urgent changes with consensus from the community and approval from the DSB Chair.

This MI will therefore focus on gathering requirements. Any changes associated to CRs consulted on will take effect after Energy dates and future dated obligations will be set accordingly.

As a result the backlog has not been groomed. CRs that will be considered are those carried over from MI11 and suggestions from the community.  

## Outstanding Actions

### Energy

- [ ] DSB/AEMO [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) DSB and AEMO to meet offline and agreed on an FDO for [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477).
    * Consider including in MI12.
- [ ] Retailers to raise a ticket on energy usage data covering multiple FRMPs. DSB to table this in their discussions with AEMO.
    * Analysis ongoing.

### InfoSec
- [ ] **DSB** (In Progress) [Issue #435](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) DSB will follow up with the CDR Rules team and the OAIC regarding privacy considerations with sharing a second-party's details under the primary consumer's consent.
    * Waiting on advice.
* [ ] **CBA** to raise a change request to drop encryption for the JARM token response. [Issue #458](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458) 
    * Waiting on advice.

### Register
* [ ] **ACCC and DSB** to post a response on issue [#486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486) that describes default behaviour on how versioning will work.
* [ ] **DSB** to include v1 of Get Software Statement Assertion (SSA) in the [Endpoint Version Schedule](https://consumerdatastandardsaustralia.github.io/standards/includes/endpoint-version-schedule/#admin-apis) as a deprecation date has not been set for this version to facilitate changes associated to [#486](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/486).
    * Will be completed in MI11 and closed, does not need to be considered in MI12.
* [ ] DSB to investigate original proposals in [Issue #427](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/427) to consider how to progress [issue #480](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)
    * Move item to the backlog for consideration in MI12.

### Maintenance Iteration 12 Issues

The following change requests were proposed for consideration:
* [Issue #414 - Properties in BankingTransactionDetail objects](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/414)
  * Some of the elements in the schema are in the wrong object
* [Issue #525 - softwareProductDescription should be marked as mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/525)
  * Documentation update, nominating optional or required
* [Issue #526 - Get DER for Service Point - allow for no data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/526)
  * 75% have no DER record therefore no data will be returned, had thought nothing could be sent because its an array, but it's not so will have to handle this condition fairly frequently. 
* [Issue #524 - EnergyDerRecord - mandatory values not available in AEMO's DER register](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/524)
  * Historical data has missing mandatory fields in API schema, so we have a number of options on how to treat it:
    * Either return bad data which will generate a request to clean it.
    * Don't return any data but that is not schema compliant
    * Or something in between such as make some mandatory fields make optional (so bad data can be excluded?)
* [Issue #506 - Energy error codes for issues in data received by DH from SDH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/506)

In addition, consider issues carried over from MI11:
* [Issue #477 - Secondary Data Holder Planned Outages and Status](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477)
* [Issue #480 - 1.13.0 appears to have broken pseudonymity of Pairwise Identifiers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/480)
* [Issue #484 - 1.13.0 Appears to have introduced new SSA error behaviours](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/484)

### Maintenance Iteration 11 Retrospective
![image](https://user-images.githubusercontent.com/94343290/179919122-2c3f5d0c-fe53-47e4-8163-9fd641db97b8.png)

#### START
 * Tickets
1.     Maintain the awesome docs on GitHub and improve them where possible.
    - this was not elaborated on.
1.     Get meeting minutes out earlier.
    - DSB will review internal processes to ensure minutes can be published as early as possible.
1.     Start playing music at the beginning of the call.
    - Looking into options, no promises!
1.     Staging proposals earlier.
    - DSB will consider this however we are limited to timing on when decisions are available.
1.     Consider splitting Energy and Banking MI call (question/feedback time).
    - This will be considered on a case by case basis.
1.     Questions raised ahead of time have a much better chance of being answered rather than adhoc in the meeting.
    - There are challenges here with regard to non standards related questions being raised which are more appropriately dealt with in Thursday's Implementation Call. DSB will aim to keep Maintenance Iteration calls focused.
1.     Post questions taken on notice to meeting minutes (with ETA for answers if possible).
    - Maintenance Iteration calls are not an alternative for the CDR Support Portal (Zendesk).
1.     Using the placeholder for the DP for people to raise [suggest] CRs for inclusion.
    - This is a good idea and worth trialing.
1.     Formalise the prioritisation process for the maintenance iterations.
    - Responsibility for prioritising items for consideration in a Maintenance Iteration sits with the DSB Chair, delegated to the DSB.  However, the DSB acknowledges that a mechanism for the community to 'up-vote' or provide feedback in a consistent way would be useful to inform this process.
    - [ ] DSB to consider the adoption of a feedback loop from community to assist in the prioritisation of maintenance iteration candidates and advise.


#### STOP
* Tickets
1.     How do we manage an issue or DP changing as feedback comes through so it's clear what the current position is.
    - Suggestion to summarise the current position as an issue is iterated on to remove confusion where possible.
    - Important to retain the original proposal however suggest adding an additional heading to describe the Current Hypothesis and strike through any out dated content.
    - [ ] DSB to consider a process to summarise the current position on a change request as it is iterated on to avoid confusion and advise.
1.     Did the holistic feedback CR work for everyone?
    - Concerns that it did get pretty complicated but saved time.
    - Monitor this MI to assess ongoing value in future MIs.
    - [ ] Chair will monitor the MI12 holistic thread to determine value for future MIs and extract any contributions that warrant being considered under a separate CR.

#### CONTINUE
* Tickets
1.     Keep up the momentum of collaboration by collating questions, discussion pints etc.
    - Definitely want to continue this.
    - Raised by Ivan, calling out the challenge for SMEs, sometimes there's lots of contributions on a single change request with varying opinions that can confuse the issue.  Raising questions to bring the discussion back to the topic can be an art form but it's an important role in the collaboration process.
1.     Continue trying to convince Ivan to stay.
    - From Wednesday it will be trying to convince him to come back!

### Other Business

* James Bligh will take responsibility for Register items once Ivan has departed, depending on recruitment outcomes that arrangement may continue. 

* The DSB proposed keeping this MI small to minimise impact on the community which had consensus from participants as they are all consolidating their current builds for Energy Go Live.

### New Actions
- [ ] DSB to list CRs proposed for MI12 and once confirmed post on DP259 for the community to comment.
- [ ] MI11 RETRO: DSB to consider the adoption of a feedback loop from community to assist in the prioritisation of maintenance iteration candidates and advise.
- [ ] MI11 RETRO: DSB to consider a process to summarise the current position on a change request as it is iterated on to avoid confusion and advise.
- [ ] MI11 RETRO: Chair will monitor the MI12 holistic thread to determine value for future MIs and extract any contributions that warrant being considered under a separate CR.

### Next Steps
Community to review CRs proposed for this MI in the minutes to determine if others should be considered and DSB to post list once confirmed.
