## Meeting Notes

- Meeting 5 of MI23 focused on finalising proposed solutions for the candidates that can be resolved. Candidates that cannot be resolved will be carried into MI24.

## Requirements Analysis

**Energy**

- [662 - Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/662) 
  - No update; still waiting on Policy advice which is anticipated to take some time.
  - There is potential for this to be resolved in the Energy Switching Experiment; refer to [Consultation Draft 368](https://github.com/ConsumerDataStandardsAustralia/standards/issues/368) for more details; if that's the case an update will be posted on this issue.
  - This issue will be moved to the backlog and reassessed when further information is available.

**Banking**

- TBA - Potential new issue relating to banking issues included, but deferred in Decision 338 
  - **ACTION:** DSB to review issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) to determine the best way to proceed.

- [692 - ISO 8601 - Home Loan Repayments](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/692) 
  - This issue has been moved to the Support Portal to discuss the requirements in more detail and will be moved to the backlog on conclusion of MI23.
 
- [697 - Commercial Credit Card Structure under Get Account Details](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/697)
  - NAB advises a fix to stop errors occurring will go live at the end of the month or shortly thereafter. 
  - The problem has been put on the rectification schedule until the fix occurs. 
  - The CR will remain open for further discussion.
    - **ACTION:** NAB to post details of the fix on the issue.
    - **ACTION:** DSB to assess next steps once NAB has posted.

## MI23 Candidates

**MI23** 

- [690 - Maintenance Iteration 23 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690) 
  - CBA is yet to post confirmation of their agreement with this [comment ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690#issuecomment-2903667076), however this change is confirmed for MI24.
  - Energy descriptions for amount strings proposed in this [comment on on issue #474](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/474#issuecomment-2920619783) will be adopted as proposed in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690#issuecomment-2923967580). The change is confirmed as non breaking.
  - All changes requested on this issue will be resolved in this MI..

**CX**

- [684 - CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684) 
  - Additional flows are being developed and will be posted as soon as possible
    - **ACTION:** Community views on draft guidance is welcome.
  - This issue will be carried to the next MI.

- [691- CX Guidelines - Expanding Amending BCDC CX Guidelines](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691)
  - Draft guidance, retaining existing amending detached BCDC and adding a variant for amending a bundled BCDC, has been posted in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691#issuecomment-2961143907).
  - An update has been posted on this issue, see [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691#issuecomment-3017274302).
    - **ACTION:** Community views on draft guidance is welcome.
  - Subject to feedback this guidance will be finalised on conclusion of this MI.
 
- [693 - CX Guidelines - Historical date ranges for Authorisations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/693) 
  - Not finalised, waiting on agency review.
  - A proposed CX Guideline has not been put forward for community consideration as yet.
  - This issue will be carried to the next MI.

**Register**

- [679 - Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679)
  - No feedback from DHs on the impact of this change has been received.
  - A proposal to rely on a configuration endpoint advertising SSA versions offered by DHs doesn't appear to be supported as a change at this time.
  - Additional changes proposed on the issue were intended to provide a better foundation for future DCR changes.
  - Intention of the original request was to streamline the standards. ACCC observes that most DHs do allow changes, so any impact is anticipated to be minor.
  - The proposed solution is limited to allowing fields to be modified and will be finalised in this MI. 

- [665 - Review Register error code documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/665) 
  - ACCC reviewed current implementation of register APIs and the [Future Improvements](https://consumerdatastandardsaustralia.github.io/standards/#future-improvements) sections of the standards and suggested a set of changes for 400 errors.
  - ACCC is reviewing the impact and will post details on the issue
  - These changes are likely to be introduced along with other register changes required to accommodate Non-Bank Lending
    - **ACTION:** ACCC to post detail of changes to error messages on the issue.
  - This issue will be carried to the next MI.

- [695 - Digicert Certificate Trust Chain Migration](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/695) 
  - ACCC has posted an update on the issue to confirm the date is fixed as notified in the last meeting, see [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/695#issuecomment-2999193919).
  - Communications from ACCC have been sent which explain how transition to the new certificate will work.
  - Further communication is targeted for 1 August to provide new certificates.
  - ACCC is considering where to house operational information which will inform an update to content in the [Certificate Management](https://consumerdatastandardsaustralia.github.io/standards/index.html#certificate-management) section of the standards.
    -  **ACTION:** ACCC to advise outcome of Certificate Management section review.
  - This issue is anticipated to be resolved in this MI.

**Energy**

- [686 - Superfluous timeZone property for EnergyPlanTariffPeriod schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/686) 
  - Original proposal to remove duplicates has been replaced with a description change. 
  - DECCA confirms proposed descriptions align with expectations. 
  - Proposal is to adopt the new descriptions to resolve the issue as a non-breaking change in this MI.

**Banking**
 
- [687 - Bank account balance calculation time is indeterminate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/687) 
  - This issue has been moved to Requirements Analysis for MI24 while we wait for the outcome on Issue 656 in the MI22 Consultation Draft.
  - Analysis will continue on how a timestamp field might be used if needed.

- [688 - BankingBalancePurse currency field is optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/688) 
  - The general assumption is that every DH is providing the currency value because the data doesn't make sense without it.
  - Discussion on differentiating between breaking change in source of data and behaviour of API. Providing data already in the schema may be a breaking change in the backend, but not in the API interface.
  - DSB is anticipating this is a non-breaking change as a value is already expected.
  - The proposed solution will be adopted to resolve the issue as a non-breaking change in this MI.

- [694 - Add a Card identifier to the Transaction endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694) 
  - A proposal has been made to resolve this issue, described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694#issuecomment-2914805050).
  - Further discussion on the description of the new field is required.
  - Priority for this change is corporate credit cards as opposed to retail accounts.
  - The proposed solution will be adopted to resolve the issue as a breaking change in this MI.
 
- [173 - Behaviour where posted transactions only have an associated date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/173) 
  - Two parts to this change, DSB is proposing to proceed with the guidance draft in this MI.  
  - One participant voiced support for guidance to proceed.
  - Guidance changes will not have any impact on the standards, however it may have an impact on DH implementations. 

**Documentation** 

- [668 - Review References detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/668)
  - Specific impacts on each change have been bolded to provide further clarity.
  - DSB is proposing to proceed with the clean up on these links to resolve the issue as a non-breaking change in this MI.

**NFR**

- [660 - Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) 
  - Two changes proposed
    - Part A Update non functional availability requirements; they MUST be commensurate to the day, length and frequency of other digital channels.
    - Part B Outage notifications extended to provide additional technical information to help ADRs understand the need for the outage. 
  - Important to note both Parts A and B will be proposed in the consultation draft.
  - Discussion on use cases affected by outages, described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660#issuecomment-3003281537).
  - Related issues, that are not addressed in the proposed solution, but should be considered in future discussions around the accurate reporting of partial outages.
  - Expectation is status endpoint should provide real time status. Services coming online earlier than planned is as equally important as delays in services coming online following a planned outage.  It was noted that a planned outage can become an unplanned outage and should be reflected in the status endpoint.
  - There is an expectation that outages are as minor as possible, and further discussion on a preference for partial outages. Options to provide notifications at product or customer level were discussed but not supported by DHs or ADRs.
  - The proposed solution will be adopted to resolve the issue as a breaking change in this MI.
 
## Any other business

**Maintenance Iteration 24**
MI24 will kick off on 9 July. The Consultation Draft issue will be created on the standards repository in the coming days, inviting participants to propose candidates for consideration.