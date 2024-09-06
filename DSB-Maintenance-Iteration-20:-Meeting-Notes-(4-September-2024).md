# Meeting Notes

## Release Plan
* Current version is v1.31.0. 
* The outcome of Maintenance Iteration 20 will be published in v1.32.0.

## Maintenance Iteration 20 Candidates 

**Holistic Changes** 
- [#647 - Maintenance Iteration 20 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/647) 
  - A range of Non-breaking changes have been staged for review and will be published in v1.32.0.
  - No FDO applies.

**CX**  

- [#646 Clarify selection of Trusted Adviser in the CX Guidelines](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/646)
  - A visual example of the changes proposed in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/646#issuecomment-2300641453) have been provided in a [Figma file](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/646#issuecomment-2325659379) to explain how they will be applied to the CX guidelines.
  - Unless further comments are made, the proposed changes will be finalised and published on the CX Guidelines website.
    - **ACTION:** Participants are invited to respond on the proposed changes.
    - No FDO applies.

**InfoSec**
- [#648 - Adopt BCP 195 for TLS ciphers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/648) 
  - While there's been no indication the proposed solution is a breaking change it will be assigned an FDO to provide participants time to evaluate and adopt the new requirement.
  - BCP195 is actively maintained, details available in these resources:
    - BCP195 link: https://www.rfc-editor.org/info/bcp195 
    - Information on BCP 195 » RFC Editor links to two RFCs including recommendations for the secure use of TLS. This RFC incorporates the recommended cipher suites for TSL 1.2+ https://www.rfc-editor.org/rfc/rfc9325.html
  - A breaking change will be staged for review and published in v1.32.0.
  - FDO of 17 March 2025 applies.

- [#650 - Weaken JARM Encryption Requirements for ADRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/650) 
  - Unresolved.

**Banking**
- [#641 - Update CDS documentation to clarify expected rate value 'sign' (+/-) for each RateType](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/641)
  - The proposed change in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/641#issuecomment-2221844726) aligns with current interpretation.
  - Non-breaking change has been staged for review and will be published in v1.32.0.
  - No FDO applies.

**Energy**
- [#644 - AmountString field type impractical for energy tariffs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/644)
  - This issue will result in 'No change' and will be closed.

- [#652 - Specify units of currency to be used for the AmountString field type](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/652)
  - Non-breaking change has been staged for review and will be published in v1.32.0
  - No FDO applies.

- [#653 EnergyPlanTariffPeriod - cater for plans with no dailySupplyCharge](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/653)
  - Breaking change
  - Participants agreed the change can be accommodated in the FDO of 11 Nov 2024 for 
    - Get Generic Plan Detail v4
    - Get Energy Account Detail v5
  - As a result the change will be treated as errata to avoid incrementing the endpoint versions
  - The errata will be staged for review and published in v1.32.0
  - Existing FDO of 11 November 2024 applies

## Requirements Analysis

**Common**
- [#610 - Addition of an (18 or over) Age Verification Flag](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/610)
  - Given no use cases have been provided the DSB will close the issue on 13 September 2024.
    - **OUTSTANDING ACTION:** Participants to provide examples of use cases.
 
**Banking**
- [#553 - Running balance available under transaction detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553)
  - The outcome of discussions on this issue has been summarised in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553#issuecomment-2327844548).
  - The outstanding actions listed below still apply in the context of participants providing further insight on an appropriate course of action to resolve the problems experienced by ADRs with regard to account balances.
    - **OUTSTANDING ACTION:** ADR to clarify requirements in options proposed in original post. 
    - **OUTSTANDING ACTION:** ADRs to investigate whether information exists on differences between data holders that illustrate the problems with calculated balances.
    - **OUTSTANDING ACTION:** DHs to provide clarification on the difference between 'current' and 'available' balances.
    - **OUTSTANDING ACTION:** DHs to provide details on how balances are calculated.

- [#636 - Remove BankingTransactionDetail and incorporate extendedData into BankingTransaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/636)
  - This issue has been referred to the NFR Consultative Group for consideration of an asynchronous pattern.  Compliance issues have also been escalated to ACCC.
    -  **OUTSTANDING ACTION:** DSB to following up with NPP. **In progress**
    -  **OUTSTANDING ACTION:** Participants to provide feedback on summary of earlier discussions in [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/636#issuecomment-2220111886)

**Energy**
- #651 [Supporting HTTP Status 429 passthrough from Secondary Data Holder](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/651)
 - Planning on the trial to test use of error 429 is underway, see [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/651#issuecomment-2298290502), it is anticipated to commence in November.
 - The intention of the trial is to test use, and performance, of the 429 passthrough pattern:
   - used when a DH needs to respond to a request with a very large payload
   - when a request for a large payload is received the DH responds with a 429 message inserting the amount of time required to fulfil the request in seconds, e.g. 60 seconds
   - ADR acknowledges the retry time and follows up with a subsequent request at the specified time 
   - within that timeframe DH prepares the data to respond when the retry request is received
   - this pattern is also being discussed in the NFR Consultative Group, a copy of the minutes from these meetings are available here: https://consumerdatastandards.gov.au/non-functional-requirements-consultative-group.
    
**Security**
- [#628 - Addition of a DH-side endpoint for querying the status of a consent establishment flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/628)
  - The range of issues related to this change will continue to be progressed in the [Information Security Consultative Group](https://consumerdatastandards.gov.au/information-security-consultative-group), separate Decision Proposals and issue #649. 
  - Drafting content for Decision Proposals will be discussed in this forum where applicable.
 
- [#649 - Inconsistent JARM error responses](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/628).
  - A summary of the discussion on this issue has been posted on this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/649#issuecomment-2328222681).
  - There are also CX issues related to Nominated Representatives which makes up the majority (anecdotally 90%) of the failed consent flows ADRs are experiencing.

## Other business
- [#655 - Get Metrics V5 error metrics documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/655)
  - In reviewing Get Metrics data, it appeared some Data Holders are only providing the 500 error code which aligned with the previous versions of the Get Metrics endpoint. The structure was updated in v5 to require all 4xx and 5xx series error codes.
  - Many participants have implemented correctly, but noted the additionalProperties field had been a source of confusion. 
  - DSB is proposing to clarify that all 4xx and 5xx error codes are required.
  - Potential candidate for MI21.

- [#657 - Addition of LVR in the enumerated values list for constraintType](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/657)
  - In addition to new constraint types being considered in DP338 another constraint for Max LVR has been proposed and would likely be a minor change worth considering in MI21.

- Abandonment metrics
  - Recent guidance updated by ACCC on [Abandonments](https://cdr-support.zendesk.com/hc/en-us/articles/6461435303823-CDR-metrics-and-reporting-by-Data-Holders#Abandonments) clarifies synthetic requests to PAR endpoint should not be included in statistics.
  - Mentioned to raise visibility of this change.

## Next Steps
DSB will finalise the outcome of MI20 in the Decision Document for the Chair's approval and publish v1.32.0 as soon as possible.   