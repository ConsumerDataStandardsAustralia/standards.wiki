## DSB Maintenance Iteration 3 - Kickoff & Backlog Grooming - Agenda & Meeting Notes (2020-04-09)

**Date and time:** 09/04/2020, 2pm - 3pm AEST
**Location:** WebEx
* [https://csiro.webex.com/csiro/j.php?MTID=mc8d05a7751925374edd395e45e81b723](https://csiro.webex.com/csiro/j.php?MTID=mc8d05a7751925374edd395e45e81b723)
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 780 996 986
* Quick Dial: +61262464433,786191844%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Summary of Iteration 2](#iteration-2-summary): what was achieved, timeline and key information
* [Review of Open Change Requests](#change-requests): feedback and prioritisation of open issues and DPs
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
* Carry over [CR #79](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/79) into Maintenance Iteration 3

## Iteration 2 Summary
Iteration 2 was approved by the DSB chair on Mon 30/03/2020 and concluded on 03/04/2020.  
Iteration 2 forms the scope of Standards release v1.3.0 along with concurrent consent and some CX changes.  
The purpose of the iteration was providing clarity for non-majors for product reference data prior to non-major PRD obligations in July 2020.

In total there were:
* 13 change requests
* 7 resulted in changes being adopted
* 5 resulted in no change
* 1 resulted in no decision with the requested to be carried over into Iteration 3


### Decisions
The list of change requests addressed in iteration 2:

Issue # | Issue | Endorsed decision |
-- | -- | -- |
#30 | [APCA Number is specified as String but is a Number](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/30) | No change |
#48 | [Inclusion of repaymentType in the Product detail API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/48) | Change recommended |
#55 | [Specify the type of sharing_duration claim as a number in the normative standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/55) | Change recommended |
#58 | [Further specify ID Token encryption algorithms](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/58) | Change recommended |
#64 | [Support URI Encoded Images in Payloads](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/64) | No change | 
#65 | [V1.1.0: RateString bounding](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/65) | No change | 
#66 | [V1.1.0: lastWeekDay change is a new version](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/66) | No change | 
#79 | [New constraint type for product detailed and account detailed endpoints](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/79) | No decision |
#86 | [BankingTermDepositAccount maturityInstructions described as String when Enum](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/86) | No change |
#102 | [Missing x-cds-client-headers in Get Transactions For Account definition](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/102) | Change recommended |
#103 | [Remove ProductRateTier.subTier object used in Get Product Detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/103) | Change recommended |
#107 | [Add additionalInfo and additionalUri properties to ProductRateTier](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/107) | Change recommended |
#137 | [x-fapi-interaction-id usage](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/137) | Change recommended |

## Change Requests
1. Review of feedback and themes to-date
2. Define the primary purpose of this iteration.
3. Review list of change requests and discuss prioritisation

**Current feedback and themes**
* At the request of the original poster, [CR #79](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/79) has been carried over into Maintenance Iteration 3.
* URI Encoded images - [request to provide additional clarity](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/64)
* Enhanced Error Handling. Refer to [consultation Decision proposal](https://github.com/ConsumerDataStandardsAustralia/standards/issues/68), and issues [here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/118), [here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/164) and [here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/174).
* Consent Model and technical roadmap.
* Product Data v3: creation of Decision Proposal for [tiered fees](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/10).
* Handling [at-cost fees](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/168).

**Purpose statement**  
_To be defined with the maintenance iteration participants._

**List of change requests**  
The [list of change requests](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-asc+-label%3A%22In+Backlog%22+label%3A%22change+request%22+) for consideration in this iteration can be found [here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-asc+-label%3A%22In+Backlog%22+label%3A%22change+request%22+).

# Notes
* The items under consideration in the agenda were supported
* Participants requested prioritisation of Error Handling
* Participants reiterated support for at-cost fees [CR #168: New Product Fee Type - CALCULATED (to address issue #161)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/177)
* Request was made to consider issues [CR #177: Negative Available Balance in Get Balances response](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/177) and [CR #176: Update Query Parameter Transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/176)

**Other business**
* None

## Next Steps
* Feedback on change request prioritisation remains open until COB 16/04/2020.