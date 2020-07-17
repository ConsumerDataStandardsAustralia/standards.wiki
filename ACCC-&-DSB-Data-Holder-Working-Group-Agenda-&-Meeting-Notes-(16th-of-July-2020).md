## ACCC & DSB Data Holder Working Group Agenda & Meeting Notes (16th of July 2020)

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

## Actions

| Type | Topic | Update |
| :-- | :-- | :-- |
| Maintenance | Banking Maintenance Iteration 04 | <p> Key Phase Dates </p> <p> Phase 1: Retrospective and Backlog Grooming - 9th July 2020 commencement. 2 weeks duration </p> <p> Phase 2: Consultation - 22nd July 2020 commencement. 4 weeks duration </p> <p> Phase 3: Approvals and Documentation - 19th August 2020 commencement. 2 week duration </p> <p> Please contact contact@consumerdatastandards.gov.au for an invite to the series </p> |
| Maintenance | Banking Maintenance Iteration 04 | [Link to Summary](https://github.com/ConsumerDataStandardsAustralia/standards/issues/134) |
| Decision Proposal - Energy | Decision Proposal 113 - Customer Data Payloads | [Decision Proposal 113](https://github.com/ConsumerDataStandardsAustralia/standards/issues/113) |
| Decision Proposal - All | Decision Proposal 120 - CDR Error Codes for Enhanced Error Handling | [Decision Proposal 120](https://github.com/ConsumerDataStandardsAustralia/standards/issues/120) |
| Workshop - Energy | Data Language for the Energy Sector | [Registration Link](https://www.eventbrite.com.au/e/dsb-energy-data-language-workshop-online-tickets-110220753240) |
| Standards | Version 1.4.0 Proposed Changes | Board of changes is located [here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/3) |
| Follow-up | <ol>We have previously submitted the following questions for Data Holder Work Group 04/06/2020, as well as Data Holder Work Group 18/06/2020:<ol> <li>Further to the item above, we are of the view that traffic throttled due to exceeding non-functional requirements does not constitute a refusal to disclose and would not be in scope for record keeping an reporting as a refusal to disclose. Throttled traffic is a reported measurement in the Get Metrics API. Could you please publish the answer in the minutes? </li> <li>We are of the view that each refused API call constitutes a separate refusal to disclose event for the purposes of record keeping and reporting. Could you please publish the answer in the minutes? </li> </ol> <p> When can we expect a response in writing, as no response has been provided to either of these items in the meeting minutes? </p> | Answers still pending |
| Follow-up | From 18/6 forum Q11, 12 and 13 still pending responses | These have been updated. |
| Clarification | <p>We’re grateful to our stakeholder for raising this issue.</p> <p>In one of the paragraphs of our guidance, we used ‘white labeller/brand owner’ terminology to illustrate that (a) the data holder that has the contractual relationship with the consumer may agree that the other data holder will respond to product data requests; but (b) in that case, the data holder with the contractual relationship would remain accountable for performance of the obligation by the other data holder.</p> <p>However, due to an error, the paragraph as published described what we understand is a relatively unusual situation, namely where the brand owner has the contractual relationship with the customer. We had intended to provide an example based on what we understand is the more common situation, namely where the white labeller has the contractual relationship with the customer.</p> | <p>Our corrected guidance is:</p> <p> ‘Where there are two data holders involved in providing a white label product, (for example, where a brand owner bank distributes a credit card on behalf of a white labeller bank) the ACCC expects the data holder that has the contractual relationship with the consumer to respond to product data requests.  We understand that the data holder that has the contractual relationship with the consumer is generally the white labeller.   The other party (generally the brand owner) may also respond to product data requests, however we do not propose to treat this as mandatory. > The data holder that has the contractual relationship with the customer (e.g. the white labeller) may agree with the other data holder (e.g. the brand owner) that the brand owner will perform that obligation on behalf of the white labeller. In that case the white labeller, as the data holder that has the contractual relationship with the consumer, remains accountable for performance of the obligation by the brand owner.’</p> <p> We apologise for any confusion this may have caused. In addition to today’s clarification, we plan to publish a clarification in our next newsletter. This should ensure all stakeholders who receive the newsletter are notified of the correction.</p> |
| Q&A | Is there any requirement, guidance, or expectation of the amount of consent history that should be available for display to consumers (ie via consumer dashboard)?  |<p>To align with the record keeping requirements in subdivision 9.3.1, the ACCC’s expectations are that six years of consent and authorisation history are displayed in consumer dashboards for expired consents and authorisations.</p> <p>Where consents and authorisations are current and have remained active, the full history is expected to be displayed in the consumer dashboard.</p>|
| Q&A | Is there an obligation for a DH to provide a developer portal to publish their API documentation? If so, for a DH with multiple brands registered under them in the CDR register,  does the DH need to provide a separate branded developer portal for each brand? | No. |
| Q&A | Further to the item above, we are of the view that traffic throttled due to exceeding non-functional requirements does not constitute a refusal to disclose and would not be in scope for record keeping an reporting as a refusal to disclose. Throttled traffic is a reported measurement in the Get Metrics API. Please confirm in writing. | Throttled traffic due to exceeding the non-functional requirements would constitute a refusal to disclose for the purposes of reporting under rule 9.4. It would also be considered a rejection in the rejection count metrics, noting that this applies to authenticated APIs (not public APIs). |
| Q&A | Hi, ANZ has the following question, the rules state that a closed account’s transaction data (limited range) must be shared if the account has been closed within the last 24 months. The rules have not specifically stated this 24 month requirement for account information (i.e. Account balance and details). Our assumption is that this same rule should apply for sharing a closed account’s account information. Could you please validate these assumptions? | Any sharing requests on a closed account must be made within 24 months of the account closing |
| Q&A | When will the CDS Comparison demo app be upgraded to support version 2 of the product apis? |The Banking Comparator Tool currently supports preferred for x-v value and minimal for x-min-v value.|
| Q&A | If we add another participant api link on the CDS Comparison tool, will it be visible to all other site users? or just temporarily added to the person who has done it? | If you add this in your own browser, it is only viewable to yourself. However, you can either raise an issue or pull request in the Banking Product Comparator tool repo. |
| Q&A | Clause 2.1 of Schedule 3 of the Rules outlines that in order to be considered an eligible CDR consumer, a person must (amongst other things) have an account with a data holder that is “set up in such a way that it can be accessed online”.  If a consumer has a temporary block status applied to their online banking access (e.g., because of suspected fraud activity), they will be temporarily unable to access their account online. We seek confirmation that in the event a consumer has a temporary block on their account, that this by itself would not result in the consumer no longer being an eligible CDR consumer? | <p>We are interested in understanding how temporary blocks work, and if a temporary block impacts a consumer’s ability to access their online banking entirely, just at the account level, or both depending on the circumstance.</p> <p>Also interested in how common blocking accounts is as a risk-mitigation strategy. </p> |
| Q&A | To add to the question regarding the revocation of joint account elections,  when we need to stop sharing, should we also revoke affected consents? |<p>Revoking a joint account election means CDR data on the joint account must not be disclosed (see rule 4.3(1)(b)(i)). However, it does not revoke any existing consents or authorisations. </p> <p> For example, Anna is sharing a joint account and an account in her name alone with an ADR. If the joint account election is revoked (whether by Anna or by the other joint account holder), the data holder should no longer share data on the joint account, but should continue to share data on the account in Anna’s name alone. Anna’s consent and  authorisation are not disturbed by the revocation of the joint account election. </p> |
| Q&A |Can you confirm if and when the Product Reference Data ‘comparator’ website will support V2 of the product APIs ? Or more fully support multiple concurrent versions as per the issue 17?| Yes, the Product Comparator tool supports v2 of Product APIs |
| Q&A | with regard to closed accounts data sharing - what is the expectation for an account that was authorised for data sharing and is closed after sharing is initiated? should the sharing continue? | <p>If a consumer closes an account but remains ‘eligible’, sharing may continue on the closed account (assuming it was already authorised for data sharing), noting there may be no new data to collect post closure.</p> <p>If a consumer closes an account and no longer has an open account that is able to be accessed online with the data holder, the consumer ceases to be an ‘eligible’ consumer for the particular data holder and their authorisation is withdrawn (see rule 4.26(1)(b)). Therefore, the CDR data should not be disclosed. </p> |
| Q&A | <p>Will ADRs be requesting to Authorise scopes that are not in scope for non-majors in Phase 1?</p> <ul>The following authorisation scopes are not “in-scope” for non-majors in Phase 1 <ul> <li>Common:customer:detail:read</li> <li>Bank:regular_payments:read</li> <li>Bank:payees:read</li> </ul>| Covered in [Issue 243](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/243) and [CDR - 117](https://github.com/cdr-register/register/issues/117) |
| Q&A | Also, would each blocked/suspended account (for example 3 blocked accounts not disclosed in Get Accounts response) be considered a separate refusal from a reporting perspective? | It is expected that each blocked/suspended account would be counted as a separate refusal to disclose for the purposes of reporting. |
| Q&A | If we have submitted questions via the email address will we receive a reply via email or are these only addressed via the minutes? | All answers are posted on the GitHub Minutes |
| Q&A | question about consent from guarantors. if an account(individual or joint) has a guarantor that is required to sign, will this account be ineligible for data sharing? | <p>An eligible consumer can make data sharing requests.</p> <p>Where a consumer is eligible to make sharing requests, they can share data in relation to accounts held in their name alone or accounts for which they are a joint account holder (subject to the JAMS rules).</p> <p>An eligible customer that holds an account in their name alone is able to share data on that account even if the account is guaranteed by someone else.  As the guarantor is not an account holder of the account, under the current rules, the guarantor could not share data from that account. </p> |
| Q&A |  One of our members asked if there is a reference library for Product Reference Data anywhere? Do you know if one exists? | Please review the Standards here: [GET Products](https://consumerdatastandardsaustralia.github.io/standards/#get-products) |
| Q&A | <p>Background for the question:</p> <p>When opening a new Joint account, the bank enables customers to elect ‘either to sign’ or ‘both to sign’, and customers have the option to update this election at any time. <br> If a customer elects ‘Either to sign’; either of the joint account holders have the ability to individually manage the account to the full extend. This includes online access, view of all account details and transactions, making payments, setting up payees, change of product parameters, subscriptions, etc... <br> If a customer elects ‘Both to sign’; neither of the joint account holders have the ability to individually manage the account. Both joint account holders must provide instructions in order to operate and manage the joint account. </p> <p>Question</p> <p>Using a non-digital form of capturing the JAMS election, and adopting the “One to authorise” election process Under Rule 4.2(1)(a). Is it acceptable to treat all existing to bank joint account holders, whom have previously elected the ‘Either to sign’ option, as being automatically opted into using Open Banking services, without the need for an additional JAMS election? This in turn will enable Joint account holders to utilise Open banking services as soon as the service becomes available, without the need to create additional friction by introducing another election process in the authorisation flow. Please confirm if this is an acceptable outcome? </p> | <p> This policy decision has previously been consulted on and decided by the ACCC. Existing ‘either to sign’ or ‘both to sign’ may not be used to meet the JAMS election requirements. </p> <p> However, as the joint account management service is not required to be online, when opening new accounts, for example, joint account holders may make a joint account management election via a form. It must be made transparent to consumers that they are making an election about consumer data sharing under the consumer data right, which is distinct from the ability to make payments, set up payees etc. on the account. </p> |
| Q&A | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/262 | The policy intent is that both joint account holders must be ‘eligible’ (eligible is as defined in cl 2.1(2) of schedule 3). Therefore, in this scenario the joint account would not be able to be shared as one of the joint account holders is not ‘eligible’ given they do not have an open account that can be accessed online with the data holder. |
| Q&A | Clarification In regard to accreditation of and ADI or possible and Intermediary. The Guidelines make reference to certifications or assurances by a third party of CDR requirements such as Information technology and Disputes. Can an ISO 27000/1 Internal or external auditor or a PCI QSA provide the assurances? If so do they or an entities internal or external auditors require to have completed some additional training or certifications for CDR to prior to providing these or their existing qualifications accepted? | <p> An ISO 27001 certification does not meet the information security requirement for the unrestricted level of accreditation. </p> <p>The required assurance report must be prepared in accordance with the Australian Standard on Assurance Engagements (ASAE) 3150 Assurance Engagement on Controls standard, or an accepted comparable standard, and must address all aspects of the information security obligation and control requirements specified at Schedule 2 of the Consumer Data Right Rules. ASAE 3150 is an Australian method of auditing and reporting. </p> <ul>The following are accepted comparable standards for assurance reports:</ul> <li>ASAE 3402 Assurance Reports on Controls at a Service Organisation</li> <li>the International Standard on Assurance Engagements (ISAE) 3000 series</li> <li>SOC1/SOC2 reports prepared in accordance with applicable Statement on Standards for Attestation Engagements (SSAE) standards.</li> <ul> <p>When applying for accreditation, an applicant may seek to use an existing assurance report prepared in accordance with ASAE 3150, or one of the accepted comparable standards. However, the existing report must be no more than 6 months old at the time of submission of the accreditation application, and if it contains only partial coverage over the required controls in Schedule 2 while require certain treatment for acceptance. </p> <p>See our [Supplementary Accreditation Guidelines on Information Security](https://www.accc.gov.au/focus-areas/consumer-data-right-cdr-0/finalised-cdr-accreditation-guidelines) for further information on what is required. </p> |



## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Energy & Banking

## Presentation
* New Knowledge Base for Questions and Answers 
* URL: [CDR Support](https://cdr-support.zendesk.com/hc/en-us)
* Initial goal is to capture the questions and answers, make these searchable, discover-able('support' bubble) and traceable.

**ACTION** For all new Pre-submitted questions for the Data Holder Call to be submitted to this address: support@cdr-support.zendesk.com 

**ACTION** For anyone with ideas, feedback or would like to contribute to the Knowledge base, hit the contact email up above or directly to jarryd.judd@consumerdatastandards.gov.au - we'd love your input and ideas to make this useful for everyone!

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Currently received pre-submitted questions:

| \# | Question | Answer |
| :-- | :-- | :-- |
| \#1 | Can the ACCC please comment on the expected call volumes for the metrics endpoint? Specifically, we are interested in how often it is going to be called. | CDR Register will call DHs once per day, around 5:00AM AEST, every day. Adhoc calls may be required however this would be infrequent and would not occur en masse. |
| \#2 | <ol>Q. Page 108 of the CX Guidelines provides that DH should indicate the 'status of consent' as (Active, Withdrawn, Expired and Once off), we understand under the ‘Active’ category it will need to show ‘Paused’ or ‘Interrupted’ consents. Although we understand the scenario in which a consent (which is in Active state) can be paused by DH at its discretion e.g. in the event of suspicious activity. Please explain in detail the following: <ol> <li>How does Pause/Interrupted need to be displayed on the Dashboard to execute this and where? </li> <li>Can the Consumer pause/unpause the consent or is it only for DH admin to manage pause/unpause? </li> <li>If the consent is paused what are the error codes and explanation to be provided to ADR for not sharing the data in pause situation </li> <li>Does Consumer/ADR need to be notified that consent was paused by DH. </li> <br> <p> These are not properly understood in the industry and need to be explained in details with examples of the screen added in the CX Guidelines on page 108 under the Data Holder – Manage Authorisation Dashboard </p> </ol> | - |

# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |
| \#1 | - | - |


**Other business**
* TBA

### Appendices
* TBA

## Next Steps
* TBA