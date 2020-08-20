## DSB Maintenance Iteration 4 - Final iteration review - Agenda & Meeting Notes (2020-08-19)

**Date and time:** 19/08/2020, 2pm - 3pm AEST
**Location:** WebEx
* https://csiro.webex.com/csiro/j.php?MTID=m1a847c216c0578e19845184f08cdd878
* Dial In Number: <a href="tel:+61 2 6246 4433">+61 2 6246 4433</a>
* Dial In Access Code: 165 673 5848 
* Quick Dial: <a href="tel:+61262464433,1656735848##">+61262464433,1656735848##</a>

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/3)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Release 1.4.0](#release-140): Progress update to v1.4.0 release
* [Iteration Candidates](#change-requests): Review of recommendations for this iteration
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#next-steps)

## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Objectives
* Finalise recommendations for in-scope change requests
* Discuss implementation impacts and obligation dates

## Actions
- [ ] WBC analysis of NPP changes for https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229

## Release 1.4.0
* Release 1.4.0 released 12/08/2020
* Release Notes: https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.4.0.html#v1-4-0-release-notes

## November obligations
* Review of feedback and final recommendations in progress
* [Decision Proposal 135 - November 2020 Consent Obligations: fixes and clarifications](https://github.com/ConsumerDataStandardsAustralia/standards/issues/135)
* [Noting Paper 136 - November 2020 Consent Transition Guidance](https://github.com/ConsumerDataStandardsAustralia/standards/issues/136)

## Decision Proposals
**Open**
* Enhanced Error Handling, Consumer Experience: [Decision proposal 127](https://github.com/ConsumerDataStandardsAustralia/standards/issues/127).

**Under Review**
* Enhanced Error Handling, Payload Structure: [Decision proposal 119](https://github.com/ConsumerDataStandardsAustralia/standards/issues/119) 
* Enhanced Error Handling, Identification of additional HTTP Status Codes: [Decision proposal 122](https://github.com/ConsumerDataStandardsAustralia/standards/issues/122).
* Enhanced Error Handling, Application of HTTP Status Codes: [Decision proposal 121](https://github.com/ConsumerDataStandardsAustralia/standards/issues/121).
* Enhanced Error Handling, Error Catalogue: [Decision proposal 120](https://github.com/ConsumerDataStandardsAustralia/standards/issues/120).
* [Decision Proposal 135 - November 2020 Consent Obligations: fixes and clarifications](https://github.com/ConsumerDataStandardsAustralia/standards/issues/135)

## Iteration Candidates
**Iteration Summary**
* [Kickoff call](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-4---Kickoff-&-Backlog-Grooming---Agenda-&-Meeting-Notes-(9th-July-2020))
* [Adoption of iteration scope](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-4:-Finalisation-of-Iteration-Scope:-Agenda-&-Meeting-Notes-(22nd-July-2020))
* [Review of iteration change requests](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-4:-Iteration-checkpoint:-Agenda-&-Meeting-Notes-(5th-August-2020))
* Project board: https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/3
* The prioritised list of iterations candidates was supported. The final scope for the iteration adopted is available here: https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/3

### Review of Change Requests

\# | Change Request | Proposed Status | Recommendation | Obligation dates \/ Implementation considerations  
:-- | :-- | :-- | :-- | :--  
#42 | [ANZSIC Code multiple version support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/42) | <b>Supported</b>: Updated Consultation Proposal; | Adopt versioning support for ANZSIC 2006 and ANZSCO 2006 v1.0 - 2013 v1.3 codes | Future dated obligation (FDO) necessary - breaking change. Proposed February 2021.  
#153 | [Maturity instructions for a term deposit may not always be known](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/153) | <b>Supported</b>: Updated Consultation Proposal; <br/><i>Original Change Not Supported</i> | <ul><li>maturityInstructions remains mandatory</li><li>Update the description field</li><li>Introduce new ``HOLD`` enumeration for maturity instructions</li></ul> | FDO proposed Feb 2021. Should not break existing implementations
#150 | [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150) | Carried Over | Insufficient feedback | N/A
#151 | [A payee may have no nickname provided by the customer](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/151) | <b>Supported</b>: Updated Consultation Proposal; <br/><i>Original Change Not Supported</i> | Nickname remains mandatory and change description to be "determined by the Data Holder in line with existing digital banking channels"  
#152 | [CRN in BankingBillerPayee should be optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/152) | <b>Supported</b>: Updated Consultation Proposal; <br/><i>Original Change Not Supported</i> | Conditionally mandatory. Introduce enumeration for CRN Type | FDO is necessary - breaking change. Proposed February 2021.
#176 | [Update Query Parameter Transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/176) | Not Supported | No consensus | N/A
#177 | [Negative Available Balance in Get Balances response](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/177) | Not Supported | Available balance remains zero or greater. | N/A
#229 | [Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) | Carried Over | Insufficient feedback | N/A
#271 | [Update Get Metrics rejections counts and clarify affected APIs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/271) | **Supported** | Option C - authenticated AND unauthenticated rejection counts. | FDO is necessary - breaking change. Proposed Feb 2021.
#240 | ['SHOULD' for access token revocation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/240) | Not Supported | Access Tokens must be able to be revoked by ADRs | N/A
#273 | [Update claims permitted in Token Introspection](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/273) | **Supported** with changes | Username is excluded | FDO is necessary - breaking change. Proposed Feb 2021.
#272 | [Transition arrangements for November 2020 CDR Consent obligations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/272) | In Consultation | See DP 135 | N/A
#266 | [Decrement BankingProduct](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/266) | Not supported | This change to increment BankingProduct was intentional to align with ``BankingProductDetail`` | N/A
#247 | [ADR Revocation Endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/247) | Carried Over | For discussion | 

---

# Notes

**Actions**  
- [ ] WBC to provide analysis on the schema changes for SCT transactions and X2P1.02/03.
- [ ] DSB to follow up with discussion on whether all authenticated/unauthenticated rejection counts are accessible in real-time (e.g. where WAF logs need to be ingested over a period of time)
- [ ] DSB to review proposed obligation dates in conjunction with ACCC phasing obligations for February

**Supported change requests**

The following change requests have been supported - this may include an updated position
* #42: ANZSIC Code multiple version support
  * Updated proposal supported to introduce versioning for ANZSIC and ANZSCO codes
* #153: Maturity instructions for a term deposit may not always be known
  * Maturity instructions will remain mandatory 
* #151: A payee may have no nickname provided by the customer
  * Payee nickname will remain mandatory
* #152: CRN in BankingBillerPayee should be optional
  * Updated proposal makes CRN conditional based on CRN Type; it would remain mandatory for fixed CRNs
* #271: Update Get Metrics rejections counts and clarify affected APIs
* #273: Update claims permitted in Token Introspection

**Carried Over**

The following change requests have been carried over in the next maintenance iteration over to allow time to consult and review  
* #150: A loan may have no end date but loanEndDate is mandatory
* #229: Service field in the Get Transaction Details API
  * Further DH analysis to be provided to progress this change request in the next iteration
* #240: 'SHOULD' for access token revocation
* #272: Transition arrangements for November 2020 CDR Consent obligations
  * Run through DP 135
* #247: ADR Revocation Endpoint
  * Noting that further consultation under the CDR Register stream is being consulted

**No Change Adopted**
* #177: Negative Available Balance in Get Balances response
* #176: Update Query Parameter Transaction
* #266: Decrement BankingProduct

#### Other business  
* Discussed the cumulative affect of changes with future dated obligations combined with Rules-related obligations required by ADRs and DHs

## Next Steps
* DSB to progress supported changes through the decision process for approval by the Data Standards Chair