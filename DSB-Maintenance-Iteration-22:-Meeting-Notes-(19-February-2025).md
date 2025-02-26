# Meeting Notes

## Release Plan

- Current version is 1.33.0, however the decision on [Decision Proposal 338 - Updates to Banking Products and Accounts - Binding Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/338#issuecomment-2664265747) was made on 18 February and resulting changes will be published in version 1.34.0.
- Changes resulting from this MI will be published in version 1.35.0 or later.

## Discussion Notes on proposed candidates

**Maintenance Iteration 22**

[#683 - Maintenance Iteration 22 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/683) 

- Noted that the issue is available to capture minor corrections and non-breaking changes.
- Highlighted the comment regarding the _isSecondaryDataHolderError_ field proposed to be added to the Energy API schema as a non-breaking change.

**CX** 

[#674 - CX Guidelines - Updates stemming from 2024 Consent Review changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/674) 

- CX team reiterated that the final feedback and questions period for the draft CX Guidelines wireframes and Change Logs was closing on February 20, 2025.

[#684 - CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684)

- A question arose about whether Clause 7.2 of Schedule 3 would affect both ADRs and data holders. The DSB clarified that this clause will affect accredited persons who are ADIs, and may affect non-bank lenders once NBL rules take effect.
- There was an action item for the community to submit questions they want addressed in these CX Guidelines. The deadline was extended to COB Friday, February 21.

**Security**

[#650 - Weaken JARM Encryption Requirements for ADRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/650) 

- Issue was discussed.
- The DSB has noted that the majority of Data Holders do not advertise support for JARM authorisation encryption.
- Where Data Holders advertise support but ADRs choose not to use it, the standards allow the Data Holder to encrypt the response anyway, due to the statement noted in the issue. It is unclear how many Data Holders actually do this.
- This issue proposes the removal of the statement that allows Data Holders to encrypt responses where the ADR has not requested it.
- **ACTION** Data Holders to raise any concerns with the removal of the 'MAY' statement.

**Register** 

[#679 - Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679)- 
 
- Issue was reviewed.
- Proposal is for minimal change to allow ADR maintenance.
- **ACTION** Data Holders to raise any concerns with making some SSA fields modifiable to support ADR updates.

[#682 - Spec alignment - OpenID Provider Configuration and issuer value](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/682)

- Issue was reviewed.
- ACCC team analysing impact.

[#671 - Remove deprecated Register scope detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/671)

- Issue was reviewed.
- Proposal is to remove deprecated sector-specific scope documentation.

**Banking** 

[#656 - A status of POSTED should indicate the final update for a transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656) 

- Issue was reviewed.
- Participants noted support for option 1 in the [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656#issuecomment-2472273922).

[#553 - Running balance available under transaction detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553) 

- Issue was reviewed.
- One participant suggested that an NFR may solve the problem of misaligned balances and transactions.
- Other participants commented that a timestamp provides a more functional solution to work with.
- It was suggested that _effectiveAt_ may provide a clearer interpretation of when the balance value was accurate. 
- Participants noted the intent is that posted transactions are available and align to the balance as at the _effectiveAt_ time.
- **ACTION** Participants to provide views on wording that provides the clearest interpretation.

[#681 - Retirement date for Get Transaction Detail V1](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/681)

- Issue was reviewed.
- Proposed retirement date of Get Transaction Detail V1 would align to the obligation date for Decision 338 changes (10 Nov. 2025).

[#678 - New Error Code for Product Data Requests where the Data Holder does not hold the required Product Reference Data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/678) 

- Details noted on the issue in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/678#issuecomment-2667670438).

[#642 - Update guidance for Banking account rate detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/642)

- Issue was reviewed.
- Proposal is to update guidance to indicate that rate detail must be provided when one or more rates are defined.

[#471 - Additional credit card fields](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/471)

- Participants noted challenges with identifying transactions made with different cards on an account, in support of business accounting use cases.
- **ACTION** SISS Data Systems to create a more specific CR to be considered as a candidate in this MI.

**Potential new issue relating to banking issues included, but deferred in Decision 338**
- **ACTION** Frollo to summarise of key aspects from issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) in a new CR to be considered as a candidate in this MI. Further discussion with DSB may be required.
- Challenges relate to lending use cases relying on Account data, including:
  - Fixed rate end date
  - Revert rate
  - Interpretation of the application of discount rates
  - Other stages that a rate may go through.

**Energy** 

[#680 - Jurisdiction Code of ISO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/680)

- AEMO discussing the issue and requirements with the ACCC.

[#677 - Energy transaction fields should be conditional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/677)
 
- Candidate proposed by the DSB.
- Issue was reviewed.
- Noted the comment on the issue indicating participant support for the change to be non-breaking.

[#662 Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards/issues/364#issuecomment-2649770440)

- Issue was proposed for consideration in the MI, but not discussed in detail.

**NFR** 

[#660 - Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) 

- Issue was reviewed and options discussed.
- Concern regarding regular planned outages was noted.

## Other Business 
None