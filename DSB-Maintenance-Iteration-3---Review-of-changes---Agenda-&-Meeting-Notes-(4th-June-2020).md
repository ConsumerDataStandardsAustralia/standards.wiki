## DSB Maintenance Iteration 3 - Review of changes and status update - Agenda & Meeting Notes (2020-06-04)

**Date and time:** 04/06/2020, 2pm - 3pm AEST
**Location:** WebEx
* [https://csiro.webex.com/csiro/j.php?MTID=m42eb4e5db9f2b31ac97dda244915fecd](https://csiro.webex.com/csiro/j.php?MTID=m42eb4e5db9f2b31ac97dda244915fecd)
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 786 481 756
* Quick Dial: +61262464433,786481756%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

# Agenda
Please note this meeting provides an update on the work done for Maintenance Iteration 3 represented by [Decision Proposal 3](https://github.com/ConsumerDataStandardsAustralia/standards/issues/108).

* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Release 1.3.1](#release-1.3.1)
* [Review of Open Change Requests](#change-requests): walkthrough of change requests
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
* Allow time for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
* None

## Release 1.3.1
Release 1.3.1 was published 25th May 2020.
https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.3.1.html

## Decision Proposals
The list of decision proposals created in iteration 3:
DP # | Issue | 
:-- | :-- | 
#119 | [Decision Proposal 119 - Enhanced Error Handling Payload Conventions](https://github.com/ConsumerDataStandardsAustralia/standards/issues/119) | 
#120 | [Decision Proposal 120 - CDR Error Codes for Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/120) | 
#121 | [Decision Proposal 121 - Application of existing HTTP Error Response Codes to Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/121) | 
#122 | [Decision Proposal 122 - Extension of Supported HTTP Response Codes for Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/122) | 
#127 | [Decision Proposal 122 - Consumer Experience for Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/127) | 

## Change Requests
### Proposed recommendations
The list of change requests considered in iteration 3:
Issue # | Issue | Proposed decision |
:-- | :-- | :-- |
| #169<br/>**Urgent** | [Align how audience is set for 'Data Recipients calling Data Holders’](https://github.com/ConsumerDataStandardsAustralia/standards/issues/169) | <p><b>Proposed:</b></p><p>Update:</p><blockquote>The URL of the end point being invoked.</blockquote><p>To: </p><blockquote>The Token Endpoint URL.</blockquote> |
| #168 | [New Product Fee Type - CALCULATED (to address issue #161)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/168) | Introduction of a ``ProductFee.feeType = 'VARIABLE'`` with the ``amount``, ``balanceRate``, ``transactionRate`` and ``accruedRate`` properties becoming optional. The ``additionalInfo`` and ``additionalInfoUri`` should be used to describe the at-cost fee |
| #227<br/>**Urgent** | [Urgent documentation change required: content of ID Token](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/227) | What claims are required for the Authorisation endpoint vs Token endpoint |
| #228<br/>**Urgent** | [Alignment with OIDC on auth_time](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/228) | Should ``auth_time`` be required in ID Token **and** UserInfo |
| #229<br/>**Urgent** | [Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) | Incorporating NPP schema updates X2P1.01 -> X2P1.02 & X2P1.03 |

### Carried over to next iteration
Issue # | Issue | Proposed decision |
:-- | :-- | :-- |
| #10 | [Tiered fees in Product Reference data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/10) | Pending agreement on outcome for #168 |

# Notes
* TBA

**Other business**
TBA

## Next Steps
TBA