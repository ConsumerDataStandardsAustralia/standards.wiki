## ACCC & DSB | CDR Implementation Call Agenda & Meeting Notes (11th of March 2021)

**When:** Weekly every Thursday at 3pm-4.30pm AEDT  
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

***

# Agenda
1. [Introductions](#introductions)
1. [Actions](#actions)
1. [CDR Stream updates](#cdr-stream-updates)
1. [Presentation](#presentation)
1. [Q&A](#qa)
1. Any other business

## Introductions
* 5 min will be allowed for participants to join the call.

### Recording
The Consumer Data Right Implementation Calls are recorded for note taking purposes.   All recordings are kept securely, as are the transcripts which may be made from them.  No identifying material shall be provided without the participant's consent.  Participants may contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.<br>We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

## Updates

| Type | Topic | Update |
| :-- | :-- | :-- |
| Standards | Version 1.7.0 Published | Link to change log [here](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.7.0.html#v1-7-0-release-notess) |
| Maintenance | 6th Maintenance Iteration underway for 2021 | Read about the [Maintenance Iteration](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance) - If you would like to join these please reach out to contact@consumerdatastandards.gov.au |
| Maintenance | Decision Proposal 161 - Banking Maintenance Iteration 6 | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/161) |
| DSB Newsletter | To subscribe to DSB Newsletter | Link [here](https://csiro.us18.list-manage.com/subscribe?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906) |
| ACCC Newsletter | To subscribe to ACCC Newsletter| Link [here](https://www.accc.gov.au/media/subscriptions/consumer-data-right-updates) |
| ACCC Newsletter | 3rd of March 2021 Edition | View in browser [here](https://mailchi.mp/accc.gov.au/consumer-data-right-newsletter-3-march-2021)
| DSB Newsletter | 5th of March 2021 Edition | View in browser [here](https://consumerdatastandards.gov.au/2021/03/dsb-end-of-week-wrap-up-5th-of-march/) |
| Consultations | Decision Proposal 160 - CX Standards <br> This is a placeholder issue for consultation on CX Standards for non-individual consumers, business partnerships, and secondary users. <br> This proposal is not yet ready for publication. This placeholder issue has been opened to gather initial community commentary on the scope and content of the proposal. <br> While the intention is for this consultation to focus on the relevant items raised in Noting Paper 157*, the DSB encourages feedback on any additional CX Standards and CX Guidelines that the community views as required for the purposes of non-individual consumers, business partnerships, and secondary users. <br> *Items 12-14. Item 16 on secondary user withdrawal standards will be dealt with separately. - Non-individual Consumers - Business Partnerships - Secondary users | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/160) |
| Consultation | Decision Proposal 162 - CX Standards, Joint Accounts, Authorisation Flow | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/162) |
| Consultation | Decision Proposal 164 - Endpoint Metrics | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/164) |
| Consultation | Decision Proposal 165 - Brand aware metrics | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/165) |
| Consultation | Decision Proposal 166 - CX metrics for Data Holders | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/166) |
| Consultation | Decision Proposal 167 - Direct to consumer | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/167) |
| Consultation | Decision Proposal 168 - Separate Consents, Authorisation Withdrawal | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/168) |
| Consultation | Noting Paper - White Label Conventions | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/169) |
| CDR Support Portal | Article Updated on Sample List of CTS Test Scenarios | [CDR Support Portal Article](https://cdr-support.zendesk.com/hc/en-us/articles/900004178766-Sample-list-of-CTS-test-scenarios)


## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces

| Organisation| Stream | Member |
| :-- | :-- | :-- |
| ACCC | CDR Register (Technical) | Ivan Hosgood & Elizabeth Arnold |
| ACCC | Onboarding | Chantelle Demian |
| DSB | CX Standards | Michael Palmyre |
| DSB | Technical Standards - Banking | Mark Verstege |
| DSB | Technical Standards - Energy & Engineering | James Bligh |

## Presentation
No presentation this week.


## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Current received pre-submitted questions:

### Answer provided

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 531 | Please refer to the attached document (not included here on Github) for more details, but in summary we would like to know if we can replace the certificate thumbprint with certificate serial number (and/or issuer) during HoK token confirmation. | The upstream standards (OAuth 2.0 Mutual TLS Client Authentication and Certificate Bound Access Tokens: https://tools.ietf.org/html/rfc8705) states the following: <br> When access tokens are represented as JSON Web Tokens (JWT)[RFC7519], the certificate hash information SHOULD be represented using the x5t#S256 confirmation method member defined herein. <br>There has been no rationale to deviate from this and it is expected data holders will use this method. |
| 560|  Can you please advise if the CTS tool is expected to be connected to an organisation’s production or non-production environment to run the tests? I understand the documentation states that the solution needs to be production ready, however wanted to get confirmation on the expectation when running these tests.  |  Participants can connect any environment to the CTS for the purpose of testing, production or any lower environment.  |
|  600|  Does that mean "infosecBaseUri" will serve base-path for both public (TLS) and private (mTLS) URLs ?<br.>Public (TLS) URLs:
- OpenID Provider Configuration End Point
- Authorisation End Point
- etc.,

Private (mTLS) URLs:
- Token End Point
- UserInfo End Point|  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


### Response pending

Updating the table below - if your question/ ticket has not received a response yet the team continues to work on a response. We do apologise for the delay on some tickets, the teams are doing their best to get to everyone's questions.

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
|  |  |  |

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## Useful Links

| Organisation | Description | Link |
| :-- | :-- | :-- |
| OAIC | Main landing page for the Office of the Australian Information Commissioner and the Consumer Data Right  | [Link](https://www.oaic.gov.au/consumer-data-right/) |
| DSB | CX Artefacts - The CX Guidelines provide optional examples of key requirements and recommendations to help organisations build best practice consent models. CDR Participants should also refer to the CDR Rules, data standards, and privacy guidelines for a complete view of obligations to facilitate compliance.  | [Link](https://www.notion.so/Consumer-Experience-Standards-and-Guidelines-dffe42d39d4942c5b4f2c7612ba4f6e0) |
| DSB | Consumer Data Standards Main Page -  | [Link](https://consumerdatastandards.gov.au/) |
| DSB | The Consumer Data Standards - The technical standards for the Consumer Data Right | [Link](https://consumerdatastandardsaustralia.github.io/standards/#introduction) |
| DSB | The Banking Product Comparator - a demonstration of Product Reference Data from Data Holders as part of the Consumer Data Right | [Link](https://consumerdatastandardsaustralia.github.io/banking-products-comparator/) |
| ACCC & DSB | The Consumer Data Right Support Portal <br> Knowledge base for the Consumer Data Right covering Rules through to Technical articles and questions | [Link](https://cdr-support.zendesk.com/hc/en-us) |
| ACCC | ACCC Main focus area/ landing page for the Consumer Data Right | [Link](https://www.accc.gov.au/focus-areas/consumer-data-right-cdr-0) |
| ACCC | Register Standards | []() |
| ACCC | Consumer Data Right - Main Portal | []() |
