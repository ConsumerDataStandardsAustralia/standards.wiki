## Meeting Notes

- Meeting 4 of MI23 focused on proposed solutions for the candidates that can be resolved by 25 June.

## Requirements Analysis

**Energy**

- [662 - Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/662) 
  - No update; still waiting on Policy advice which is anticipated to take some time.
  - Alternate solutions welcomed.
  - This issue will be considered in Requirements Analysis for the remainder of this MI and if no policy advice or alternate solutions are available it will be moved to the backlog when the MI concludes.

**Banking**

- TBA - Potential new issue relating to banking issues included, but deferred in Decision 338. 
    - **ACTION:** DSB to review issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) to determine the best way to proceed.

- [692 - ISO 8601 - Home Loan Repayments](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/692) 
  - More information requested from issue author.
 
- [697 - Commercial Credit Card Structure under Get Account Details](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/697)
  - No progress.
    - **ACTION:** NAB to review feedback on the issue and the [discussion summary from the last meeting](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-23:-Meeting-Notes-(28-May-2025)#:~:text=This%20issue%20relates,not%20retail%20accounts.) to propose a way forward.

## MI23 Candidates

**MI23** 

- [690 - Maintenance Iteration 23 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690) 
  - CBA agrees with the proposed change in this [comment ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690#issuecomment-2903667076) and will post on the issue to confirm.
    - **ACTION:** DSB to consider the descriptions discussed for Energy amount strings in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/690#issuecomment-2923967580) to confirm the documentation change is non breaking.

**CX**

- [684 - CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684) 
  - No update since the last call.
  - Draft guidance has been posted and there is more to come.
    - **ACTION:** Community views on draft guidance is welcome.

- [691- CX Guidelines - Expanding Amending BCDC CX Guidelines](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691)
  - A summary of last meetings discussion and a proposed approach has been posted in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691#issuecomment-2938009495).
  - Draft guidance, retaining existing amending detached BCDC and adding a variant for amending a bundled BCDC, has been posted in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/691#issuecomment-2961143907).
    - **ACTION:** Community views on draft guidance is welcome.
 
- [693 - CX Guidelines - Historical date ranges for Authorisations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/693) 
  - The DSB is currently seeking input from other CDR agencies on whether the statement made by Data Holders in the authorisation and amending authorisation flows about the historic date range needs to be specific to the consumer, or whether a generic statement can be used. We will come back to the community once confirmed.
  - Participants revisited the detail in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/693#issuecomment-2914510119) for further clarification.
  - The DSB is finalising draft CX Guidelines and will put this forward for community consideration as soon as possible.

**Register**

- [679 - Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679)
  - An overview of the proposed approach described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679#issuecomment-2939469300) was provided.
  - It was suggested that Data Holders could make details of supported SSA versions available via OIDD; this would require additional change. Proposal is for the new version to be available based on an FDO where the rectification schedule could be used if the FDO couldn't be met, although automated discovery may be preferred.
  - Use of the Metadata Update endpoint was discussed in relation to ADR metadata; either decommissioning it or implementing it to remove the need for Data Holders to poll every 5 minutes. ACCC believes 5 minute polling is scalable for the time being although acknowledges further thought is needed.
  - It was suggested that consideration of a discovery endpoint for a data holder instead of using the OIDD could be useful. In addition to the SSA version it could solve other problems such as PRD endpoints, policy uris etc which would leave the register to be a trust broker rather than a business register. The DSB has consulted on this [previously](https://github.com/ConsumerDataStandardsAustralia/standards/issues/158) however it was primarily in support of Action Initiation and wasn't progressed.
  - One concern with making broader change could mean the benefits of the original change may be delayed, meaning the operational issues could be experienced for longer.
    - When this occurs Data Holders with the constraint have suggested deleting client IDs so DCR can be repeated with updated information, however this is not ideal for established ADRs due to the impact on consents.
  - **ACTION:** DSB to note the alternative suggestion of a discovery endpoint to signal DH readiness. Done, see this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679#issuecomment-2961260277).

- [665 - Review Register error code documentation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/665) 
  - This change relates to better specificity of errors, e.g. instead of getting a 404 a 400 error will be sent. This means it will be a breaking change, however it wont affect successful responses.
  - New participants joining the CDR are more likely be affected
  - Understanding the differences on what errors will be expected once the change occurs would be helpful.
    - **ACTION:** ACCC to provide detail on which codes will change to confirm impact. This may support a non-breaking change.
    - **ACTION:** ACCC to advise anticipated release of endpoints with updated error codes, and the subsequent deprecation of the current versions. 

- [695 - Digicert Certificate Trust Chain Migration](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/695) 

  - Communications from ACCC to be sent shortly which will make clear how transition will work; for more information contact cdrtechnicaloperations@accc.gov.au
  - Some participants noted they rely on certificate information in the Standards.
  - DSB suggested an informative reference link could direct participants to certificate information hosted by the ACCC, or alternatively update standards in the [Certificate Management section](https://consumerdatastandardsaustralia.github.io/standards/index.html#certificate-management). This is to ensure ongoing ease of discovery.
  - ACCC advised there will not be a CTS test plan available for participants to test that both trust chains work at the same time.
    - **ACTION:** ACCC to post an update on the issue to confirm the date is fixed as notified in the last meeting.
    - **ACTION:** ACCC to provide views on updating content in the [Certificate Management](https://consumerdatastandardsaustralia.github.io/standards/index.html#certificate-management) section of the standards.

**NFR**

- [660 - Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) 
  - There has been no progress although a summary of the [proposal](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660#issuecomment-2878568197) and [discussion in the last meeting](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-23:-Meeting-Notes-(28-May-2025)#:~:text=660%20%2D%20Revise%20the%20Availability%20Requirements%20NFRs) was provided.
  - Likely outcome will be to limit the change from 'SHOULD' to 'MUST' in the availability requirements and not proceed with the proposed second availability tier.
    - **ACTION:** DSB to a propose a solution for discussion on 25 June.

**Energy**

- [686 - Superfluous timeZone property for EnergyPlanTariffPeriod schema](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/686) 
  - This change is limited to an update on the descriptions for the two timeZone fields.
    - **ACTION:** Input from Energy Data Holders, AER and DECCA required to determine whether the change will have a material impact.

**Banking**
 
- [687 - Bank account balance calculation time is indeterminate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/687) 
  - This issue proposes adding a new field to convey the time the balance was calculated and is related to issue 656.
  - Two participants suggested making the new field optional would be suitable given a majority of Data Holders calculate balances in real time. However other participants are concerned if the field is optional Data Holders can ignore the field effectively negating the change by inferring the balance has been calculated in real time. 
  - In circumstances where the field is ignored, much the same way the current problem is ignored, ADRs will need to continue raising issues in ACCCs Service Management Portal in the hope DHs will comply with the standards.
  - DSB suggested that automated data validation should be preferable to requiring manual analysis to identify inconsistent data disclosures. 
  - One participant suggested there is value in this issue, however, given the related issue 656 is in the Consultation Draft for MI22 it would be better to wait for an outcome on the Chairs decision before making further changes. The deadline for feedback on MI 22 Consultation Draft is 3 July.
    - **ACTION:** DSB to move issue to Requirements Analysis to continue discussion in MI24.

- [688 - BankingBalancePurse currency field is optional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/688) 
  - A proposal has been made to resolve this issue, described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/688#issuecomment-2908914178).
  - DSB is anticipating this is a non-breaking change because the information is already expected to be provided.
    - **ACTION:** Participants to provide feedback to confirm the change is non-breaking.

- [694 - Add a Card identifier to the Transaction endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694) 
  - A proposal has been made to resolve this issue, described in this [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/694#issuecomment-2914805050).
  - Further discussion on the description of the new field is required.
  - Priority for this change is corporate credit cards as opposed to retail accounts.
    - **ACTION:** Participants to comment on field description.
 
- [173 - Behaviour where posted transactions only have an associated date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/173) 
  - Data Holder details have been provided by Skript, assumed to be the same for SISS.  
    - **ACTION:** DSB to discuss behaviour with identified participants.
  - DSB is also looking for feedback on this proposal:
    - expectation of three fields and sequence of them; and
    - consideration of transaction time.
  - One participant confirmed the guidance meets their expectation in terms of being able to show time of transaction in relation to the time zone of the client.
  - Clarification sought on statement date, for CBA it is the execution date not the posted date.  This experience differs across Data Holders.

**Documentation** 

- [668 - Review References detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/668)
  - While the proposal appears innocuous concerns were raised with unintended consequences of changes to how upstream standards are referenced. 
  - Clarification provided on nature of the changes, e.g. http to https anticipated to correct reference, DSB is not signalling a change to upstream standards as a result of these changes.
    - **ACTION:** Participants to check proposed updates and raise any concerns.

## Any other business

DSB queried whether there are too many reminders coming from the Maintenance Iteration calendar event. While there are differences in the reminders that participants are seeing there is no need to make any changes to the event settings.