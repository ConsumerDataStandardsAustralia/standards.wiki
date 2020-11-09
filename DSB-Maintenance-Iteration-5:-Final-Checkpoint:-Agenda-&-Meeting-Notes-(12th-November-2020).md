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

**NPP update**
* DSB / NPPA NDA complete
* DSB access to NPPA technical documentation pending

**Change Requests For Discussion**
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
    * **Proposal pending**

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
### Current Situation
Scheduled payments only allow for a global payee reference and payee nickname to be set regardless of the number of payment instructions in the payment set which each might represent different transactions to different payees. As such, banks cannot cater for different payee references and payee nicknames for each transaction.

### Problem Statement
Currently the payee reference and the nickname, acting as short display name for the payee, are required when describing a scheduled payment. However, many banks allow their customers to enter different payee references for each payment instruction in the scheduled payment's payment set. This would not preclude a common payee reference, but if present, it should be superseded by references for each payment in the payment set.

Further to this, the intention of nickname was a display name for the scheduled payment itself not the payee, so making this clear is important.

### Options
| Options Considered | Description | Impacts and Implications |
| :-- | :-- | :-- | 
| Option A - No change | Current state - this would mean that the individual payments within a scheduled payment set could not support a payee reference or nickname and only a global payee reference could apply. This would be in objection to how many of the banks have described their solutions offered to customers | <ul><li>No change</li><li>Payee reference unlikely to be used by banks because they allow customers to set the payment reference on a payment instruction level not at the global scheduled payment level</li></ul> |
| Option B - Make existing fields optional | Make the existing nickname and payeeReference fields optional. This would allow banks to leave this data out if they don't support global instructions but still has the shortcomings of Option B. | <ul><li>Breaking change</li><li>Little difference to the current state which allows for empty string to be presented when the data is not provided</li><li>Doesn't solve the core problem of allowing multiples</li></ul> |
| Option C - Support individualised payee references <br/>**RECOMMENDED** | This change would allow for payee reference to be set as a global value but also override at the individual payment instruction within the payment set. This would allow the greatest flexibility whilst solving for current banking experiences. | <ul><li>Breaking change impact to ADRs and DHs however that is to be validated with the community.</li><li>Alignment of future dated obligations should consider impact and overhead to non major banks so they don't have to support multiple versions</li><li>Allows for both global and individual payment references</li> |

#### Options Analysis
| Option | Ecosystem Cost/Effort | Architecture Alignment | Functional Match | Security Alignment | Extensibility | Ongoing Maintenance |
| :-- | :--: | :--: | :--: | :--: | :--: | :--: | 
| Option A - No change | :white_check_mark: |	:x:	| :x:	| :white_check_mark: | :x: | :white_check_mark: |	
| Option B - Make existing fields optional | :white_check_mark: | :x: | :x: | :white_check_mark: | :x: | :white_check_mark:	|
| Option C - Support individualised payment references	| :star: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:	 | :white_check_mark: |

**Legend**
- :white_check_mark: - aligned / good fit  
- :star: - partially aligned / fit  
- :x: - poor alignment / fit  

#### Option C changes proposed
*changes marked in _italics_.

To accommodate for multiple payee references, the following changes are recommended:  

| Model | Field | Field Conditionality | Field Description | Change required |  
| :-- | :-- | :-- | :-- | :-- |  
| ``BankingScheduledPayment`` | ``payeeReference`` | _conditional_ | The reference_, if applicable,_ for the transaction that will be used by the originating institution _for all payments in the payment set_ for the purposes of constructing a statement narrative on the payer’s account. Empty string if no data provided	| Change payeeReference to be conditional |  
| ``BankingScheduledPayment`` | ``nickname`` | optional OR _mandatory_ | The short display name of the _scheduled payment_ as provided by the customer if provided. _Where a customer has not provided a nickname, a display name derived by the bank for the scheduled payment consistent with existing digital banking channels_ | Change nickname to be defined as the display name of the scheduled payment, not the payee |
| ``BankingScheduledPaymentTo``	| _``nickname``_ | _optional_	| _The short display name of the payee as provided by the customer unless ``toUType`` is set to ``payeeId``_ | Add payee nickname as an optional field in BankingScheduledPaymentTo |
| ``BankingScheduledPaymentTo``	| _``payeeReference``_ | _conditional_ | _The reference for the transaction that will be used by the originating institution for the given payment in the payment set for the purposes of constructing a statement narrative on the payer’s account. If not empty, it overrides the value provided at the ``BankingScheduledPayment`` level_ | Add ``payeeReference`` as a conditional field in ``BankingScheduledPaymentTo``. | The ``payeeReference`` at the ``BankingScheduledPayment`` level can be provided by the customer but if the payeeReference is provided within ``BankingScheduledPaymentTo`` this overrides the default set at the ``BankingScheduledPayment`` level.

#### Impacted Endpoints
* Get Scheduled Payments for Account v1
* Get Scheduled Payments Bulk v1
* Get Scheduled Payments For Specific Accounts v1

All end points are current version 1 and this change might result in a v2 to all three end points.

### Implementation Considerations
This change may be considered as non-breaking if DHs are comfortable with the change not creating implementation impact. Because the change would downgrade a mandatory field to conditional, it could be seen as non breaking from the perspective that any bank that is compliant with the mandatory setting of the field would continue to be compliant. As ADRs have not yet built to a productionised versions (DHs are going live the end of November), this could be dealt with without breaking change impact to ADRs.

**_However_**, this change would, if considered a breaking change by the community, would result in a future dated obligation because it would impact existing ADR client implementations. Data Holders would only be impacted if they continued to support.
Initial Data Holders: initial data holders commenced production implementation of scheduled payment APIs from November 2020. This change would have an impact on their existing implementations
Non-Major Data Holders: non-majors are required to implement scheduled payment APIs from November 2021. This change would have an impact on currently delivery and the provision of two versions would be overhead that could be avoided.
The proposal of a future dated obligation of November 2021 would align with non-major implementation timeframes, and allow for a four-month implementer's draft for additional changes to these end points. At the same time, for non majors, they could adopt v2 without a v1 obligation. This would also provide sufficient timeframes for ADRs to update their builds.

| Stakeholder / System impact | Impact analysis | Considerations | Proposed milestones | 
| :-- | :-- | :-- | :-- |
| Initial Data Holder	| HIGH | Must support both v1 and v2 of scheduled payment APIs | November 2021 | 
| Non-Major Data Holder	| HIGH | Proposed only need to support v2 of scheduled payment APIs | November 2021 |
| ADR	| MODERATE | Any use cases consuming scheduled payments must be updated to accomodate v2 | November 2021 |
| CDR Register | NONE | No impact | N/A
| Conformance Test Suite | NONE | No impact: CTS does not test conformance of banking APIs | N/A |
| DSB Validation Tools | LOW | Impact to Java Artefacts to check for conditional implementation and overrides | Prior to DH obligations |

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
