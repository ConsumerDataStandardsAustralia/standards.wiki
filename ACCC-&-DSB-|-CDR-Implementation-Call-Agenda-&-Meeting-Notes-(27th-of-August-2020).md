## ACCC & DSB | CDR Implementation Call Agenda & Meeting Notes (27th of August 2020)

**When:** Weekly every Thursday at 3pm-4.30pm AEST  
**Location:** WebEx, quick dial +61262464433,785383900%23%23  
**Meeting Details:**  

**Desktop or Mobile Devices**
https://csiro.webex.com/csiro/j.php?MTID=m7c39ee9db5e5892ab35cd0bd7bbf94ce  
Once connected to your meeting remember to start your audio and video  
Please mute when you are not speaking.  

**Video Conferencing (VC) Rooms**  
Use the remote control or touch panel and dial the number indicated below:  
External VC Room: 785383900@csiro.webex.com

**Phones - AUDIO ONLY**
* Primary Australia: +61 2 6246 4433  
* Quick Dial: +61262464433,785383900%23%23  
* Other Global Numbers: https://conferencing.csiro.au/Call-in.php  
* Meeting Number/Access Code: 785 383 900  

# Agenda
1. [Introductions](#introductions)
1. [Outstanding actions](#actions)
1. [CDR Stream updates](#cdr-stream-updates)
1. [Q&A](#qa)
1. Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#next-steps)

## Introductions
* 5 min will be allowed for participants to join the call.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.<br>We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

## Actions

| Type | Topic | Update |
| :-- | :-- | :-- |
| Maintenance | Banking Maintenance Iteration 04 | [Link to Summary](https://github.com/ConsumerDataStandardsAustralia/standards/issues/134) <br> [Link to Board of changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/projects/3) |
| Standards | Version 1.4.0 Approved! | Approved list of changes is located [here](https://github.com/ConsumerDataStandardsAustralia/standards/issues/137) |
| Event - Workshop | DSB - Amending Consent Workshop | Link to register is [here](https://consumerdatastandards.gov.au/event/dsb-enhanced-error-handling-online-workshop-03-consumer-experience/) |

## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Energy & Banking

## Presentation
**No presentation this week**

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Currently received pre-submitted questions:

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| - | Can you please confirm if there will be any penalties for incorrect product reference data at launch? Just conscious from the Data Quality workshop there were numerous interpretations of the data requirements and that we may have to make corrections to ensure data is consistent between DHs, aligned to intention of the standards and does not present a DHs products in an noncompetitive light. I am also wanting to confirm if there are reporting requirements if data needs to be corrected? And if so, what are the requirements around this? | - |
| 89 | The Wednesday email from the ACCC states (under PRD clarification – guidance for data holders) that “The first reporting period for those data holders that choose to share PRD prior to 1 October 2020 will be from the date the data holder starts sharing PRD to 31 December 2020”.  We found this oddly worded in that it solely referred to data holders that choose to share prior to 1 October – is it not also true that those DHs or DH brands that choose to share PRD on or after 1 October 2020, but prior to the end of the calendar year will be required to report for that period?  Please confirm. | - |
| 88 | In the BankingAccount schema on the following page (https://consumerdatastandardsaustralia.github.io/standards/#tocSbankingaccount), there is property called 'productName'. Based on the provided description, can you please clarify what is expected for the model number value? As an example, would the expected value be the product name such as 'Orange Everyday' or would the value be the unique product identifier '12345' ? | In regards to the 'productName' field in the product reference data payloads, this field is designed to hold any identifier that the data holder wishes to provide for the product in any format.  It is not expected to be displayable. <br>As the option exists for a single conceptual product to be represented multiple times in the product reference data APIs (for instance a single branded term deposit may be represented once for retail customers and again for business customers), the productName is not intended to be unique. <br> Essentially, the contents of this field is at the discretion of the data holder. |
| 87 | For the Get Transaction APIs, how far back are we expected to support for the "oldest-time" parameter? Should we honor calls that will potentially result in 1000's of transactions being returned because the "oldest-time" was set to 1995 for example? | The extent of any historic calls is limited by the CDR Legislation.  It is referred to as the holding day and is the 1st of January not more than 2 years earlier than the designation instrument. For banking this is the 1st January 2017. |
| 85 | Further to the RG165 question, how are bank to bank/third parties complaints are meant to be managed under RG165? |  - |
| 84 | We have a query regarding versioning related to ‘Get Products’ and ‘Get Products Detail’ API. We have already developed the Version1 (v1) and we notice the current version is v3. <br> https://consumerdatastandardsaustralia.github.io/standards/#get-products <br> <ol>Our queries are: <li>Whether v1 (which is obsolete now) can be implemented to any new client (Banks in our case) or only the latest version (currently v3) should be implemented?</li> <li>For clients where already v1 is implemented and live, can they continue with that? </li> </ol>| - |
| 83 | Some bank products may have the concept of a ‘Nominated account’ – typically a transaction account – supplied by the customer during on-boarding for an online-only savings account for example. In some cases that account would be held at another bank. <br>The customer may also be able to manage a set of such nominated accounts.<br>Should these accounts details be included in the ‘Payees’ API, noting that it may be a convenient way for the customer to have these details shared with another bank.Some bank products may have the concept of a ‘Nominated account’ – typically a transaction account – supplied by the customer during on-boarding for an online-only savings account for example. In some cases that account would be held at another bank. <br>The customer may also be able to manage a set of such nominated accounts.<br>Should these accounts details be included in the ‘Payees’ API, noting that it may be a convenient way for the customer to have these details shared with another bank. | In regard to your question regarding nominated accounts, it certainly appears that the nominated account settings you describe would meet the criteria for a registered payee so inclusion would be warranted. <br>If you customers would get benefit from the inclusion then that should also be a consideration. |
| 82 | | |
| 81 | Is there a timeline associated with “outsourced service providers“ (OSP)? | - |
| 80 | We are unable to add/ remove users from the portal. Is this a bug or is the functionality unavailable at the moment? | Under investigation by the CDR.gov.au Team |
| 79| Can I also please get the answer to ticket #70 from the  Implementation Call - 20th of August 2020? | Ticket replied |
| 78 | <p>In the Joint Account guidance document, scenario 5, Mary is able to ‘revoke’ an account on a consent that she did not create.  We are concerned by this advice - we do not see this as a valid use case.  We only conceive that the party that creates the consent can manage the consent.  It is highly problematic from a security and implementation perspective for us to permit Mary to manage a consent that she did not create.  We also see it as unnecessary when the appropriate mechanism will already exist via the JAMs election – ie if Mary does not want data shared on the account then she is able to control this by electing that it not be available for sharing (thereby ensuring data is not shared on the account from that point onwards).  We only anticipate that the dashboard for Mary is equivalent to the extent that it shows the consent with accounts of which she is the owner and the history of data collection on those accounts (ie read only).</p> <p>We request a review of this use case and attendant guidance.  We are seeking confirmation that this is not actually a requirement and that it is reasonable to only permit the user who created the consent to manage the consent itself.</p> | Regarding your Joint Account Management question. As per the response provided on the implementation call on the 20th, the expectation is that a joint holder can revoke the ability for a specific account to be shared but cannot revoke the authorised consents (or arrangements) to which that account is attached. <br>This would mean the arrangements remain valid but the account specified would cease to be shared. |
| 77 | In order to for us to design a suitable solution for the get metrics endpoint we are after an indication of the frequency that the ACCC will poll it for data.  Are you able to advise? | Requests are made Daily @ 5AM AEST |
| 76 | <p>I can see accreditation number defined under RegisterDataRecipient schema https://cdr-register.github.io/register/#tocSregisterdatarecipient. Noting that this is scheduled for Nov 2020. However, it's still not available via the registry endpoint <internal-endpoint> Is this an oversight? When will it be available via the registry endpoint?</p><p>In the CDS standards, under End Points, Authorization End Point, the non-normative example id_tokens, values, says "values": ["urn:cds.au:cdr:3"]. Should this say cdr:2 instead?</p><p>The "CommonPhoneNumber" schema has fullNumber listed as mandatory, however it relies on a combination of countryCode, areaCode, number, and extension. The type refers to section 5.1.4. of RFC3966, however countryCode (optional), areaCode (conditional), and extension (optional) may not always be present. As such, fullNumber as according to the underlying standards cannot always be provided. Should fullNumber be Conditional instead of Mandatory?</p><p>Is there an indication when Get Product API version 2 is to be made obsolete?</p> | Regarding Get Product API version 2 - these is no defined date for obsolescence. <br> Other  |
| 73 | <ul>Other than the GitHub (vague descriptions), is there a more detailed definition of the D61 transaction types? <li>Fee </li> <li>Interest Charged  </li> <li>Interest Paid </li> <li>Transfer_Outgoing </li> <li>Transfer Incoming </li> <li>Payment  </li> <li>Direct Debit  </li> <li>Other </li> </ul> <br>Status- is there a clear definition of Pending and posted. | Answered on the call |
| 72 | <p>We have payment instructions in core banking that are completely unrelated to payments and payees managed in our ebanking.   These instructions and the ‘payees’ associated with these instructions are not visible to the customer in eBanking.  There is no clear definition of payees in the rules – the only real text relating to payees is in the definition of account data on page 103.  It states “details of payees stored with the account, such as those entered by the customer in a payee address book.”  The payment instructions are not entered by the customer or available to the customer as part of an ‘address book.’</p><ul> <li>In the absence of a clear definition of what constitutes a payee we are not intending to surface the ‘payees’ associated with these instructions as we do not understand that is what is intended by payees.  We seek a view from the ACCC.</li> <li>It is interesting that payees are listed as account data in the rules (“stored with the account”).  In our eBanking the payees are not related directly to accounts but can be used on any account available in eBanking; effectively they are at the customer level.  The standards do not facilitate collection of payees by account.  This implies that the payees are being treated as customer level data (ie payees to be related directly to the customer rather than to one or more accounts) – regardless of which accounts a customer authorised (if any) we would return the same payees.  Is our modelling correct to relate payees to the customer?</li></ul> | - |
| 71 | <p>When you have a moment, would you be able to please share the process for registering as a data holder? </p> <p>We are seeking clarity on the process to add our organisation as a Data Holder to this page: https://www.cdr.gov.au/find-a-provider </p> | Taken on notice |
| 70 | <p>As an ADR, we have sought consent from our customer to collect data from a Data Holder for a purpose, for example, "to provide accounting and taxation services.". The consumer has given consent for all data scopes for 12 months, and the Data Holder is honouring that consent, i.e. they had no reason to reject consent.</p> <p>The consumer is utilising our ADR solution without issue or compliant to undertake their bookkeeping requirements. Our solution is cloud-based, and the consumer wishes to get assistance from qualified experts like an accountant, tax agent and auditor to meet quarterly GST reporting requirement, annual income tax return and audited financial statements. These experts are external parties directly contracted by the consumer to perform functions, and these experts have the proper professional qualifications (with associated insurance, indemnities, etc.). These experts are given a login to our cloud-based solution by the consumer, this login allows them access to all data within our solution. As the ADR we allow our users to provide logins to any party they deem necessary.</p> <p>Question 1: As an ADR does the ACCC/DSB, believe we are in breach of any CDR rules by allowing our customers the ability to give access to adequately qualified professionals?</p> <p>Question 2: Further to the above question does the ACCC/DSB believe we, the ADR is in breach of any CDR rules if these experts use derived CDR data from our solution in order to undertake tasks which are included in the purpose of consent for example lodge a BAS, prepare an Income Tax Return, prepare a set of Financial Accounts, provide those financial accounts to the Bank? (because that may be a lending requirement of the Bank)</p> <p>We ask these questions because as an ADR, we are not allowed to share CDR data with a non-accredited party. However, we have not shared the data; rather, the consumer has allowed other parties access to the data and its derivations utilising our solution.</p> <p>Questions 3 & 4: Does the answer to question 1 & 2 change if these experts utilise their own software tools? For example, an accountant uses a separate solution (not an ADR) to prepare a properly formatted set of financial statements in accordance with the Australian Accounting Standards. The accountant sourced their primary data from our (ADR) solution (this may have been done by manual data input, downloading summarised data or an electronic connection).</p> | Taken on notice |
| 69 | <p>We are interested in the scenario where there is a valid consent with three associated accounts.  If there is a reason not to disclose data relating to one of those accounts (as per 4.7) and data is requested for all three accounts we will still return data on an ADR request for data relating to the three accounts (for the other two accounts).  The API response code will be a 200 (ie success).  Is this request to be considered as a refusal as per reporting form section 4.1?</p> <p>In the same scenario as above, but with a reasons not to disclose on two of the three accounts and each a different reason, please confirm that this constitutes a count of two times we have refused to disclose data as per 4.1 (one for each reason) even though the overall request is met with a success response?</p> | Taken on notice |
| 68 | #296 CX Stream: Use of ADR name and logo in CX: <br>Where the CX designs refer to an ADR name and logo should this be ADR name/logo or where provided - Brand or Software product? The CX should be consistent from consent through to authorisation establishment and management<br>#297 Rules Account Owners added after authorisation.<br>For accounts (typically businesses) an account owner can be added after an account has been opened. If a data sharing consent has been established when only one owner was on the account and subsequently an additional owner was added does the data holder need to stop sharing the data on that account (Phase 1 only single account holder) or pause sharing until the second holder has provided authorisation (Phase 2)<br>If a third owner is added should disclosure of that account then be stopped and the account become ineligible to share.<br>Additionally – Im sure this has been raised before but I could find the status??<br>The privacy safeguards require Dataholders to provide customers the ability to have their data resent / qualified following a data correction.<br>Is there a mechanism being developed in the standards to support this requirement?| 3rd Question Taken on notice |
| 66 | Question relates to Part 7 – Rules relating to privacy safeguards, section 7.2.1. <br>According to this rule, we need to include details of the complaints process on the CDR policy. We are already required by RG165 to provide details of our complaints process online.<br>Just wanted to find out whether the following details need to be spelled out on the CDR policy OR whether we can refer customers to our generic complaints process that include the details below? <br> <ol>(6) In addition to the information referred to in paragraphs 56ED(4)(b) and (5)(d) of the Act, a CDR participant’s CDR policy must include the following information in relation to the participant’s internal dispute resolution processes:<li>(a) where a CDR consumer complaint can be made;</li> <li>(b) how a CDR consumer complaint can be made;</li> <li>(c) when a CDR consumer complaint can be made;</li> <li>(d) when acknowledgement of a CDR consumer complaint can be expected;</li> <li>(e) what information is required to be provided by the complainant;</li> <li>(f) the participant’s process for handling CDR consumer complaints;</li> <li>(g) time periods associated with various stages in the CDR consumer complaint process; </li> <li>(h) options for redress;</li> <li>(i) options for review, both internally (if available) and externally.</li> </ol> <br>Note: This subrule is a civil penalty provision (see rule 9.8). | Taken on notice |
| 65 | Are there any Data Sovereignty requirements for a CDR solution developed by a FinTech on behalf of a Data Holder to be hosted in Australian Data Centres (either Cloud Provider or Hosted Solution)? There doesn't appear to be any mention of this in the available CDR specifications.| Taken on notice |
| 61 | In respect of reporting requirements to the ACCC, the guidance for PRD-only reporting (https://www.cdr.gov.au/sites/default/files/2020-06/CDR%20-%20Reporting%20forms%20on%20product%20data-related%20obligations%20-%20Guidance%20for%20data%20holders.pdf) currently notes that the "Total number of complaints made to you by other CDR participants" uses the definition of a CDR Participant from the Act which specifically calls out Data Holders and Accredited Data Recipients. In view of the fact that the likely majority of users of the PRD APIs will be neither Data Holders nor ADRs, can you please confirm that reporting of complaints from these entities (e.g comparison web sites) is NOT required? This seems odd and I question whether this is the intent of the reporting requirement and whether a drafting amendment is needed?| Under the current definition of ‘CDR complaint data’ in rule 1.7, data holders are to report on complaints received from other CDR participants about their PRD-related obligations for the purposes of rule 9.4. There is currently no obligation on data holders to report under rule 9.4 on PRD-related complaints from entities that are not data holders or accredited data recipients. <br> Having said that, it is expected that data holders reasonably manage all complaints they receive, and note that the ACCC is able to consider complaints it receives from the public, including from comparison tool providers, about PRD data and related obligations. |



# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
| \# |  |  |
| \# |  |  |
| \# |  |  |
| \# |  |  |
| \# |  |  |
| \# |  |  |
| \# |  |  |

**Other business**
* TBA

### Appendices
* TBA

## Next Steps
* TBA