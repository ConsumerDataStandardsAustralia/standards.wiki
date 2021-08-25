## DSB Maintenance Iteration 8 - Agenda & Meeting Notes (2021-08-25)

**Date and time:** 25/08/2021, 2pm - 3pm AEST  
**Location:** WebEx  
**Dial-in details:**  
* https://treasuryau.webex.com/treasuryau/j.php?MTID=md2844e32bbac294d42779fead7663f79
* Dial In Number: +61 2 9338 2221
* Dial In Access Code: 165 569 9964  
* Quick Dial: +61293382221,,1655699964%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 202](https://github.com/ConsumerDataStandardsAustralia/standards/issues/202)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* Release plan: schedule of forwards looking standards releases
* [Open Decision Proposals](#open-decision-proposals): key consultation dates
* Standards Release Process
* Iteration 8 Change Requests
* Normative standards review

* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This week is the fourth and final call of the 8th maintenance iteration. The purpose of the meeting is to review resolved change requests and finalise change scope.

* Allow 5 min for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions

* [ ] DSB to confirm designation of Digital Wallets
* [x] DSB to update Issue #240 with the outcome of discussions with the Treasury Rules team

## Release plan

* v1.11.0 was published on June 30th 2021 incorporating CX standards changes and the approved change requests from the 7th maintenance iteration
* v1.11.1: Planned for release this week (beginning 23/08/2021). This release contains minor documentation errata
* v1.12.0+: There is not v1.12.0 currently planned. 

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
207 | **Closed** | [Noting Paper 207 - Draft v3 Rules Analysis | Anticipated Data Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/207)
208 | 10/09/2021 | [Decision Proposal 208 - Binding NFRs](https://github.com/ConsumerDataStandardsAustralia/standards/issues/208)
206 | 10/09/2021 | [Decision Proposal 206 - Register Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/206)
203 | No closing date | [Normative Standards Review (2021)](https://github.com/ConsumerDataStandardsAustralia/standards/issues/203)
200 | No closing date | [Noting Paper 200 - Action Initiation Framework](https://github.com/ConsumerDataStandardsAustralia/standards/issues/200)
183 | Closed | [Decision Proposal 183 - Purpose Based Consents](https://github.com/ConsumerDataStandardsAustralia/standards/issues/183)
182 | Decision published | [Decision Proposal 182 - InfoSec Uplift for Write](https://github.com/ConsumerDataStandardsAustralia/standards/issues/182) |
158 | Closed | [Decision Proposal 158 - Participant capability discovery](https://github.com/ConsumerDataStandardsAustralia/standards/issues/158) |

## Future Plan

Review of Q3 and new changes:
https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Iteration 8 Change Requests
All open change requests can be found here: [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).

Open change requests:

#### Issue 396: Define new Digital Wallet Payee Type to relevant schemas
https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/396

#### 291 - Credit card loyalty program data: significant gaps and lack of structure
https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291

#### 292 - Credit card balance plans and payment hierarchy: inadequate information within the CDS
https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292

#### Change requests consulted
Issue No. | Issue Title | Current status |
:-- | :-- | :-- |
240 | ['SHOULD' for access token revocation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/240) | No change |
150 | [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150) | Limited feedback received, currently default to Option 4 |
394 | [Adding support for given names](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/394) | Documentation to be clarified. No change to standards |
373 | [Confusing use of the term 'base path'](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/373) | In staging |

## Normative Standards Review
* [FAPI 1.0 Part 1](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/reviews/2021-05/analysis/analysis-fapi-part1-20210614.md)
* [FAPI 1.0 Part 2](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/reviews/2021-05/analysis/analysis-fapi-part2-20210621.md)
* [PAR Draft 09](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/reviews/2021-05/analysis/analysis-par-20210704.md)

## Any other business
Address any other business arising from the community

***
<br/><br/><br/>


# Meeting Minutes
## Notes

- Discussed change requests where a decision had been made
- Limited supporting feedback provided to change request 150. 
- Change Request 394
  - Documentation will be updated to be clear DHs are permitted to return a single string value in the first_name field when they cannot separate into component given names

  
## Other business

- Access Token revocation
  - Discussed the InfoSec profile stating ADRs SHOULD revoke access tokens after collection of data and when deemed required in a security event identified by the ADR to minimise risk of malicious sharing of data
  - Westpac will create a change request

- Pagination support - the standards require changes to better support cursors for returning large result sets. 
  - ANZ will create a change request

- 'profile' scope - the InfoSec standards permit the authorisation of the profile scope that shares some customer data. There are no corresponding CX data language standards to support this for ADR consent and DH authorisation
  - Cuscal will create a change request

## Next Steps
