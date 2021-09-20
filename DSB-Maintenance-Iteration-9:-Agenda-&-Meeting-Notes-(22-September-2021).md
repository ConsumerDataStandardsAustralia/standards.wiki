## DSB Maintenance Iteration 9 - Agenda & Meeting Notes (2021-09-22)

**Date and time:** 22/09/2021, 2pm - 3.30pm AEST  
**Location:** WebEx  
**Dial-in details:**  
* https://treasuryau.webex.com/treasuryau/j.php?MTID=m6786d3cadd2da38bd3ae2bf7cca07212
* Dial In Number: +61 2 9338 2221 
* Dial In Access Code: 265 1917 2241
* Quick Dial: +61-2-9338-2221,,26519172241##

**Chair:** Mark Verstege, DSB; Ivan Hosgood ACCC  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 212](https://github.com/ConsumerDataStandardsAustralia/standards/issues/212)

# Agenda
* Wait 5 minutes for all participants to join. Kickoff at 2:05pm
* Outstanding Actions
* Release plan: schedule of forwards looking standards releases
* Open Decision Proposals: key consultation dates
* Iteration 9 change request candidates
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This week is the second call of the 9th maintenance iteration. The purpose of the meeting is to discuss options for iteration candidates adopted in the 9th maintenance iteration

* Allow 5 min for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions

* [x] DSB to extend the length of the iteration call to 90 mins (accomodate Register design issues)
* [ ] WBC to create a change request regarding ADR requirements to implement access token revocation
* [ ] ANZ to create a change request to better support cursors for returning large result sets. 
* [ ] StayOrGo to create CDR Register change request for a public API to expose non-sensitive Data Holder metadata to public (unauthenticated) clients

## Release plan

* v1.11.0 was published on June 30th 2021 incorporating CX standards changes and the approved change requests from the 7th maintenance iteration
* v1.11.1: In final stages. This release contains minor documentation errata
* v1.12.0+: There is no v1.12.0 currently planned. 

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
211 | Pending | [Decision Proposal 211 - Scope of Risk-based Authentication and Identity Proofing Framework, Threat and Attack Model](https://github.com/ConsumerDataStandardsAustralia/standards/issues/211)
210 | Pending | [Decision Proposal 210 - Transition to FAPI 2.0 Profile](https://github.com/ConsumerDataStandardsAustralia/standards/issues/210)
209 | Pending | [Decision Proposal 209 - Transition to FAPI 1.0 Advanced Profile](https://github.com/ConsumerDataStandardsAustralia/standards/issues/209)
208 | Closed | [Decision Proposal 208 - Binding NFRs](https://github.com/ConsumerDataStandardsAustralia/standards/issues/208)
206 | Closed | [Decision Proposal 206 - Register Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/206)
203 | No closing date | [Normative Standards Review (2021)](https://github.com/ConsumerDataStandardsAustralia/standards/issues/203)
158 | Closed | [Decision Proposal 158 - Participant capability discovery](https://github.com/ConsumerDataStandardsAustralia/standards/issues/158) |

## Future Plan

Review of Q4 and new changes:
https://github.com/ConsumerDataStandardsAustralia/future-plan/projects/1

## Iteration 9 Change Requests
All open change requests can be found here: 

- [Standards Maintenance Issues](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22+sort%3Areactions-%2B1-desc).
- [CDR Register change requests](https://github.com/cdr-register/register/issues?q=is%3Aopen+is%3Aissue+label%3A%22change+request%22).

### Data Standards CRs:

**[Profile scope not aligned with CX standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/404)**

* Decision Proposal pending

**Issue 395: [Does DHs' PAR endpoint require enabling private key jwt client authentication in addition to request object validation?](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/395)**
* Proposed to close the issue without change. PAR required client authentication. CDS aligns to the upstream specification and does not intend to deviate.

**Issue 397: [Transaction Security Ciphers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/397)**
* Propose to reject the request to include additional ciphers not explicitly defined in FAPI
* Propose to change the data standards text for cipher support to simply reference section 8.5 of the FAPI Advanced Profile (Read/Write). 

> Cipher suites SHALL only be permitted in accordance with section 8.5 of [FAPI-RW].

This has previously been discussed in the [FAPI WG](https://bitbucket.org/openid/fapi/issues/216) with the reference to [BCP 195] and TLS 1.3 being considered. The change proposed above will improve upstream FAPI alignment.

**Issue 406: [Change Request to make 'scope' optional in the token end-point response in FAPI](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/406)**
* Community feedback indicates preference to retain current ID2 specification support. Change to 'scope' requirement to be introduced when FAPI 1.0 transition is agreed, not as cherry picked selective changes.

**Issue 150: [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150)**
* Limited community feedback. 
* WBC indicated that some of their loan accounts do not have an end date or repayment frequency, but the loan is still currently active. 
* Propose to support WBC's proposed change because there has not been significant feedback advising this is an impact to ADRs.
* Proposed guidance:
  * If the loan does not have any repayments remaining and it has been closed, Data Holders should omit the [BankingLoanAccount](https://consumerdatastandardsaustralia.github.io/standards/#schemabankingloanaccount) entity entirely
  * Otherwise, `repaymentFrequency`, `loanEndDate` and `nextInstallmentDate` are optional.
* What impacts are there to existing ADR implementations? Should a future dated obligation be defined to accomodate this?
* Proposed that this change does not change the version of the endpoints.

**Issue 396: [Define new Digital Wallet Payee Type to relevant schemas](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/396)**

* Proposal pending

**Issue 405: [Alternative mechanisms for OTP](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/405)**

* Macquarie Bank to present sequence diagram for decoupled OTP authentication

### CDR Register CRs:

**Issue 174: [Update Register APIs to search for and differentiate between archived entities](https://github.com/cdr-register/register/issues/174)**

* Proposal pending

**Issue 126: [Consider changing statement in Certificate Management about the use of ACCC CA issued certificates for ADR end points](https://github.com/cdr-register/register/issues/126)**

* Proposal pending

**Issue 123 [Consider identicons to allow DHs to provide multiple attributes to map to individual accreditations](https://github.com/cdr-register/register/issues/123)**

* Proposal pending


## Any other business
* Address any other business arising from the community

***
<br/><br/>

# Meeting Minutes
## Notes
- TBC

## Other business
- TBC

## Next Steps
- TBC
