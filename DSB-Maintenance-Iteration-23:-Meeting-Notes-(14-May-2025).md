## Meeting Notes

- This is the second meeting for MI 23, the purpose is to finalise candidates for consultation.

## Release Plan
* The DSB has changed the format of consultation papers and managing the outcomes of maintenance iterations. The changes arising from MI 22 will be consulted on for a further 28 days, which have been staged and will be described in a Consultation Draft. Changes to the standards appearing in the Consultation Draft will be detailed in an Explanatory Statement.
* Changes resulting from this MI will follow the same pattern, once the Iteration has concluded on 25 June, the changes will be staged and the DSB will consult on those changes for a further 28 days using the Consultation Draft and Explanatory Statement mentioned above.

## Consultations
* Noting extensions on current consultations
  * [Consultation Draft 369 - Redirect to App - Draft Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/369) **extended to close on 20 May 2025**
  * [Consultation Draft 367 - March 2025 Rules - Draft Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/367) **extended to close on 23 May 2025** 

## Requirements Analysis
**Energy**
- [662 - Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/662) 
  - Waiting on Policy advice, alternate solutions welcomed
  - No discussion

**Banking** 
- Issue # TBA - Potential new issue relating to banking issues included, but deferred in Decision 338 
  - **ACTION:** Frollo to summarise of key aspects from issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) in a new CR to be considered as a candidate in a future MI. 

- [692 - ISO 8601 - Home Loan Repayments](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/692) 
  - DSB is seeking feedback from Data Holders on the methods used to calculate repayments.

- [697 - Commercial Credit Card Structure under Get Account Details](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/697)
  - Skript proposing to discuss this in MI23
  - This issue is related to an open Jira ticket that's compliance related
  - Attempting to request account detail generates a 404 error code suggesting a temporary issue for account not being found but this is behaving as a block because the temporary issue is never resolved
  - Architecture of the CDR solution doesn't permit access to these fields but the same information is available from other DHs
  - Impact of proposed change would be significant across the ecosystem so not in favour of it proceeding.
  - Has implications with account authorisation - does the user with the card give consent or is it the account owner of the parent facility, therefore where does data and consent sit? Potentially permissions or entitlements for the users that are granted access to share certain data and how they align to the scopes.
  - This problem is exacerbated for ADRs where their frustrated clients have accounts with multiple banks and the CDR experience differs between them. These problems present as in issue for the ADR when it should be the DH.
  - DSB is working through the account and access issues with the CX team. Relates to card holder, account owner, nominated reps etc.
  - A relationship to issue [#694 - Add a Card identifier to the Transaction endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694) was noted.

**Documentation**
- [668 - Review References detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/668)
  - DSB is proposing to include this as a candidate in MI23 and is seeking feedback from participants to confirm it is a non breaking change.

## Proposed Candidates 
**MI23**
- [690 - Maintenance Iteration 23 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690) 
  - See this [comment ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690#issuecomment-2852796671) for details on documentation changes to CX standards and cross references within the Standards.

**CX** 
- [684 - CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684)
  - An overview of new guidance on Collection and use consents for consent to hold data as a data holder in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684#issuecomment-2878530777) was provided, feedback welcomed.

- [691 - CX Guidelines - Expanding Amending BCDC CX Guidelines](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691) 
  - Please refer to the issue, no update provided 
  - No further discussion
 
- [693 - CX Guidelines - Historical date ranges for Authorisations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/693) 
  - Participants requested to post any queries about this change on the issue.

**Register**
- [679 - Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679) 
  - ACCC and DSB are seeking participant feedback on preferences: 
    - minimal change or
    - more comprehensive change suggested in the discussion thread and
    - whether it's beneficial to include product Ids 
  - If no feedback is provided the proposed solution could be Option 2, to make everything modifiable.  

- [665 - Review Register error code documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/665) 
  - Intention is to align register errors to be consistent with the standards.
  - Likely to be a staged change as the register team is unlikely to complete the work in this iteration and completion is more likely to align with the timing to introduction of Non Bank Lending.
  - ACCC welcomes comments from participants on their preferences and the impact of this change.

- [695 - Digicert Certificate Trust Chain Migration](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/695) 
  - New issue proposed as a candidate.
  - 1 October 2025 migration to DigiCertONE.
  - All participant will need to trust an additional Intermediate certificate in their systems. Old certificates will continue to function normally.
  - CDR participants would be required to support both old and new certificates.
  - One participant raised a concern regarding the lead time for the change and asked if the date could be moved.
  - From one participant's perspective the complexity lies in supporting both certificates 
    - **ACTION:** ACCC 
      - Will prepare comms to send to all participants to make them aware of the issue
      - Is considering the request to move the date.

**NFR**
- [660 - Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) 
  - DSB proposed two solutions in this [comment ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660#issuecomment-2878568197) to cover two different aspects of the problem space for discussion
    - Change A proposes including planned and unplanned outages in NFR availability
    - Change B proposes additional ENUM values in technical outage messages.
  - Concerns were raised about Change A; no discernible benefit to DH notifying of partial outages, easier report full outage
  - DSB concerned about significant impacts to ADRs business based on duration and frequency of outages during business hours
  - One participate reported a recent outage during business hours was caused by ACCC not being able to coordinate a change outside of business hours 
  - ADRs report nightly outages for one DH where their CDR solution isn't available during batch runs
  - Suggestion to change 'should' to 'MUST' in Planned outages requirements in the [Availability Requirements](https://consumerdatastandardsaustralia.github.io/standards/#availability-requirements) section.
  - Concern that screen scraping solutions have better availability than CDR
  - Participants report complexity in managing outages at product level
  - Intention is to encourage partial outages and communicate what is still functioning with priority on enabling consent to continue operating wherever possible.
    - Individual and Non Individual consents may be impacted differently and need to be considered
  - DSB would like participants to consider unintended consequences of this change so they can be avoided and to consider incentives to change behaviour. 

**Energy**
- [686 - Superfluous timeZone property for EnergyPlanTariffPeriod schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/686) 
  - Proposed solution suggests removing what is essentially a duplicate time zone field, one at plan level and one at rates level.
    - **ACTION:** DEECA to review and comment.

**Banking**
- [687  - Bank account balance calculation time is indeterminate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/687) 
  - Skript acknowledges most DHs are providing data that's commensurate to internet banking channels, however the crux of the issue is there's no way in the current standards to successfully line up transaction and balance data. Suggestion is to change 'SHOULD' to 'MUST'. If there's another way to achieve that it would be useful to get that feedback. 
    - **ACTION:** DSB to provide a view on key use cases such as accounting, data quality considerations and propose a solution for further discussion.

- [688  - BankingBalancePurse currency field is optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/688) 
  - SISS support to make currency field mandatory.
    - **ACTION IN PROGRESS:** CBA agreed to check their multicurrency accounts to provide a view on impact to their implementation.

- [694 - Add a Card identifier to the Transaction endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694) 
  - SISS suggested limiting this change to credit cards because they're the accounts that are most likely to have multiple card holders, although there is value in having this detail for other accounts where applicable.
    - **ACTION IN PROGRESS:** CBA and ANZ agreed to investigate their systems to advise what might be possible.

- [173 - Behaviour where posted transactions only have an associated date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/173)
  - Skript analysis indicates a majority of Data Holders and doing the right thing in regards to data quality, however some DHs don't store a time value against their transactions.
  - Suggested [guidance article](https://cdr-support.zendesk.com/hc/en-us/articles/360004125316-Data-formats-schemas#DateTimeString) could be improved 
  - Time zone value is used to manipulate data obtained from DHs across different time zones to align transactions to the time zone of the client.
  - If time is not stored it is hard coded which causes some transactions to appear as if they occurred in the future 
  - Proposed solution is to remove time from transaction data and rely on date alone or to update guidance to assist in the resolution of a ticket that's been open with one DH for more than a year. ADRs are compensating for the absence of standardisation of time across all DHs.
  - DSB observation on this discussion is that ADRs require workarounds, however with a relatively minor change would mean new ADRs coming into the ecosystem wouldn't have to apply the same workarounds to deal with the same challenges and raise the same requests and issues. They can adopt the Standards and they should work. Therefore, minor documentation fixes or guidance updates should really help the ecosystem going forward, particularly with Non-Bank Lending on the horizon.
    - **ACTION:** SISS and Skript to email contact@dsb.gov.au with details of DHs that will likely be impacted by guidance changes.


## Issue to be closed
**Energy**

- [680 - Jurisdiction Code of ISO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/680) 
  - CDR agencies have discussed this issue and take the view that while keen to enable voluntary data sharing the prerequisite  is the consumer must be eligible to participate in CDR. Consumers in this scenario are not eligible as they're not part of the National Electricity Rules of Market. As a result this change will not be adopted and the issue will be closed.

## Any other business
None