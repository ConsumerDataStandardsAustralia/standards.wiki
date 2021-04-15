## DSB Maintenance Iteration 6 - Agenda & Meeting Notes (2021-04-15)

**Date and time:** 15/04/2021, 2pm - 3pm AEST  
**Location:** WebEx  
**Dial-in details:**  
* https://csiro.webex.com/csiro/j.php?MTID=mb6275e281ee11c0a310b1accec9aee37 
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 165 089 2474  
* Quick Dial: +61262464433,1650892474%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 161](https://github.com/ConsumerDataStandardsAustralia/standards/issues/161)

# Agenda
* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Future Plan](#future-plan): Review of Q1 and new changes
* [Open Decision Proposals](#open-decision-proposals): key consultation dates
* Finalising the iteration scope
    * Iteration candidates that were not addressed
    * Iterations candidates ready for release and a summary of future dated obligations  
* Review DP154/155/156 Enhanced Error Handling feedback and changes to be made

* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This week is the final call of the 6th maintenance iteration. The purpose of the meeting is to review the final change candidates and future dated obligations.

Further to this, the meeting will discuss the changes to be made for the Enhanced Error Handling decision proposals.

* Allow 5 min for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
- [ ] ACCC/DSB to clarify when the CDR Register will be updated to support the alternative methods of client authentication presented in Issue #360
- [x] DSB to publish the PDF on error handling feedback - this will be responded to against the DP issue #s and request for feedback open for a short consultation<br/><i>This has been provided inline to each of the DPs with feedback open until Wednesday next week</i>
- [x] DSB to check correctness of changes to address #345. There may be additional changes to handle Rejection and Invocation metrics to make this clearer (e.g. should a '0' value always be responded on TPS for high priority if no high priority calls were made in the response period)<br/><i>This has been confirmed to be correct. Additional changes have been acted upon and are available for review in the staging branch</i>


## Open Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
165 | **16/04/2021** | [Decision Proposal 165 - Brand aware metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/165) |
168 | No closing date | [Decision Proposal 168 - Separate Consents / Authorisation Withdrawal](https://github.com/ConsumerDataStandardsAustralia/standards/issues/168) |
162 | No closing date | [Decision Proposal 162 - CX Standards / Joint Accounts / Authorisation Flow](https://github.com/ConsumerDataStandardsAustralia/standards/issues/162) |
160 | No closing date | [Decision Proposal 160 - CX Standards / Non-individual Consumers / Business Partnerships / Secondary users](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |

### Recently closed
| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
169 | Closed | [Noting Paper - White Label Conventions](https://github.com/ConsumerDataStandardsAustralia/standards/issues/169) |
164 | Closed | [Decision Proposal 164 - Endpoint Metrics](https://github.com/ConsumerDataStandardsAustralia/standards/issues/164) |
156 | Closed | [Decision Proposal 156 - Enhanced Error Handling: Custom Error Code Discovery Service](https://github.com/ConsumerDataStandardsAustralia/standards/issues/156) |
155 | Closed | [Decision Proposal 155 - Enhanced Error Handling: Error Code Catalogue](https://github.com/ConsumerDataStandardsAustralia/standards/issues/155) |
154 | Closed | [Decision Proposal 154 - Enhanced Error Handling: Error Code Payload Structure and Transition Arrangements](https://github.com/ConsumerDataStandardsAustralia/standards/issues/154) |
153 | Closed | [Decision Proposal 153 - Technical Standards Changes to Accommodate V2 Rules](https://github.com/ConsumerDataStandardsAustralia/standards/issues/153) |
158 | Closed | [Decision Proposal 158 - Participant capability discovery](https://github.com/ConsumerDataStandardsAustralia/standards/issues/158) |

## Future Plan

Review of Q1 and new changes:
https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Changes for review

### #360 - Client Authentication improvements for Admin API

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/360 

**Summary:** Data Holders may optionally support client registration of the CDR Register and private_key_jwt client authentication  
**Change impact:** Non-breaking  
**Future dated obligation:** Data Holders may implement from July 1st  

### #368 - Define deprecation date for PRD v2

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/368

**Summary:** Defines the date with which v2 of the PRD endpoints can be retired by DHs. This will be added into the Future Dated Obligations section of the data standards.  
**Change impact:** Non-breaking  
**Future dated obligation:** If v2 is supported, Data Holders may retire the endpoint version from May 31st 2021.

### #372 - Define deprecation date for Get Metrics v1 

**Summary:** Defines the date with which v1 of the Get Metrics endpoint can be retired by DHs. This will be added into the Future Dated Obligations section of the data standards.  
**Change impact:** Non-breaking  
**Future dated obligation:** If v1 is supported, Data Holders may retire the endpoint version from October 31st 2021.

### #345 - Review property requirements in Get Metrics schemas

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/345

**Summary:** Documentation fixes to correctly treat all top-level metrics payload entities as mandatory (were conditional) whilst current/previous day metrics remain optional. Previously they were incorrectly labelled conditional but there was no condition under which they were optional to implement  
**Change impact:** Non-breaking  
**Future dated obligation:** Not applicable.  

### #369 - Remove historical audience claim requirements for Data Recipients calling Data Holders defined in the Client Authentication section

https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/369

**Summary:** Removes legacy documentation that supported pre/post Feb 2021 obligations. Now that February 2021 has passed only the post Feb 2021 text is required.
**Change impact:** Non-breaking  
**Future dated obligation:** Not applicable.  

### DP154/155/156 Enhanced Error Handling Feedback
Review feedback from the community and the summary of changes to be made

* https://github.com/ConsumerDataStandardsAustralia/standards/issues/154  
* https://github.com/ConsumerDataStandardsAustralia/standards/issues/155  
* https://github.com/ConsumerDataStandardsAustralia/standards/issues/156

## Release plan
A number of changes are approved or close to approval. The following release plan provides an upcoming view of the changes to be released:

* v1.8.0 will be released the mid April. Incorporates the DP144 changes only.
* v1.9.0 will be released with the Iteration 6 changes. Targeting late April.
* v1.10.0 will be released with Enhanced Error Handling changes pending final community feedback and Data Standards Chair approval. Targetting early May.
* Beyond v1.10.0: Priority changes for release will include enhanced NPP service overlay support and any changes to address the v2 rules changes. Targeting end of May / early June subject to consultation.
 

## Any other business
Address any other business arising from the community


***
<br/><br/><br/>


# Meeting Minutes
## Notes

## Other business

## Next Steps
