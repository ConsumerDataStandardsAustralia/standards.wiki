**Date and time:** 22/03/2023, 2:00pm – 4:00pm AEDT

**Location:** Microsoft Teams Meeting

**Dial-in details:**
* https://teams.microsoft.com/l/meetup-join/19%3ameeting_MTRiYjhhMGUtYmZhNS00NjBmLWIzODgtMWI2ODExMWIyNjUw%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d
* Meeting ID: 461 357 467 375  
* Passcode: UrWjgq 
* Dial In Number: +61 2 9161 1229
* Phone Conference ID: 689 954 982# 

**Chair:** Hemang Rathod, DSB 

**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)

**Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)

**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 281: Maintenance Iteration 14](https://github.com/ConsumerDataStandardsAustralia/standards/issues/281)

### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda 
* Introductions
* Release plan
* Open Consultations
* Future Plan
* Outstanding Actions
* Maintenance Iteration 14 Issues
* Change Request Status 
* Any other business

**Meeting notes**
* [Meeting Minutes](#meeting-minutes)
* [Next steps](#next-steps)

## Introductions
The purpose of this meeting is to:
* Present proposals on each issue for further discussion before finalising solutions and beginning to stage changes to the Standards.


## Release plan 
* Current version of the standards is 1.22.0 incorporating changes from MI13.
* A patch release of the standards incorporating changes to the draft Telco standards along with minor fixes is being planned this week. This will take the standards to version will be 1.22.1. :bangbang: check before publishing minutes:bangbang:
* Version 1.23.0 release of the standards is in progress. This will incorporate the URGENT change request [Issue #576](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/576)
* Changes for MI14 will be published in version 1.24.0 release of the standards

## Open Consultations
The following decision proposals are open for community feedback

|DP #| Consultation | Closing date |
|--|--|--|
| Consultation | Decision Proposal 229 - CDR Participant Representation | Placeholder: no close date <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) |
| Consultation | Decision Proposal 267 - Telco Data Language | TBD <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/267) |
| Consultation | Decision Proposal 275 - Holistic Feedback on Telco Standards | TBD <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/275) |
| Consultation | Noting Paper 276 - Proposed V5 Rules: Standards Impacts | TBD <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/276) |
| Consultation | Noting Paper 292 - Approach to developing standards for the Non-Bank Lending Sector <br> | 24 March 2023 <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/292)|
| Consultation | Decision Proposal 288 - Non-Functional Requirements Revision <br> | 31 March 2023 <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/288)|

## Future Plan
**Review of January-March Quarter and new changes:** https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Outstanding Actions :bangbang: update this section based on minutes from last meeting :bangbang:
**NOTE:** Where a :bulb: appears it indicates the Action will be discussed later in the Agenda under [Maintenance Iteration 14 Issues](Maintenance-Iteration-14-Issues).

### InfoSec
  * [ ] DSB to seek legal advice on the enforceability or the binding status of the standards versus an implementation guide with regard to Issue [#522 OpenID Provider Configuration End Point parameter requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/522). 
  * [ ] DSB to assess implications of changing requirement of client_id to ‘SHOULD’ for Issue [#535](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/535), consider permutations and propose a solution for the community to consider. :bulb:
  * [ ] DSB to advise when a change to accommodate [Issue #576 Change id token encryption documentation to allow for use in Hybrid flow and ACF](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/576) could be made if the Chair approves the request to make it URGENT. :bulb:

### Energy
  * [ ] DSB to review seasonality aspect of Issue [#520](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/520) and discuss with interested parties, AER and DELWP. :bulb:

### Banking
  * [x] DSB to review all Banking change requests to determine if there are related items that could be addressed at the same time as [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569). 

  * [ ] DSB to create holistic CR for issues related to Get Account Detail and Get Product Detail APIs.  💡


### Other 
  * [ ] DSB to look at ways to use OAS3 spec to better manage API versioning. 

## Maintenance Iteration 14 Issues 
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues).

The standards maintenance backlog can be found here: [Data Standards Maintenance](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19/views/1)

**The change requests proposed for this iteration are:**

#### CX
* Issue [#574 Additional functionality to support multiple account selection](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/574)

#### InfoSec
* Issue [#522 OpenID Provider Configuration End Point parameter requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/522)
* Issue [#535 Standard appears to redefine requirements for private_key_jwt authentication](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/535)
* Issue [#576 Change id token encryption documentation to allow for use in Hybrid flow and ACF](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/576)

#### Energy 
* Issue [#520 Stepped solar feed in tariffs in Energy](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/520)
* Issue [#572 Ergon Energy's fixed quarterly GreenPower amounts are not supported by the spec](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/572)

#### Banking
* Issue [#567 BankingProductLendingRateV2 - Lending Rates - FIXED/INTEREST_ONLY period end date cannot be determined](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567)
* Issue [#569 Home Loan Revert rate and product is not available](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569)
* DSB has created Issue [#580 Maintenance backlog summary - Banking sector](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/580) to resolve the outstanding action. 
  *  DSB will provide an overview of this issue.
* Issue [#579 Ability to identify pre-authorisation transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/579)

#### Register
* Issue [#508 Provide APIs to automate onboarding of software products and provisioning of certificates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/508)
  * This item is related and linked to Issue [#427 Standards & Guidelines regarding Sponsored Accreditation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/427)
* Issue [#577 Updates to Certificate Management](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/577)

#### Schema
* Issue [#538 Payload conventions; optional fields with null values aren't defined in schemas](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/538)
* Issue [#496 Unauthenticated energy routes have unclear header documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/496)

#### Documentation
* Issue [#565 Maintenance Iteration 14 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/565)
* Issue [#532 Update x-fapi-auth-date description for Customer APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/532)
* Issue [#483 Large payload tier description error](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/483)

#### Other
* Issue [#578 Native OAS Versioning Support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/578)

#### Watching Brief
The following change requests are not related to DSBs remit to change the Standards however they are of significant interest to the community from a standards perspective.  A watching brief will be kept on them throughout this iteration.
* Issue [#558 The Data Holder PVT Problem](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/558)
  * Anyone interested in discussing this issue can contact David Renzella david.renzella@accc.gov.au
* Issue [#566 Optionality of critical fields is facilitating data quality issues across Data Holder implementations ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/558)
* Issue [#568 OTP SMS codes for CDR consent should be independent of online banking SMS settings](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/568)

### Change Request Status and Proposal :bangbang: update table with details from previous minutes - might just be a copy paste job :bangbang:
Domain | # | Issue | Proposal Status | Change Proposed | Standards Staging link |
| - | - | - | - | - | - |
MI 14 | 565 | [Iteration 14 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/565) | | | |
CX | 574 | [Additional functionality to support multiple account selection](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/574) | | | |
InfoSec | 522 | [OpenID Provider Configuration End Point parameter requirements](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/522) | | | |
InfoSec | 535 | [Standard appears to redefine requirements for private_key_jwt authentication](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/535) | | | |
InfoSec | 576 | [Change id token encryption documentation to allow for use in Hybrid flow and ACF](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/576) | | | |
Energy | 520 | [Stepped solar feed in tariffs in Energy](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/520) | Options being discussed | | |
Energy | 572 | [Ergon Energy's fixed quarterly GreenPower amounts are not supported by the spec](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/572) | | | |
Banking | 567 | [BankingProductLendingRateV2 - Lending Rates - FIXED/INTEREST_ONLY period end date cannot be determined](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) | | Will be merged into new CR | |
Banking | 569 | [Home Loan Revert rate and product is not available](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) | | Will be merged into new CR | |
Banking | 579 | [Ability to identify pre-authorisation transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/579) | | | |
Register | 508 | [Provide APIs to automate onboarding of software products and provisioning of certificates](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/508) | | | |
Register | 577 | [Updates to Certificate Management](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/577) | | | |
Doco | 532 | [Update x-fapi-auth-date description for Customer APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/532) | | | |
Doco | 486 | [Large payload tier description error](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/483) | | | |
Schema | 538| [Payload conventions; optional fields with null values aren't defined in schemas](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/538) | | | |
Schema | 496 | [Unauthenticated energy routes have unclear header documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/496) | | | |
Other | 578 | [Native OAS Versioning Support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/578) | | | |


## Any Other Business


# Meeting Minutes

## Next Steps
















