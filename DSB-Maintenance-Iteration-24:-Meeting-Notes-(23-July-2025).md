### Meeting Notes

- The second meeting for MI 24 aimed to finalise candidates for consultation in this iteration.

## Release Plan 

- The current version is 1.34.1, published on 11 April 2025.
- A number of decisions are either anticipated or have been made by the Data Standards Chair in recent weeks, the proposed sequence of these releases is:
  - Targeted V1.35.0
    - [Consultation Draft 364 - Maintenance Iteration 22](https://github.com/ConsumerDataStandardsAustralia/standards/issues/364)
      - Decision imminent
    - [Consultation Draft 369 - Redirect to App - Draft Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/369)
      - Decision made
    - [Consultation Draft 370 - Amendment of Banking Decision 338 Obligation Date - Draft Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/370)
      - Decision made
    - [Consultation Draft 367 - March 2025 Rules - Draft Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/367)
      - This decision includes Non-Bank Lending 
        - Decision made
  - Targeted V1.36.0
    - [Consultation Draft 371 - Maintenance Iteration 23](https://github.com/ConsumerDataStandardsAustralia/standards/issues/371)
      - Consultation on changes arising from MI23 is expected in the coming weeks
- Changes arising from this MI will be published in version 1.37.0 or later. 

## Requirements Analysis
**CX** 
- <ins>TBA CX Guidelines - ACCC Onboarding - White Labelling Scenarios</ins>
  - In consultation with partner agencies on requirements. 
  - No further information to share at this time.

**Banking**
-  TBA - Outstanding Banking Issues
   - **ACTION:** DSB to review issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) to determine the best way to proceed.
- [687 - Bank account balance calculation time is indeterminate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/687)
  - Dependent on outcome of issue [#656](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656) in MI22 Decision 
  - No updates available, decision pending.
- [697 Commercial Credit Card Structure under Get Account Details](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/697) 
  - The detail in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/697#issuecomment-3051557865) suggests a compliant way to deal with the scenario.
    - **ACTION:** NAB and other participants to review proposal and provide views or suggest alternative solutions.

**Register** 
- [706 Client authentication for Get Data Holder Brands](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/706)
  - **OUTSTANDING ACTION:** Participant thoughts on whether the API could be made public or if there are particular concerns or sensitivities around that information are welcomed. 
  - Potential options include:
    - adding detail to Get Data Holder Brand Summary; 
    - adding a new end point; and 
    - removing authentication from Get Data Holder Brands.

## MI24 Proposed Candidates 

**Holistic**
- [705 - Maintenance Iteration 24 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/705) 
  - No requests had been posted on this issue.

**CX**

All of the following CX issues are in progress, with no specific update to provide.  All issues will be considered as candidates for MI24 and can be carried over into MI25 if there is insufficient feedback from the community or capacity to complete them.
- [684 CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684) 
- [693 CX Guidelines - Historical date ranges for Authorisations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/693)
- [700 - CX Guidelines - Redirect to App (R2A) CX Guidelines Changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/700) 
- [701 - CX Guidelines - Data Language Standards changes stemming from CD367](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/701) 
- [702 - CX Guidelines - Required and voluntary data - Authorisation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/702) 
- [703 - CX Guidelines - Pre-Consent](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/703) 
  - **OUTSTANDING ACTION:** Skript and SISS to post details of current Nominated Representative experiences on this issue.
  - **OUTSTANDING ACTION:** DSB to refer Nominated Representative comments from Skript and SISS to Treasury.

**Register**
- [665 - Review Register error code documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/665) 
  - **ACTION UPDATE:** ACCC to provide detail on which codes will change to confirm impact. This may support a non-breaking change.
    - ACCC and DSB are working through permutations of errors and will post the outcomes for review shortly.
  - **ACTION UPDATE:** ACCC to advise anticipated release of endpoints with updated error codes, and the subsequent deprecation of the current versions. 
    - New errors for Register APIs will be incorporated into the changes required for NBL, a release date has yet to be set.

**Banking**
- [173 - Behaviour where posted transactions only have an associated date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/173) 
  - No progress to report.
  - DSB will contact Data Holders impacted by this change in the coming fortnight.
  - More information will be provided in the next call.
- [696 - BankingAccountV2: productName](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/696) 
  - The outcome arising from discussion in the MI call has been posted in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/696#issuecomment-3105874837).   
- [707 - Change to BankingProductLendingRateV3 to support a RANGE](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/707) 
  - Current schema requires loans with a min and max rate to be duplicated increasing PRD maintenance effort.
  - One participant suggested:
    - applicability conditions could be used to express criteria required to achieve a lower rate through a customer negotiation. 
    - indicated a preference to maintain a less precise structure of the data to provide data holders with flexibility.
    - support for the issue to be considered as a candidate if there is no way to convey factors that enable rate discounting through customer negotiation.
  - Benefits to reduce effort to maintain lending data and provide better quality of data.
  - The group reiterated this change isn't intended to create a relationship between product reference data and consumer data. 
  - This topic affects lending and deposit rates.
  - Is tailored flag, based on customer, but that would mean we don't supply lending rates at all.
  - The general approach for PRD is to record the worst case, i.e. highest lending rate or lowest deposit rate.
  - Supported as a candidate for this MI.

**Energy**
- [474 - Update description of energy API attributes (where applicable) to specify which rates are GST exclusive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/474) 
  - Supported as a candidate for this MI.
  - Guidance on this issue has caused confusion in the past. 
  - Seeking advice from Energy DHs on whether this would be a breaking change.
    - **ACTION:** AGL to review issue and provide comments in the next meeting.

**NOTE:** As the Iteration progresses, to allow standards maintenance consultation to focus on the detail of unresolved issues, it is assumed that proposed solutions can be taken forward in a Consultation Draft for the Chairs approval unless there are opposing views raised before the final call of the iteration. The DSB encourages participants to post their views on issues as early as possible.

## Any other business
None