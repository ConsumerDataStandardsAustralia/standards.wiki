# Meeting Minutes

## Release Plan
- v1.28.0 was published on 10 November which incorporates Candidate standards arising from Decision 306 and updated draft Non-Bank Lending standards.
- The outcome of MI17 will likely be published in v1.29.0.

## Maintenance Iteration 17 Candidates 
The issues listed below have been consulted on as candidates for this iteration and changes are underway.

NOTE: New actions from this call marked with ⚡ 

**Holistic Thread for MI17**
- [#612 – Maintenance Iteration 17 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/612) for minor documentation updates and other amendments.
  - Changes to Get Metrics error descriptions proposed to align with v4 and v5 changes, see [this comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/612#issuecomment-1740668536) 
  - [Number data type](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/612#issuecomment-1749849269) issue requires further DSB discussion and if changes are required they'll be staged for community review. ⚡ 
  - No concerns raised with other items on this thread.

**Banking:**
-  [#593 - Interest paid at maturity guidance for applicationFrequency in BankingProductDepositRate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/593)
     - Candidate standard proposed in [DP306](https://github.com/ConsumerDataStandardsAustralia/standards/issues/306).
     - Concern raised with regard to how it would be reflected in the MI17 decision document, DSB to consider and resolve. ⚡ 

**Energy:**
- [#587 - EnergyBillingDemandTransactionV2 - Measure Unit](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/587)
  - No objections for proposed change to have two versions run in parallel although concerns for ADRs having to support concurrent versions for an undefined period of time is a potential pain point.  
  - DSB to monitor and introduce a retirement date for old version if needed. ⚡ 

- [#613 - Time format change request for Energy Plan Data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/613)
  - Agreed in principle to proposed solution described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/613#issuecomment-1776516757) adopting ISO8601 however DSB needs to add specificity on the external reference for clarity.

**Schema**
- [620 - Authorization Response Algs should be conditional in RegistrationProperties](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/620)
  - Error in optional fields, authorization_signed_response_alg and authorization_encrypted_response_alg should be conditional as specified.
  - Non-breaking change.

**Documentation:**
- [#288 - Gap in CDS specs around the mandatory nature of 'redirect_uri' in the Token Request](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/288) 
  - Update required to non normative example. ⚡ 
  - Non-breaking change.

**Common**
- [#617 - Get Metrics v4 & v5 authorisations property changed from optional to mandatory as part of Maintenance Issue 599 & v1.27.0](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/617)
  - Issue discussed, no change to be made.
 
## Issues to carry over to Maintenance Iteration 18

**CX**
- [616 - Consumer's Data Holder(s) not available in ADR consent flow (potentially list not up-to-date)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/616)

**Common**
- [610 - Addition of an (18 or over) Age Verification Flag](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/610) 

**Errors** 
- [412 - Proposal to change specific error codes from MUSTs to SHOULDs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/412) 

**NFR** 
- [604 - Arrangements with large numbers (500+) of accounts](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/604) 
- [618 - Modification Request for Stages of Get Metrics v5 "abandonmentsByStage" Object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/618) 

**Documentation** 
- [473 - Add RFC8174 to list of normative references and update the use of Requirements Levels](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/473) 

## Maintenance Iteration 18
Maintenance Iteration 18 is scheduled to start on 7 February 2024.  The start dates for all MIs scheduled in 2024 can be found on the [Meetings ](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/MI-Meetings) page.

## Other business
None

## Next Steps
- DSB will stage the changes for issues that can be resolved in MI17 and prepare the Decision Document for the Chairs approval.
