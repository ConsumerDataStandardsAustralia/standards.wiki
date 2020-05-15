## DSB Maintenance Iteration 3 - Decision Proposal Review - Agenda & Meeting Notes (2020-05-14)

**Date and time:** 14/05/2020, 2pm - 3pm AEST
**Location:** WebEx
* [https://csiro.webex.com/csiro/j.php?MTID=m04f83fb26610fae4b1db5d007f573fe3](https://csiro.webex.com/csiro/j.php?MTID=m04f83fb26610fae4b1db5d007f573fe3)
* Dial In Number: +61 2 6246 4433
* Dial In Access Code: 780 996 986
* Quick Dial: +61262464433,782783445%23%23 

**Chair:** Mark Verstege, DSB  
**Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)  
**Maintenance project board:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/1)

# Agenda
Please note this meeting covers the scope identified as part of Maintenance Iteration 3 represented by [Decision Proposal 3](https://github.com/ConsumerDataStandardsAustralia/standards/issues/108).

* [Introductions](#introductions)
* [Outstanding Actions](#actions)
* [Release 1.3.1](#release-1.3.1)
* [Review of Open Change Requests](#change-requests): walkthrough of change requests
* Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#notes)

## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Actions
* None

## Release 1.3.1

| **Issue #** | **Issue** | **Issue Summary** | **Change proposed** |
| :-- | :-- | :-- | :-- |
| [#215](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/215) | Revocation endpoint is no longer specified for the Data Recipient - as per V1.3.0 | Data Recipient is removed from the Hosted By obligations although this is only accurate post-Nov | Table will be updated to show ADR obligations for revocation endpoint prior to Nov 2020. |
| [#202](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/202) | Commissioning /decommissioning dates of the product APIs | The standards state that v2 of PRD is to decom on August 29th 2020  | <p>Remove decommissioning statement for v2.</p><blockquote>This version is to be ceased to be called by data recipients by August 29th 2020 and can be decommissioned by data holders as of that date.</blockquote> |
| [#192](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/192) | 1.3.0: No GetProducts is valid between Aug 29 2020 and Feb 2021 | See above | |
| [#190](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/190) | V2 model should be labelled V3 | PRD model versions incorrectly labelled v2 not v3 | Fix to the swagger to correctly refer to v3 will be made |
| None | Update URI Versioning non-normative example | Non-normative example for base URI is incorrect | Remove ``/<resource>`` - the non-normative example is there to represent what precedes the ``<resource>`` |
| [#79](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/79) | New constraint type for product detailed and account detailed endpoints | Change introduced in 1.3.0 for Product Constrain Types but is inconsistent across MIN_LIMIT and MAX_LIMIT | Documentation fix to use the same wording |
| [#201](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/201) | Product Reference Data obligations for non-major ADIs | Error handling requirement isn't explicit | <p>Change:</p><blockquote>If all versions requested are not supported then the data holder should respond with a 406 Not Acceptable.</blockquote><p>To:</p><blockquote>If all versions requested are not supported then the data holder **must** respond with a 406 Not Acceptable.</blockquote> |
| None | Clarify use of 422 error on "for specific Account" end points | Current the requirement is ambiguous | Update the text to clarify a 422 is required |
| [#186](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/186) | mutual_tls_sender_constrained_access_tokens metadata value has been superseded by tls_client_certificate_bound_access_tokens | Update to reflective latest standards for using ``tls_client_certificate_bound_access_tokens`` and stop using ``mutual_tls_sender_constrained_access_tokens`` | <p>Remove:</p><blockquote>"mutual_tls_sender_constrained_access_tokens": "true",</blockquote><p>And add:</p><blockquote>"tls_client_certificate_bound_access_tokens": "true",</blockquote> |
| [#180](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/180) | Please fix non-normative example for ``refresh_token_expires_at`` and ``sharing_expires_at`` | Change the values to be integers not strings| <blockquote>"refresh_token_expires_at": 1311281970,<br/>"sharing_expires_at": 1311281970</blockquote> |
| [#196](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/196) | Revocation Endpoint Clarification | Clarification is required for the ADR Revocation endpoint | Under consideration |

## Decision Proposals
The list of decision proposals created in iteration 3:
DP # | Issue | 
:-- | :-- | 
#119 | [Decision Proposal 119 - Enhanced Error Handling Payload Conventions](https://github.com/ConsumerDataStandardsAustralia/standards/issues/119) | 
#120 | [Decision Proposal 120 - CDR Error Codes for Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/120) | 
#121 | [Decision Proposal 121 - Application of existing HTTP Error Response Codes to Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/121) | 
#122 | [Decision Proposal 122 - Extension of Supported HTTP Response Codes for Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/122) | 

## Change Requests
### Proposed recommendations
The list of change requests considered in iteration 3:
Issue # | Issue | Proposed decision |
:-- | :-- | :-- |
#169 | [Align how audience is set for 'Data Recipients calling Data Holders’](https://github.com/ConsumerDataStandardsAustralia/standards/issues/169) | <p><b>Proposed:</b></p><p>Update:</p><blockquote>The URL of the end point being invoked.</blockquote><p>To: </p><blockquote>The Token Endpoint URL.</blockquote> |
#68 | [Enhanced Error Handling](https://github.com/ConsumerDataStandardsAustralia/standards/issues/68), [#118](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/118), [#164](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/164), [#174](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/174) | Four Decision Proposals have been created to track consultation on this topic (see above) |
#79 | [New constraint type for product detailed and account detailed endpoints](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/79) | <p><b>Proposed:</b></p><blockquote>MAX_LIMIT: A maximum limit exists (such as a maximum loan balance denoting the borrowable amount or maximum allowable credit limit)<br/>MIN_LIMIT: A minimum limit exists (such as a minimum loan balance denoting the borrowable amount or minimum credit limit)</blockquote><p>This will be fixed in 1.3.1</p> |
#64 | [Support URI Encoded images](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/64) | <p><b>Proposed:</b></p><p>1. The description of a "link" for card art, this can be changed to:</p><blockquote>URI reference to a PNG, JPG or GIF image with proportions defined by ISO 7810 ID-1 and width no greater than 512 pixels. The URI reference may be a link or url-encoded data URI [RFC 2397].</blockquote><p>2. As for changing BankingProductV3_cardArt to BankingProductCardArt there are already other precedents of the former. This change won't be adopted.</p> |
| N/A | Consent Model and technical roadmap. | In progress. Deferred until Enhanced Error Handling is published |
| #168 | [New Product Fee Type - CALCULATED (to address issue #161)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/168) | Introduction of a ``ProductFee.feeType = 'VARIABLE'`` with the ``amount``, ``balanceRate``, ``transactionRate`` and ``accruedRate`` properties becoming optional. The ``additionalInfo`` and ``additionalInfoUri`` should be used to describe the at-cost fee |
| #10 | [Tiered fees in Product Reference data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/10) | Pending agreement on outcome for #168 |
| #74 | [V1.1.0 Reintroduction of request_uri and/or Pushed Request Object](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/74) | Resolved - the use of ``request_uri`` is included within the use of Pushed Authorisation Requests support adopted for Concurrent Consent |
| #172 | [Validation of client_id parameter in client authentication requests](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/172) | Under review |
| #78 | [HTTP Header to be returned in the case where the request is not entirely well formed and a large page size is requested](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/78) | No change required. |
| #99 | [Update id_token example to correctly show nested jwt](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/99) | Under review |
| #175 | [Premature Completion of Consent (Hybrid) Flow Under review](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/175) | Will be addressed under the Consent Model consultation) |
| #101 | [Changes to align to FAPI and OIDF Specifications Round 2](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/101) | Will be addressed under the Consent Model consultation |

# Notes
* v1.3.1 is currently being staged for release next week
* The recommended positions for each Change Request were reviewed with participants
* Consensus was agreed based on the positions where a recommendation was given
* Enhanced Error Handling is in final internal review and will be posted next week with walkthrough of the decision proposals to be organised after proposals have been posted for review and consideration

**Other business**
TBA

## Next Steps
TBA