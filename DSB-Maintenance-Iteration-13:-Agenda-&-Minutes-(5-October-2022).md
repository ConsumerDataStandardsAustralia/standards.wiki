**Date and time:** 5/10/2022, 2:00pm – 4:00pm AEDT

**Location:** Microsoft Teams Meeting

**Dial-in details:**
* https://teams.microsoft.com/l/meetup-join/19%3ameeting_MzRhZmJhZTctYzRhNi00ZGY4LTkxZDgtYWU5YWVmMjczMTBj%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d
* Meeting ID: 496 099 061 829 
* Passcode: qten9K 
* Dial In Number: +61 2 9161 1229
* Phone Conference ID: 118 337 962#
* Quick Dial: [+61 2 9161 1229,,118337962#](tel:+61291611229,,118337962#)   Australia, Sydney

**Chair:** :bangbang: TBA, DSB

**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)

**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 272: Maintenance Iteration 13](https://github.com/ConsumerDataStandardsAustralia/standards/issues/272)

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
* Maintenance Iteration 13 Issues
* Maintenance Iteration 12 Retrospective
* Any other business
* Next Steps


**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This meeting is the first in the series for Maintenance Iteration 13. The purpose is to provide the community with the opportunity to propose change requests for consideration in addition to a number that have been carried over from Maintenance Iteration 12 and to .

## Outstanding Actions 

### Energy

- [ ] DSB/AEMO [Issue #477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477) Provide an update on delivery date for Get Status and Get Outages APIs [Issue 477](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/477).
- [ ] Retailers to raise a ticket on energy usage data covering multiple FRMPs. DSB to table this in their discussions with AEMO.
    * Analysis ongoing 

### InfoSec
- [ ] DSB to raise new change request to support OIDD / DCR changes for [Issue #458: FAPI 1.0 Non Normative Examples](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/458)
- [ ] DSB to propose a minimum set of encryption algorithms for approval in relation to [Issue #479: Clarification on Minimum Algorithm Required for JARM](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/479)

### CX
* No new actions

### Other
- [ ] MI11 RETRO: DSB to consider the adoption of a feedback loop from community to assist in the prioritisation of maintenance iteration candidates and advise. :bangbang: how do we want to resolve this? :bangbang:

### DPs required :bangbang: this was the result from MI12, do they need to be listed as outstanding actions? :bangbang:
* [Issue #409: Dynamic Client Registration Response Time NFR](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/409)
  * Re-iterated this will be dealt with as a future Decision Proposal
* [Issue #435: Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435)
  * Carried over to MI 13 and a Decision Proposal will be created for introducing an Agent API
* [Issue #462: Make additional account attributes available in bulk](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/462)
  * Re-iterated this will be dealt with as a future Decision Proposal


## Release plan 
* Release 1.20.0 is in the final stages of being staged and the Team is seeking the Chair's approval on Decision Proposal 259, we anticipate publishing it on [TBA] :bangbang: do we want to say this is about a fortnight away? :bangbang:.

## Open / Active Decision Proposals 
The following decision proposals are open for community feedback

|DP #| Decision Proposal | Closing date |
|--|--|--|
| Consultation | Decision Proposal 229 - CDR Participant Representation | Placeholder: no close date <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) |
| Noting Paper | Noting Paper 255 - Approach to Telco Sector Standards | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/255) |
| Noting Paper | Noting Paper 258 - Independent Information Security Review | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/258) |
| Consultation | Decision Proposal 264 - Telco Invoice Payloads| 17th of October 2022 <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/264) |
| Consultation | Decision Proposal 265 - Telco Billing Transactions Payloads| 17th of October 2022 <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/265) |
| Consultation | Decision Proposal 266 - Telco Balance and Usage Payloads| 17th of October 2022 <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/266) |


## Future Plan
**Review of October-December Quarter and new changes:** https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Known Issues
- `open-status` is incorrectly specified as a query parameter for [`Get Energy Account Detail`](https://consumerdatastandardsaustralia.github.io/standards/#get-energy-account-detail) API in version 1.19.0 of the standards.

:bangbang: can this be deleted from the MI13 agenda?  I'm assuming this is something that will be updated on the Standards as a known issue when 1.20.0 is published, can someone confirm? :bangbang:

## Maintenance Iteration 13 Issues 
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

The change requests proposed for this iteration are:
* Carried over from MI12
   * **InfoSec**
   * [Issue #522: OpenID Provider Configuration End Point parameter requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/522)
   * **Energy**
   * [Issue #475: Representation of Spot price based contracts for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/475)
   * [Issue #520: Stepped solar feed in tariffs in Energy](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/520)

* Proposed by the community
   * [Issue #513: Specify if an Account is a joint account in the API response](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/513)
   * [Issue #XXX: Align common field types in Register APIs with standards - see comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/530#issuecomment-1238916605) to address known issue. :bangbang: update link and number when CR has been created.


## Maintenance Iteration 12 Retrospective

Miro board for this item is available here https://miro.com/app/board/uXjVPRK5_Zc=/?share_link_id=143493018937

## Any Other Business

# Meeting Minutes


