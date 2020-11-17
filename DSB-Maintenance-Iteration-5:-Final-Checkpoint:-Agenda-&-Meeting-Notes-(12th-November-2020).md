**Date and time:** 12/11/2020, 1pm - 2.00pm AEST (2pm - 3.00pm AEDT)  
**Location:** WebEx
* https://csiro.webex.com/csiro/j.php?MTID=md498fcab7a2000cbb4b0072b4b266111 
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 165 106 9550 
* Quick Dial: +61262464433,1651069550%23%23 

**Chair:** Mark Verstege, DSB   
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)    
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/4)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 138](https://github.com/ConsumerDataStandardsAustralia/standards/issues/138)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Change Requests For Discussion](#for-discussion): change requests and decision proposals for discussion
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
* [x] (Done) DSB to seek request for urgent treatment of Issue #325
* [x] (Done) ADR/DHs to confirm request for urgent treatment of Issue #325
* [x] (Done) CBA to provide options for dealing with #315 - Obligation based standards
* [ ] (In Progress) DSB to follow up with the ACCC regarding legal liabilities regarding access token revocation if this was changed to a SHOULD for Issue #240
* [ ] (In Progress) DSB to follow up with ADRs to get volume/frequency metrics for loss of refresh token issues regarding Issue #219
* [ ] (In Progress) DHs to provide implementation impact analysis for Issue #325
* [ ] (In Progress) DSB to publish consent lifecycle for input into Issue #175
* [ ] DSB to request that the second concern in Issue #247 of an adjacent polling method be raised as a separate change request
* [ ] DSB to publish recent clarifications of going-forwards position on payload and end point versioning to Issue #311

## For discussion

#### General updates

**NPP update**
* DSB / NPPA NDA complete
* DSB access to NPPA technical documentation pending

**Audience Claim Issue 325**
* Consultation on DP325 closes COB Monday 16/11/20
* Current plan is to create v1.6.0 of the data standards to address this urgent change, only.

#### Change Requests For Discussion
1. [#315: Obligation date-based standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/315)
    * **For discussion**
      * InfoSec versioning - profile level or section?
      * Future dated obligation table changes
      * Draft implementation branches and public staging repository
1. [#300: Alternate implementations for one-time consent](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/300)
    * **Proposal:** Adopt maximum 24 hour sharing duration to be allowed for one-time consent for separation of collection and use
    * **For Discussion:** 
      * Intent is to make it clear what one-time collection _is_ but this doesn't preclude ongoing data sharing use cases having overlapping 
sharing durations
      * Is there a better way to describe in the standards the distinction between consent, collection and use. e.g. one-time consent to collect vs ongoing consent to collect?
    * **Assumption:** This is a non breaking change
1. [#325: Future dated obligation for change to how audience is set for Data Recipients calling Data Holders](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/325)
    * **Proposal:** Decision Proposal posted to #325. For walkthrough and discussion
1. [#301: Consider changing BankingScheduledPayment to allow the capture of multiple nicknames and payeeReferences](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/301)
    * Refer to [#301 analysis](#analysis-301)
1. [#318: [1.5.0] Missing Changelog Item: (Nearly) All Enumerations Reordered](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/219)
    * **Proposal:** strictly order all enums by natural sort order
1. [#219: Allow retrieval of current refresh_token by arrangement ID](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/219)
1. [#320: [1.5.0] BPAY crnType introduced as mandatory and backported into existing version](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/320)
    * Refer to [#320 analysis](#analysis-320)

**Resolved Change Requests**
CR # | Issue Title | Outcome | Status | Issue Link
:-- | :-- | :-- | :-- | :--
\#321 | DepositRateType - Valid list of enumerations | Clarification provided. Standards documentation to be updated to include clearer requirement | Documentation change | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/321
\#309 | paymentsRemaining cannot currently be 0 | Non-normative example to be fixed to show value of "1" | Documentation change | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/309
\#300 | Alternate implementations for one-time consent | Standards documentation to be updated to support one-time collection and ongoing use | Change Supported | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/300
\#307 | Make Metrics API Brand Aware | CR closed by creator | No Change | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/307
\#312 | Implement Redirects for old Consumer Data Standards links | URL redirection has been fixed | Change adopted | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/312

<a name="analysis-301"></a>
## #301 Consider changing BankingScheduledPayment to allow the capture of multiple nicknames and payeeReferences
See GitHub Standards-Maintenance issue #301

---

<a name="analysis-320"></a>
## #320 BPAY crnType introduced as mandatory and backported into existing version
See GitHub Standards-Maintenance issue #320

---

## Any other business
For discussion

---

## Open Change Requests
The following change requests have been proposed for this iteration:

1. [#152: CRN in BankingBillerPayee should be optional](#152-crn-in-bankingbillerpayee-should-be-optional)
1. [#320: [1.5.0] BPAY crnType introduced as mandatory and backported into existing version](#320-150-bpay-crntype-introduced-as-mandatory-and-backported-into-existing-version)
1. [#229: Service field in the Get Transaction Details API / #181](#229-service-field-in-the-get-transaction-details-api--181)
1. [#300: Alternate implementations for one-time consent](#300-alternate-implementations-for-one-time-consent)
1. [#175: Premature Completion of Consent (Hybrid) Flow](#175-premature-completion-of-consent-hybrid-flow)
1. [#219: Allow retrieval of current refresh_token by arrangement ID](#219-allow-retrieval-of-current-refresh_token-by-arrangement-id)
1. [#240: 'SHOULD' for access token revocation](#240-should-for-access-token-revocation)
1. [#325: Future dated obligation for change to how audience is set for Data Recipients calling Data Holders](#325-future-dated-obligation-for-change-to-how-audience-is-set-for-data-recipients-calling-data-holders)
1. [#307: Make Metrics brand aware](#307-make-metrics-brand-aware)
1. [#315: Obligation based standards](#315-obligation-based-standards)
1. [#150: A loan may have no end date but loanEndDate is mandatory](#150-a-loan-may-have-no-end-date-but-loanenddate-is-mandatory)
1. [#301: Consider changing BankingScheduledPayment to allow the capture of multiple nicknames and payeeReferences](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-5:-Finalisation-of-Iteration-Scope:-Agenda-&-Meeting-Notes-(30th-September-2020)#301-consider-changing-bankingscheduledpayment-to-allow-the-capture-of-multiple-nicknames-and-payeereferences)
1. [#309: paymentsRemaining cannot currently be 0](#309-paymentsremaining-cannot-currently-be-0)
1. [#310: [1.4.0] BankingProductFee feeType adds Variable which is a new payload version](#310-140-bankingproductfee-feetype-adds-variable-which-is-a-new-payload-version)
1. [#318: [1.5.0] Missing Changelog Item: (Nearly) All Enumerations Reordered](#318-150-missing-changelog-item-nearly-all-enumerations-reordered)
1. [#319: [1.5.0] Missing Changelog Item: Maturity Instructions](#319-150-missing-changelog-item-maturity-instructions)
1. [#321: [1.5.0] Clarification of future obligation dates](#321-150-clarification-of-future-obligation-dates)
1. [#247: ADR Revocation Endpoint](#247-adr-revocation-endpoint)

---

# Meeting Minutes
## Notes
TBA

## Other business
TBA

## Next Steps
### Actions
TBA
