## ACCC & DSB | CDR Implementation Call Agenda & Meeting Notes (15th of October 2020)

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
1. [Actions](#actions)
1. [CDR Stream updates](#cdr-stream-updates)
1. [Q&A](#qa)
1. Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#next-steps)

## Introductions
* 5 min will be allowed for participants to join the call.

### Recording


### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.<br>We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

## Actions

| Type | Topic | Update |
| :-- | :-- | :-- |
| Standards 1.5.1 | Published | Link to change log [here](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.5.1.html#v1-5-1-release-notes) |
| Maintenance | 5th Maintenance Iteration underway | List of scope and agenda(s) can be found [here](https://github.com/ConsumerDataStandardsAustralia/standards/issues/138) |
| Maintenance | Next week's 5th Maintenance call will be moved to 2pm AEDT Thursday 15th of October 2020,originaly scheduled for 2pm AEDT Wednesday 14th of October 2020 | Community to take note, update to invite to be sent shortly | 
| DSB Newsletter | To subscribe to DSB Newsletter | Link [here](https://csiro.us18.list-manage.com/subscribe?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906) |
| ACCC Newsletter | To subscribe to ACCC Newsletter| Link [here](https://www.accc.gov.au/focus-areas/consumer-data-right-cdr-0) |
| Banking Product Comparator | For who wish to publish their endpoints on the [Banking Product Comparator Tool](https://consumerdatastandardsaustralia.github.io/banking-products-comparator/) we have put together some tips and simple instructions to get you going | Check out the guide here at the [CDR Support Portal](https://cdr-support.zendesk.com/hc/en-us/articles/900002933263) |
| Request for clarification | These are to be moved to the CDR Support Portal from Consumer Data Standards Maintenance GitHub | Current requests will be answered and closed out, for new requests - we ask you raise these via the form [here](https://cdr-support.zendesk.com/hc/en-us/requests/new) or via email to support@cdr-support.zendesk.com |

## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Banking
* DSB Technical Standards - Energy & Engineering

## Presentation
CDR On-boarding Guidance  <br />
Overview of the recently published draft CDR On-boarding Guide and feedback approach <br />
Presented by David Franzmann (ACCC)<br />
Slides can be found [here](https://consumerdatastandards.gov.au/on-boarding-guide-cdr-implementation-call-15-10-20-v1-0/)


## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Current received pre-submitted questions:

### Response pending

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 173 | Appreciate if we could get some answers to these github issues.<br>[Expectations when a consumer closes their account/relationship with an ADR](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/293) <br>[Issue 313](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/313) | Taken on notice |
| 177 | Hi – Just looking for an update on the required approach for use of ADR/brand/software product names and logos as requested through these issues.  As the non-majors progress their builds it is becoming increasingly important to have direction on this to ensure consistency across the ecosystem. <br>https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/222 <br>https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/296 | Taken on notice |
| 189 | I have been unable to find guidance on when a CDR Policy must be made available by Data Holders. A literal reading of the regulation would suggest that it should be made available as soon as any data sharing occurred (i.e 1 October for most data holders). However, the vast majority of a typical CDR Policy is only relevant for customer data sharing. Can you confirm that a Data Holder does not need to provide a CDR Policy until they begin customer data sharing?| Taken on notice |
| 190 | I am seeking guidance on how "wholesale" products are handled in the CDR. In this context I'm talking about products that are sold via alternative channels, but branded by the Data Holder. Examples would be term deposits sold through marketplaces such as Australian Money Market or Cashworkz, or loans sold through brokers. In these cases, the terms and conditions may differ from directly sold retail products. As the channels are generally not ADIs and therefore not Data Holders, I would assume any obligations would fall back on the product originating ADI. It's unclear if these products are "publicly available" under the CDR definitions as they are not sold directly by the ADIs concerned. Additionally, the terms and conditions can vary across the re-sellers and so if required, how should they be exposed in the PRD APIs? A separate entry for each re-seller, or a generic entry with, for example, no rates given? Any additional guidance around "wholesale" products sold through alternate channels would be appreciated. Thanks.| Taken on notice |
| 192 | We, are looking for clarity on requirements that are compulsory for account & transaction data on Phase 1 & 2 products, specifically for joint accounts. We understand that ACCC provided the Joint Account Guidance where scenarios are outlined. The question we have is on the status of Joint Account Guidance document – are the requirements derived from this document compulsory to implement, or only suggested but not compulsory? Specifically the next two requirements – are they compulsory to implement for account & transaction data on Phase 1 & 2 products release: <br>1.	‘Pause’ via JAMS (Scenario 4a & b) <br>If one of Joint Account Holders removes an election via JAMS for an account that is already in an active sharing arrangement with 3rd party, authorisation should not be withdrawn, but the data sharing for that account should be stopped. Removal of election via JAMS for joint account does not cause removal of this account from authorisation. It only caused the data sharing to stop for this account. <br>2.	Resume via JAMS (Scenario 4c & 7) <br>After the requirement above, if both Joint Account Holders elect though JAMS for this same joint account that is ‘paused’ in an active sharing arrangement to be shared back (meaning this account is marked back as ‘available for data sharing’), the data sharing should continue as this account was never removed from authorisation in the first place. | Taken on notice |
| 195 | Could you please provide clarity about what “a product that is publicly offered” (under the ACCC CDR Rules) and “products that are currently openly offered to the market” (under the CDR Standards for Banking APIs) means when it comes to sharing required PRD. Specifically, if a phase 1 product is currently only offered by direct invitation to existing customers (i.e. not through online application channels), is PRD required to be shared? | Taken on notice |
| 196 | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/329 <br> https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/330 | Taken on notice |
| 202 |Seeking clarification on withdrawal of authorization at the Data Holder end. <br>Is the Data Holder mandated to provide an alternative for authorization withdrawal beyond the Consumer dashboard?<br>The rules (shown below at the end of this email) states two options using the "or" keyword implying that one or the other is adequate.<br>I would be well within the guidelines by providing this capability only in the Consumer dashboard.<br> However, I was wondering what if the Consumer Dashboard channel (say Internet Banking has an outage (not a common occurrence these days, however, we have seen these issues in the past).  Also, Internet Banking can have scheduled maintenance say for 5-6 hours (e.g once a year scheduled maintenance), and if the consumer wants to withdraw authorization during this period they would be inconvenienced.<br>Would love to hear comments and thoughts from the experts at Data61 and ACCC.<br>The rules state the following:<br>4.25  Withdrawal of authorisation to disclose CDR data and notification<br>	(1)	The CDR consumer who gave, to a data holder, an authorisation to disclose particular CDR data to an accredited person may withdraw the authorisation at any time:<br>	(a)	by using the data holder’s consumer dashboard; or<br>	(b)	by using a simple alternative method of communication to be made available by the data holder for that purpose | Taken on notice |
| 204 | Clarification on Data holder providing link to CDR policy: This question relates to Part 7 – Rules relating to privacy safeguards, section 7.2.1.<br>According to this rule, a Data Holder (DH) will need to include details of the complaints process on the Consumer Data Right (CDR) policy..<br>The question is at which stage (wireframe) is the CDR policy expected to be shown on Data holder side. <br>As per the CX guidelines, the CDR policy is only visible on the Data recipient Consumer dashboard as attached. | Taken on notice |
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



### Answer provided

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |



# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


**Other business**
* TBA

### Appendices
* TBA

## Next Steps
* TBA