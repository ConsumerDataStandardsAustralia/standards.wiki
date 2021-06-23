## DSB Maintenance Iteration 7 - Agenda & Meeting Notes (2021-06-23)

**Date and time:** 23/06/2021, 2pm - 3pm AEST  
**Location:** WebEx  
**Dial-in details:**  
* https://csiro.webex.com/csiro/j.php?MTID=m64ff82797cdd2fb0779c845915fffcea 
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 154 143 2512  
* Quick Dial: +61262464433,1541432512%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 178](https://github.com/ConsumerDataStandardsAustralia/standards/issues/178)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* Release plan: schedule of forwards looking standards releases
* [Open Decision Proposals](#open-decision-proposals): key consultation dates
* [Iteration 7 Issues](#iteration-7-issues): Change requests for review
* Normative standards review process

* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
The purpose of the call this week is to review the in flight change requests and conclude the maintenance iteration. The meeting will also review the process for consulting on the Future Plan's [Normative Standards Review](https://github.com/ConsumerDataStandardsAustralia/future-plan/issues/34) issue.

* Allow 5 min for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
* [ ] DSB to raise a Decision Proposal cover the Normative References Review item in the DSB's Future Plan. 


## Release plan

The following release plan provides an upcoming view of the changes to be released:

* v1.10.0 was release June 1st.
* v1.11.0 Changes arising from DP160 and DP187, targeting pre-July
  * DP160 (consultation closed)		
    * Updates to unavailable account standard for non-individuals, partnerships, secondary users
    * Secondary user instruction withdrawal standard
  * DP187 (consultation closing 18 June)
    * Disclosure consent standard
    * Update to ADR consent standard
    * Disclosure consent withdrawal standard

* v1.11.0+: Adopted Maintenance Iteration changes

## Open Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |
186 | 02/07/2021 | [Decision Proposal 186 - Engineering Support](https://github.com/ConsumerDataStandardsAustralia/standards/issues/186) |
182 | 09/07/2021 | [Decision Proposal 182 - InfoSec Uplift for Write](https://github.com/ConsumerDataStandardsAustralia/standards/issues/182) |
183 | Pending | [Decision Proposal 183 - Purpose Based Consents](https://github.com/ConsumerDataStandardsAustralia/standards/issues/183) |

### Recently closed

| DP # | DP |  
| :-- | :-- |
187 | [Decision Proposal 187 - CX Standards \| Disclosure Consents](https://github.com/ConsumerDataStandardsAustralia/standards/issues/187) |
166 | [Decision Proposal 166 - CX metrics for Data Holders](https://github.com/ConsumerDataStandardsAustralia/standards/issues/166) |
180 | [Decision Proposal 180 - Energy Draft Feedback Cycle 3](https://github.com/ConsumerDataStandardsAustralia/standards/issues/180) |
176 | [Design Paper: an ‘opt-out’ data sharing model for joint accounts in the banking and energy sectors](https://github.com/ConsumerDataStandardsAustralia/standards/issues/176) |
177 | [Design Paper: a peer-to-peer data access model in the energy sector](https://github.com/ConsumerDataStandardsAustralia/standards/issues/177) |
168 | [Decision Proposal 168 - Separate Consents / Authorisation Withdrawal](https://github.com/ConsumerDataStandardsAustralia/standards/issues/168) |
162 | [Decision Proposal 162 - CX Standards / Joint Accounts / Authorisation Flow](https://github.com/ConsumerDataStandardsAustralia/standards/issues/162) |
160 | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |
156 | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |
155 | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |
154 | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |


## Iteration 7 Issues

The following changes have been staged for review:

| Change Request | Recommendation | Impact | Details |
| :-- | :-- | :-- | :-- |
| [transactionId conditional documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/370) | Adopt change. | No breaking changes. Documentation clarification. | **Change Request**: Update the description for transactionId to include "Mandatory if isDetailAvailable is set to true".<br/>**Context**: This makes the implied requirement explicit and clear. It doesn't change or affect existing implementations. |
| [financialInstitution should be marked as conditionally required](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/342) | Don't adopt, but correct documentation bug. | Non breaking change | **Change Request**: Introduce a new data field to denote when financialInstitution is not populated due to card scheme payment<br/>**Context**: Feedback during the iteration calls suggested improvements by Visa and other card schemes may make it possible to populate the financialInstitution in future. |
| [Clarify alignment of lastUpdateTime in CommonPerson schema and updated_at claim](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/342) | No change | No impacts | **Change Request**: Make lastUpdateTime mandatory<br/>**Context**: The standards are correct as published |
| [Remove redundant future dated obligations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/379) | Adopt change | Non breaking changes. Documentation clarification. | **Change Request**: Remove references in the standards to obligations in the past<br/>**Context**: Removes legacy obligation statements more than 3 months older than the current release of the standards.|
| [Typos in HTTP Headers documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/381) | Adopt | Non breaking change | Documentation fix |
| [Fix typos in CX Standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/382) | Adopt | Non breaking change | Documentation fix |
| [Levels of Assurance (LoAs) navigation bug](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/385) | Adopt | Non breaking change | Documentation fix |
| [Documentation bug: 422 error codes - description should refer to request body not URI](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/389) | Adopt | Non breaking change | Documentation fix |
| [Minor typo in Product Fee Types documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/386) | Adopt | Non breaking change | Documentation fix |
| [Error Response Structure - Does it contain "description" or "detail"?](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/392) | Adopt | Non breaking change | Documentation fix |

The following changes did not have sufficient feedback:

* [Addition of enums for extensionUType and service in extendedData - BankingTransactionDetail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/181)
  * https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/181
  * https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229
  * **Change Request**: Add support for other NPP service overlays such as X2P2 and X2P3
  * **Recommendation**: No change.
  * **Impact**: No impacts.
  * **Context**: NPPA have advised that X2P2 and X2P3 are not yet defines as the NPP's Mandated Payment Service was priorities. No banks provided further details to the contrary.
  * There has been other discussion around providing better representation of existing payment schemes for instance, expanding transaction detail to clearly differentiate the payment schemes. Should this work be progressed instead?:
    * BPay: BPAY reference id
    * Traditional payments: BSB, Account Number etc
    * International payments: Routing codes, payment instructions, intermediaries etc.
    * NPP payments distinguished by service name and service version
    * Internal Transfers: Source/Destination account 
    * Card payments

The following changes were not addressed:

* [Confusing use of the term 'base path'](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/373)
* [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150)

## Normative standards review process

Link to the normative standards review can be found here: https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/tree/master/reviews.

FAPI 1.0 Part 1 analysis is now available.

## Any other business
Address any other business arising from the community

***
<br/><br/><br/>


# Meeting Minutes
## Notes
* Reviewed changes proposed to the data standards. No changes opposed.
* Reviewed FAPI 1.0 Part 1 analysis

## Other business

* No other business

## Next Steps

* DSB to raise the change requests for upstream spec analysis