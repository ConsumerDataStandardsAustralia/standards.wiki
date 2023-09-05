## Meeting Details
- **Date and time: 6/09/2023, 2:00pm – 4:00pm AEST**
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_M2RhMDE3N2MtMDczMS00NjY2LWFlMjktYTZlZmQyMzVmOTRj%40thread.v2/0?context=%7b%22Tid%22%3a%22214f1646-2021-47cc-8397-e3d3a7ba7d9d%22%2c%22Oid%22%3a%2257cd8c59-9b50-4670-bc85-25281a11ec8d%22%7d)
- **Dial-in details:**
  - Meeting ID: 477 437 866 801 
  - Passcode: cJ5evt  
  - Dial In Number: +61 2 9161 1229
  - Phone Conference ID: 856 119 656#   
- **Chair:** Nils Berge, DSB
- **MI Solution Architect:** Brian Kirkpatrick, DSB
- **Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)
- **Maintenance issues:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues)
- **Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)
- **Maintenance Iteration Decision Proposal:** Consultation on [Decision Proposal 313 - Maintenance Iteration 16](https://github.com/ConsumerDataStandardsAustralia/standards/issues/313)
- **Maintenance Iteration meeting Plan and Minutes:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-16-Agenda-&-Minutes)

## Housekeeping
### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past and present and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

# Agenda
- Introductions
- Release plan
- Open Consultations
- Future Work Plan
- Maintenance Iteration 16 candidates
- Additional Issues for discussion
- Any other business

## Introductions
The purpose of this meeting is to:
- Present proposals for each candidate that can be resolved in this Maintenance Iteration and agree on candidates that need to be deferred.

## Release plan
* Current version of the standards is 1.25.0.
* Publishing v 1.26.0, anticipated to arise from DP 313 for MI 16, will be delayed until later in September to align with ACCCs planned deprecation of a range of Register APIs where x-v headers will become mandatory for SSAs.

## Open consultations
There are a large number of consultations open for community feedback, we encourage you to review this list in detail and contribute to all consultations that apply to you: See [issues open for feedback](https://github.com/ConsumerDataStandardsAustralia/standards/labels/Status%3A%20Open%20For%20Feedback).

## Future Work Plan
Review of July-September Quarter and new changes: See [DSB Future Work Plan Project board](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/23).

## Maintenance Iteration 16 Candidates 
The following issues have been identified as candidates.
**Note:** Actions are indicated with a ⚡ and will be included in the discussion for the relevant issue.

Domain | # | Issue | Status 
| - | - | - | - | 
MI 16 | 599 | [Maintenance Iteration 16 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/599) | Non-breaking documentation fixes | 
Banking | 229 | [Service field in the Get Transaction Details API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/229) | Breaking Change <br> Will be addressed in [Decision Proposal 324 - PLACEHOLDER Holistic uplift for NPP data sharing](https://github.com/ConsumerDataStandardsAustralia/standards/issues/324) |
Banking | 593 | [Interest paid at maturity guidance for applicationFrequency in BankingProductDepositRate](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/593) | Breaking change: Update to description, consider with DP306 <br> Comments from participants in support of this approach anticipated|
Banking | 595 | [Use of additionalValue field in Product Eligibility Types](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/595) | Breaking change. Change staged, consider new version of API with DP 306|
Banking | 596 | [Add Swift BIC Code to Get Payees and Get Scheduled Payments API ](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/596) |Issue has been closed|
Common | 376 | [Include FAX as CommonPhoneNumber purpose](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/376) | Removed from MI16 |
Schema | 469 | [Add isQueryParamUnsupported to MetaPaginated for schema validation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/469) | Non-breaking change |
Errors | 412 | [Proposal to change specific error codes from MUSTs to SHOULDs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/412) | Advice from ACCC required⚡ |
NFR | 605 | [Metrics: Performance threshold including SDH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/605) | Clarification only. Non-breaking change|
NFR | 602 | [NFR: Secondary Data Holder unable to determine Customer Present](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/602) | AEMO has provided business rules, see [comment](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/602#issuecomment-1681578944). <br/>This CR was discussed in [NFR Workshops](https://github.com/ConsumerDataStandardsAustralia/standards/issues/323#issuecomment-1663213463) ⚡|
NFR | 603 | [NFR: Policing of Data Recipient Low Velocity Data Sets Thresholds](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/603) | This CR was discussed in [NFR Workshops](https://github.com/ConsumerDataStandardsAustralia/standards/issues/323#issuecomment-1663213463) ⚡ |
NFR | 604 | [NFR: Arrangements with large numbers (500+) of accounts](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/604)| Consider reducing # of account to facilitate short term relief. <br/>This CR was discussed in [NFR Workshops](https://github.com/ConsumerDataStandardsAustralia/standards/issues/323#issuecomment-1663213463) ⚡|
 
## Additional Issues for discussion

* A participant has raised implementation concerns with regard to [Issue #587- EnergyBillingDemandTransaction - Measure Unit](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/587) :bangbang: remove if not needed, Hemang to confirm :bangbang:

* Treasury's current consultation, [Consumer Data Right rules – expansion to the non-bank lending sector](https://treasury.gov.au/consultation/c2023-434434-expansion), includes changes to Energy Sector rules which impact the way in which the standards are currently interpreted for PRD.  The DSB has raised a change request to mitigate the risk of imposing immediate obligations allowing time for the community to be consulted on the way in which the change can be best adopted in the future.  Refer to [Issue #611 - Clarification of Energy PRD Obligations](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/611)


## Any other business
Participants are invited to raise topics related to the Consumer Data Standards that would benefit from the groups' consideration