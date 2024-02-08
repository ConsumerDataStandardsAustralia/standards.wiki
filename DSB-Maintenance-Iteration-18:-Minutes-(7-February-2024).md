# Meeting Minutes

Meeting agenda for this call is available here: [Agenda](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-18:-Agenda-(7-February-2024))

## Release Plan
* v1.29.0 was published on 21 December which incorporated the outcome MI17, see [Change Log](https://consumerdatastandardsaustralia.github.io/standards/#change-log) for full details.
* There is a known issue with v1.29.0 where the [incorrect version for Energy Billing APIs was published](https://consumerdatastandardsaustralia.github.io/standards/#known-issues:~:text=Incorrect%20version%20of%20Energy%20Billing%20APIs).  This will be resolved at the earliest convenience.
* The outcome of MI18 will likely be published in v1.30.0

## Maintenance Iteration Process Review
- Attendees were invited to participate in a proccess to provide feedback into the process improvement for the maintenance iteration. 
- The raw input and synthesised feedback are available here: https://miro.com/app/board/uXjVNzxv1Pk=/
- Feedback was synthesised and several themes were identified:
  - Consider improvements the communication of changes adopted for Maintenance Iterations
  - Consider improvements to the process by which changes become binding obligations 
    - Avoid obligations for changes that coincide with any major go-live dates for industry
    - Consider grace periods and drafts of standards that aren't immediately enforceable
    - Consider having a minimum lead time for changes to come into effect even if they are non-breaking changes
  - Consider establishing separate domain-aligned maintenance iterations (feedback indicated a lack of banking changes and lots of energy changes in 2023 led to lack of engagement from the banking sector)


## Maintenance Iteration 18 Backlog Grooming - Selecting Iteration Candidates
The DSB started with a list of iterations candidates carried over from MI 17 as well as initial candidates considered a priority. These issues were discussed. The outcome was that several issues were removed from the candidates list for this iteration. Participants also raised additional candidates that were discussed and they have been included for consideration as candidates for this MI.

**Iteration Candidates**

Domain | # | Issue | Discussion 
| - | - | - | - | 
| MI 18 | 629 | [Maintenance Iteration 18 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/629) | Agreed to include as an MI candidate  | 
| CX | 468 | [Secondary user approvals withdrawal standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/468) | Agreed to include as an MI candidate | 
| CX | 577 | [Withdrawal of a SUI by an Account Holder leaving an "Empty" Authorisation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/557) | Agreed to include as an MI candidate | 
| Security | 628 | [Addition of a DH-side endpoint for querying the status of a consent establishment flow](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/628) | Agreed to include in the MI candidates. Important that abandonment lifecycle aligns to NFR metrics changes| 
| Admin | 602 | [NFR: Secondary Data Holder unable to determine Customer Present](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/602) | Agreed to include as an MI candidate | 
| Admin | 603 | [NFR: Policing of Data Recipient Low Velocity Data Sets Thresholds](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/627) | Agreed to include as an MI candidate | 
| Admin | 626 | [AuthorisationMetricsV2 abandonmentsByStage property descriptions and CDS Guide](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/626) | Agreed to include as an MI candidate | 
| Energy | 624 | [Improved structure for Solar Time Varying Tariffs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/624) | Agreed to include as an MI candidate | 
| Energy | 625 | [Additional field to support Step Tariff calculations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/625) | Agreed to include as an MI candidate | 
| Energy | 623 | [Add new pricing models to EnergyPlanContractV2](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/623) | Agreed to include as an MI candidate | 
| Energy | 627 | [EnergyPlanTariffPeriod - Change to daily supply charge](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/627) | Agreed to include as an MI candidate | 

**Candidates Moved To The Backlog**
This list of iteration candidates have been moved to the backlog based on community discussion

[**Issue 630 - Commercial Credit Card Structure under Get Account Details call**](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/630)

* Given outstanding DP306 and DP338 along with NBL changes it was considered that this candidate will not be consulted on in this maintenance iteration.

[**Issue 615 - Plan Obligation Milestones for 2025**](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/615)

* Given the lack of clarity of industry go-live dates for NBL, it was decided that obligation windows that avoid clashing with significant go-live dates could not be consulted on effectively. As a result, it was agreed that this candidate would be put into the backlog until such time that NBL dates are known.

## Other business
None

## Next Steps
- Call for iteration candidates over the next two weeks.
