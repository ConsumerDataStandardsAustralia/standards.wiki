## DSB Maintenance Iteration 9 - Agenda & Meeting Notes (2021-12-01)

**Date and time:** 01/12/2021, 2pm - 3.30pm AEDT (1pm - 2.30pm AEST)  
**Location:** WebEx  
**Dial-in details:**  
* https://treasuryau.webex.com/treasuryau/j.php?MTID=m6786d3cadd2da38bd3ae2bf7cca07212
* Dial In Number: +61 2 9338 2221 
* Dial In Access Code: 265 1917 2241
* Quick Dial: +61-2-9338-2221,,26519172241##

**Chair:** Mark Verstege
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)  
**Decision Proposal:** This maintenance iteration is being consulted on under [Decision Proposal 212](https://github.com/ConsumerDataStandardsAustralia/standards/issues/212)

# Agenda
* Wait 5 minutes for all participants to join. Kickoff at 2:05pm (AEDT)
* Outstanding Actions
* Release plan: schedule of forwards looking standards releases
* Open Decision Proposals: key consultation dates
* Iteration 9 change request candidates
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
This week is the ninth and final call of the 9th maintenance iteration. The purpose of the meeting is to finalise changes arising from the 9th maintenance iteration and agree on future dated obligations for breaking changes.

* Allow 5 min for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions

* [ ] ANZ to create a change request to better support cursors for returning large result sets. 
* [ ] (Issue #292) [IN PROGRESS] DSB to propose strawman solution
* [ ] (Issue #291) [IN PROGRESS] DSB to propose strawman solution
* [ ] (Issue #418) DSB will consult on a long-term strategic solution to resolve this issue however a short-term solution needs to be embedded to supports ADRs and DHs during the transition
* [ ] (Issue #418) DSB to verify that the ACCC can or is providing an operational process to distribute ADR domain lists to DHs ahead of activation and DCR requests
* [ ] (Issue #426) [IN PROGRESS] DSB to discuss with ADRs whether any are currently allowing token reuse
* [ ] (Issue #428) [IN PROGRESS] DSB to discuss CTS support for audience claim value for DHs calling the ADR revocation endpoint
* [ ] (Issue #428) [IN PROGRESS] DSB to confirm that the ACCC is updating the CTS to test the proposed wording, not the current wording
* [ ] (Issue #433) [IN PROGRESS] DSB to continue discussions with the ACCC on the CTS changes and provide a response back to the community

## Release plan

* v1.14.0 was published on the 29th of October 2021: Energy API standards
* v1.15.0: DP 209, DP 216 and DP 212
* v1.16.0: Not currently planned

## Open / Active Decision Proposals
The following decision proposals are open for community feedback

| DP # | Closing date | DP |  
| :-- | :-- | :-- |  
216 | Closed | [Decision Proposal 216 - Profile Scope Support](https://github.com/ConsumerDataStandardsAustralia/standards/issues/216)
209 | Closed | [Decision Proposal 209 - Transition to FAPI 1.0 Advanced Profile](https://github.com/ConsumerDataStandardsAustralia/standards/issues/209)
162 | Closed | [Decision Proposal 162 - CX Standards \| Joint Accounts](https://github.com/ConsumerDataStandardsAustralia/standards/issues/162)
222 | Closed | [Decision Proposal 222 - CX Standards \| Insights and Trusted Adviser Disclosure Consents](https://github.com/ConsumerDataStandardsAustralia/standards/issues/222)
225 | 18/02/2022 | [Decision Proposal 225 - Data Recipient Security Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/225)
211 | Pending | [Decision Proposal 211 - Scope of Risk-based Authentication and Identity Proofing Framework, Threat and Attack Model](https://github.com/ConsumerDataStandardsAustralia/standards/issues/211)
210 | Pending | [Decision Proposal 210 - Transition to FAPI 2.0 Profile](https://github.com/ConsumerDataStandardsAustralia/standards/issues/210)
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

#### Maintenance Iteration Schedule

* Maintenance Iteration 9 extended until 1st December 2021
* Maintenance Iteration 10 will commence 16th Feb 2022

#### Issues Consulted
The following issues have been consulted on during this iteration. The current status is summarised.


**Standards Maintenance Issues**

| Source | # | Sector | Change Request | Decision | Change Status | Future Dated<br>Obligation (FD) | Affected Schema<br>(if applicable) | Affected Endpoint<br>(if applicable) | Recommendation |
|---|---|---|---|---|---|---|---|---|---|
| Standards Maintenance | Issue 150 | Banking | [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150) | Change Recommended | Breaking Change | TBD | BankingLoanAccount | Get Account Details (v1 -> v2) | Change repaymentFrequency, loanEndDate and nextInstallmentDate fields to be optional. |
| Standards Maintenance | Issue 291 | Banking | [Credit card loyalty program data: significant gaps and lack of structure](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291) | Carry Over to Maintenance Iteration 10 | N/A | N/A | BankingProductDetailV3<br>BankingAccountDetail | Get Product Detail (v3 -> v4)<br>Get Account Detail (v1 -> v2) | Proposes changes to better support loyalty schemes |
| Standards Maintenance | Issue 292 | Banking | [Credit card balance plans and payment hierarchy: inadequate information within the CDS](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292) | Carry Over to Maintenance Iteration 10 | N/A | N/A | BankingProductDetailV3<br>BankingAccountDetail | Get Product Detail (v3 -> v4)<br>Get Account Detail (v1 -> v2) | Proposes changes to supported multiple payment plans and balances |
| Standards Maintenance | Issue 391 | Common | [Remove requirement for at least one address in physicalAddresses array](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/391) | Change Recommended | Breaking Change | TBD | CommonPersonDetail<br>CommonOrganisationDetail | Get Customer Detail (v1 -> v2) | Proposed change to remove requirement of at least one address to be returned. Feedback from DHs has indicated that this is not always possible when the address held on record is invalid |
| Standards Maintenance | Issue 396 | Banking | [Define new Digital Wallet Payee Type to relevant schemas](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/396) | Change Recommended | Breaking Change | TBD | BankingPayee<br>BankingPayeeDetail | Get Payees (v1 -> v2)<br>Get Payee Detail (V1 -> v2) | Extend payee support for provider-agnostic digital wallets. Get Payees v2 and Get Payee Detail v2 future-dated obligation TBD 2022. Data Holders can support v2 as early as is practical but no later than TBD 2022. Retirement of v1 APIs 1 month after v2 FDO (i.e., any time after one month after v2 FDO). |
| Standards Maintenance | Issue 401 | Banking | [Extending the list of supported feature types](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/401) | Change Recommended | Breaking Change | TBD | BankingProductFeature | Get Product Detail (v3 -> v4)<br>Get Account Detail (v1 -> v2) | Proposes changes to supported feature types |
| Standards Maintenance | Issue 402 | Banking | [Support for multiple additional information documents](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/402) | Change Recommended | Non-Breaking Change | None | BankingProductV3 | Get Products (v3 -> v4)<br>Get Product Detail (v3 -> v4) | Proposes changes to supported multiple additional product documents |
| Standards Maintenance | Issue 404 | Banking | [Profile scope not aligned with CX standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/404) | Consulted on in DP216 | Breaking Change | Refer to DP216 | N/A | ID Token<br>OIDC UserInfo endpoint | [This issue will be consulted on in Decision Proposal 216 - Profile Scope Support given the breadth of the standards changes](https://github.com/ConsumerDataStandardsAustralia/standards/issues/216) |
| Standards Maintenance | Issue 407 | Common | [Align data quality NFR with Privacy Safeguard 11](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/407) | Change Recommended | Non-Breaking Change | Immediate | N/A | N/A | Changes to Data Quality NFRs working in line with OAIC feedback regarding data quality requirements in relation to Privacy Safeguard 11 |
| Standards Maintenance | Issue 419 | Energy | [Modification of energy billing and invoicing enumeration values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/419) | Change Recommended | Non-Breaking Change | None | EnergyInvoiceListResponse<br>EnergyBillingListResponse | Energy billing & invoice endpoints | - |
| Standards Maintenance | Issue 420 | Energy | [Modification of energy account enumeration values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/420) | Change Recommended | Non-Breaking Change | None | EnergyAccountDetail | Energy account endpoints | - |
| Standards Maintenance | Issue 421 | Energy | [Review of rates in energy account payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/421) | Change Recommended | Non-Breaking Change | None | EnergyAccountDetail | Energy account endpoints | - |
| Standards Maintenance | Issue 422 | Energy | [Energy C&I tariff extensions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/422) | Change Recommended | Non-Breaking Change | None | EnergyAccountDetail<br>EnergyInvoiceListResponse<br>EnergyBillingListResponse | Energy account endpoints<br>Energy billing & invoice endpoints | - |
| Standards Maintenance | Issue 423 | Energy | [Review of demand charges in energy billing transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/423) | Change Recommended | Non-Breaking Change | None | EnergyBillingListResponse | Energy billing & invoice endpoints | - |
| Standards Maintenance | Issue 432 | Energy | [EnergyPlanSolarFeedInTariff.tariffUType enum contains incorrect values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/432) | Change Recommended | Non-Breaking Change | None | EnergyPlanResponse | Generic Tariff endpoints | - |
| Standards Maintenance | Issue 438 | Energy | [Representing adjustment transactions within the Billing Payload for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438) | Carry Over to Maintenance Iteration 10 | Non-Breaking Change | None | EnergyBillingListResponse | Energy billing & invoice endpoints |  |
| Standards Maintenance | Issue 439 | Energy | [Review Pricing Model & Time Zone attributes within Account Detail Payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439) | Carry Over to Maintenance Iteration 10 | Non-Breaking Change | None | EnergyAccountDetail | Energy account endpoints |  |
| Standards Maintenance | Issue 395 | InfoSec | [Does DHs' PAR endpoint require enabling private key jwt client authentication in addition to request object validation?](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/395) | Not Supported | No Change | N/A | N/A | N/A | No change |
| Standards Maintenance | Issue 397 | InfoSec | [Transaction Security Ciphers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/397) | Not Supported | No Change | N/A | N/A | N/A | Defer to FAPI 1.0. The change proposed by the DSB to defer to FAPI standards will be included in the DP 209 consultation. Standards will be changed in accordance to the schedule for FAPI 1.0 adoption |
| Standards Maintenance | Issue 405 | InfoSec | [Alternative mechanisms for OTP](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/405) | 2022 Decision Proposal for Authentication Uplift | N/A | N/A | N/A | N/A | This change requires a DP including CX. The DSB needs to support Macquarie with C&E to enable them to remain live with an exemption in the meantime. |
| Standards Maintenance | Issue 406 | InfoSec | [Change Request to make 'scope' optional in the token end-point response in FAPI](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/406) | Not Supported | No Change | N/A | N/A | oAuth Token endpoint | Retain current requirement for scope support. Alignment to FAPI 1.0 (Final) requirements for the scope value will be included in the DP 209 consultation. Standards will be changed in accordance to the schedule for FAPI 1.0 adoption |
| Standards Maintenance | Issue 426 | InfoSec | [Recipient Arrangement Revocation Endpoint exposed to Mixup Attack](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/426) | Change Recommended | Breaking Change | TBC | N/A | ADR CDR Arrangement Revocation Endpoint | Standards to clarify tokens are single use and adopt Option 2 proposed by Biza to minimise attack vector. A Decision Proposal will be consulted on in 2022 to consider long-term strategic options for secure notifications and ADR callback event messaging. |
| Standards Maintenance | Issue 428 | InfoSec | [CTS incorrectly implements Data Holder Initiated Revocation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/428) | Change Recommended | Breaking Change | TBC | N/A | ADR CDR Arrangement Revocation Endpoint | Adopt proposal by Biza with a phase in date for ADRs. Incident management processes are recommended for use by Data Holders to open support incidents during the itervening period. |
| Standards Maintenance | Issue 430 | InfoSec | [[CDS Spec documentation bug- Is x-fapi-auth-date header mandatory or optional]](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/430) | Change Recommended | Non-Breaking Change | None | N/A | Authenticated resource endpoints | Issue has been clarified as a documentation fix. This will change the resource endpoints to make the header mandatory. However, not all customers are authenticated by ADRs. Should this be conditional based on the authentication of the user by the ADR? Absent if the user is not authenticated? |
| Standards Maintenance | Issue 434 | InfoSec | [Update Authorize request non-normative example](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/434) | Change Recommended | Non-Breaking Change | None | N/A | N/A | Documentation Fix |
| Standards Maintenance | Issue 435 | InfoSec | [Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435) | Carry Over to Maintenance Iteration 10 | N/A | N/A |  |  | Design is still under consultation. Dependent on the outcome of DP216. Will require custom userRole and roleType fields be supported as custom claims |
| Standards Maintenance | Issue 418 | Register | [CDR Data Holders outbound connection whitelisting](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/418) | Change Recommended | Non-Breaking Change | None |  |  | Clarification has been provided that manual whitelisting is prohibited. A Decision Proposal will be raised in 2022 to consult on long-term whitelisting processes. |
| Standards Maintenance | Issue 424 | Register | [API Uplift for Data Holder Multi-Sector support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/424) | Change Recommended | Non-Breaking Change | N/A |  |  |  |
| Standards Maintenance | Issue 425 | Register | [API Uplift for Data Recipient Multi-Sector support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/425) | Change Recommended | Non-Breaking Change | N/A |  |  |  |
| Standards Maintenance | Issue 431 | Register | [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431) | Carry Over to Maintenance Iteration 10 | N/A | None |  |  |  |
| Standards Maintenance | Issue 433 | Register | [Data Holder behaviour is not defined when a software product id goes "missing"](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/433) | Change Recommended | Non-Breaking Change | None |  |  | Documentation Fix |
| Standards Maintenance | Issue 440 | Register | [CDR Register OpenID Configuration does not specify token signing algorithm support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/440) | Change Recommended | Non-Breaking Change | None |  |  | Documentation Fix |
| Standards Maintenance | Issue 441 | Register | [RegisterDataHolderAuth schema in GetDataHolderBrands descriptions to be clarified](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/441) | Change Recommended | Non-Breaking Change | None |  |  | Documentation Fix |
| Standards Maintenance | Issue 442 | Register | [Documentation improvement: JWT Signature verification requirements during the DCR flows](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/442) | Change Recommended | Non-Breaking Change | None |  |  | Documentation Fix |
| Standards Maintenance | Issue 443 | Register | [SSA definition: Deprecation of revocation_uri](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443) | Carry Over to Maintenance Iteration 10 | N/A | N/A |  |  |  |
| Standards Maintenance | Issue 444 | Register | [Add an unauthenticated GetDataHolderBrands endpoint exposed as a public API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444) | Carry Over to Maintenance Iteration 10 | Non-Breaking Change | N/A |  |  |  |

## Any other business
* Address any other business arising from the community

***
<br/><br/>

# Meeting Minutes
## Notes


**Standards Maintenance Issues**

* **Banking issues**
  * Issue 150: [A loan may have no end date but loanEndDate is mandatory](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/150)
    * No feedback offered on proposed obligation dates. DSB to provide a proposal for progression.
    * Discussed conditional vs optional. The change will remain as is defining the fields as optional which still requires data to be provided when held by the DH. Optional does not mean the DH has the discretion to omit consumer data.
    
  * Issue 291:[Credit card loyalty program data: significant gaps and lack of structure](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/291)
    * Agreed to carry over to Maintenance Iteration 10
    
  * Issue 292: [Credit card balance plans and payment hierarchy: inadequate information within the CDS](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/292)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 396: [Define new Digital Wallet Payee Type to relevant schemas](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/396)
    * Desire for DHs to support changes as soon as possible. Some DHs aiming for Q1 2022 support
    * No feedback offered on mandatory obligation dates. DSB to provide a proposal for progression.
    
  * Issue 401: [Extending the list of supported feature types](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/401)
    * No feedback offered on proposed obligation dates. DSB to provide a proposal for progression.
  
  * Issue 402: [Support for multiple additional information documents](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/402)
    * No feedback offered on proposed obligation dates. DSB to provide a proposal for progression.

* **Energy issues**
  * Issue 419: [Modification of energy billing and invoicing enumeration values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/419)
    * Origin noted there was a typo in the change proposed. DSB noted and will correct the typo
    * Change accepted, no obligation date

  * Issue 420: [Modification of energy account enumeration values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/420)
    * Change accepted, no obligation date

  * Issue 421: [Review of rates in energy account payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/421)
    * Change accepted, no obligation date

  * Issue 422: [Energy C&I tariff extensions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/422)
    * Change accepted, no obligation date

  * Issue 423: [Review of demand charges in energy billing transactions](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/423)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 432: [EnergyPlanSolarFeedInTariff.tariffUType enum contains incorrect values](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/432)
    * Change accepted, no obligation date

  * Issue 438: [Representing adjustment transactions within the Billing Payload for C&I customers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/438)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 439: [Review Pricing Model & Time Zone attributes within Account Detail Payload](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/439)
    * Agreed to carry over to Maintenance Iteration 10

* **Common (cross-sector) issues**
  * Issue 391: [Remove requirement for at least one address in physicalAddresses array](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/391)
    * Change accepted, no obligation date. Documentation fix.

  * Issue 407: [Align data quality NFR with Privacy Safeguard 11](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/407)
    * Change accepted.
    * No feedback offered on proposed obligation dates. DSB to provide a proposal for progression.

* **InfoSec issues**
  * Issue 404: [Profile scope not aligned with CX standards](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/404)
    * This issue was consulted on as a decision proposal - refer to DP216 which consulted on the change
    * The outcome of DP216 will be cross posted to this issue

  * Issue 395: [Does DHs' PAR endpoint require enabling private key jwt client authentication in addition to request object validation?](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/395)
    * No change supported, no obligation date. Standards aligned to upstream PAR spec

  * Issue 397: [Transaction Security Ciphers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/397)
    * No change supported, no obligation date. See DP 209 for migration path

  * Issue 405: [Alternative mechanisms for OTP](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/405)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 406: [Change Request to make 'scope' optional in the token end-point response in FAPI](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/406)
    * No change supported, no obligation date. See DP 209 for migration path

  * Issue 426: [Recipient Arrangement Revocation Endpoint exposed to Mixup Attack](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/426) event messaging. |
    * ADRs commented that they already partially support the proposed solution. 
    * Indication from ADRs was that full implementation of the proposal was supported and had a low implementation impact

  * Issue 428: [CTS incorrectly implements Data Holder Initiated Revocation](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/428)
    * ADRs indicated they currently supported the proposal and supported immediate obligation dates
    * Some participants advocated for immediate obligation dates for ADRs to support the change with operational and incident management processes to deal with the short term integration issues.
    * Currently the issue is that this is impacting DHs and a future dated obligation will continue to persist the problem

  * Issue 430: [[CDS Spec documentation bug- Is x-fapi-auth-date header mandatory or optional]](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/430)
    * Change accepted, no obligation date. Documentation fix.

  * Issue 434: [Update Authorize request non-normative example](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/434)
    * Change accepted, no obligation date. Documentation fix.
    
  * Issue 435: [Nominated representative end user for non-individual consumers](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/435)
    * Agreed to carry over to Maintenance Iteration 10
  
* **Register issues**

  * Issue 418: [CDR Data Holders outbound connection whitelisting](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/418)
    * Related to [issue 416](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/416)
    * Change accepted, no obligation date. Provides clarification in regards to whitelisting friction at client registration.
    
  * Issue 424: [API Uplift for Data Holder Multi-Sector support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/424) 
    * Changes proposed were accepted, with the exception that a public Data Holder API requires further consultation. Issue #444 raised to consult specifically on the DH API.

  * Issue 425: [API Uplift for Data Recipient Multi-Sector support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/425)
    * Changes proposed were accepted
    
  * Issue 431: [Register participant statuses do not detail data holder behaviour when ADR is revoked and SP inactive](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/431)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 433: [Data Holder behaviour is not defined when a software product id goes "missing"](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/433) 
    * Change accepted, no obligation date. Documentation fix.

  * Issue 440: [CDR Register OpenID Configuration does not specify token signing algorithm support](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/440)
    * Change accepted, no obligation date. Documentation fix.

  * Issue 441: [RegisterDataHolderAuth schema in GetDataHolderBrands descriptions to be clarified](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/441) 
    * Change accepted, no obligation date. Documentation fix.

  * Issue 442: [Documentation improvement: JWT Signature verification requirements during the DCR flows](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/442)
    * Change accepted, no obligation date. Documentation fix.

  * Issue 443: [SSA definition: Deprecation of revocation_uri](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/443)
    * Agreed to carry over to Maintenance Iteration 10

  * Issue 444: [Add an unauthenticated GetDataHolderBrands endpoint exposed as a public API](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/444)
    * Agreed to carry over to Maintenance Iteration 10

### Actions
None

### Other business
None

### Next Steps
Where applicable, obligation dates will be circulated by updates to each GitHub issue.