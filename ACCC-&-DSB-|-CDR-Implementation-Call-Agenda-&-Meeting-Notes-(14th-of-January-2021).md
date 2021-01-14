## ACCC & DSB | CDR Implementation Call Agenda & Meeting Notes (14th of January 2021)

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
1. [Q&A](#qa)
1. Any other business

**Meeting notes**
* [Meeting Notes](#notes)
* [Next steps](#next-steps)

## Introductions
* 5 min will be allowed for participants to join the call.

### Recording
The Consumer Data Right Implementation Calls are recorded for note taking purposes.   All recordings are kept securely, as are the transcripts which may be made from them.  No identifying material shall be provided without the participant's consent.  Participants may contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.<br>We pay our respects to Elders past, present and emerging, and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

## Updates

| Type | Topic | Update |
| :-- | :-- | :-- |
| Standards | Version 1.5.1 Published | Link to change log [here](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.5.1.html#v1-5-1-release-notes) |
| Standards | Version 1.6.0 Drafted | Link to Project Board with proposed changes[here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/8) |
| Standards | Version 1.7.0 Proposed | Link to Project Board with proposed changes[here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/9) |
| Maintenance | 5th Maintenance Iteration has wrapped up for 2020 | List of scope and agenda(s) can be found [here](https://github.com/ConsumerDataStandardsAustralia/standards/issues/138) |
| DSB Newsletter | To subscribe to DSB Newsletter | Link [here](https://csiro.us18.list-manage.com/subscribe?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906) |
| ACCC Newsletter | To subscribe to ACCC Newsletter| Link [here](https://www.accc.gov.au/focus-areas/consumer-data-right-cdr-0) |
| End of Year | Winners of the survey: 10th of December 2020 (52.3%), through to the 14th of January 2021 (76.5%) | We will keep everyone updated on the plan for over the Seasonal Break |
| Events | Workshop to be announced in the next fortnight on Data Conventions<br>The Data Standards Body have published a draft of PROPOSED Data Conventions<br> We would like feedback and insight from the community | The Conventions main article can be found here: [CDR Support Portal - Conventions](https://cdr-support.zendesk.com/hc/en-us/articles/900003302086-Conventions) |
| Events | DSB Data Quality Workshop 02 : Data Conventions | Register here on [Eventbrite](https://www.eventbrite.com.au/e/dsb-data-quality-workshop-02-data-conventions-tickets-126008289185) |
| Feature | Articles changed/ published in the last seven days | [CDR Support Portal](https://cdr-support.zendesk.com/hc/en-us/articles/900004493303-Articles-changed-in-last-7-days) |

## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces

| Organisation| Stream | Member |
| :-- | :-- | :-- |
| ACCC | Rules | Andrew Breeze |
| ACCC | CDR Register (Technical) | Ivan Hosgood |
| DSB | CX Standards | Michael Palmyre |
| DSB | Technical Standards - Banking | Mark Verstege |
| DSB | Technical Standards - Energy & Engineering | James Bligh |

## Presentation
Paul Franklin of the ACCC will give an overview of the recent package of rules made on 22 December 2020, and share some thoughts on next steps for the CDR in 2021.

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Current received pre-submitted questions:

### Answer provided

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 48 | Under the Privacy Safeguard 12, one of the corrective actions to be taken is to include a “qualifying statement” with the CDR data.  The privacy safeguard guidelines state: <br>“CDR Rule 7.15 requires an entity that receives a correction request to either:<br>• correct the CDR data, or <br>• both:<br>o include a qualifying statement with the data to ensure that, having regard to the purpose for which it is held, the data is accurate, up to date, complete and not misleading, and <br>o where practicable, attach an electronic link to a digital record of the data in such a way that the statement will be apparent to any users of the data.” <br> What is the mechanism by which a data holder can correct data to the data recipients? <br> If by API: <br> Is there any mechanism in the standards to describe such a correction, and, contain the electronic link? <br> If the sharing arrangement was one-off, how should the correction be sent to the Recipient? <br> If the sharing arrangement is recurring, should the corrected record be included in the next bulk refresh/access. <br> How does the recipient know that the record is a correction? <br> If by an out of bands means: <br> What means are acceptable (letter, email, other)? <br> How does the data holder gain access to this mean (eg email address)?  Is it in the registry? <br> How could corrected personal data be sent safely by an out of bands means? | [CDR Support Portal Article](https://cdr-support.zendesk.com/hc/en-us/articles/900004795243-Note-on-privacy-safeguard-11-) |
| 338 | Im sure this has been asked before but I cant find relevant answer. Under PSG 11 and Rule 7.10 d) ii) a CDR participant must disclose corrected data if requested by the CDR Consumer. <br>How do the Data Standards support this being achieved. I do not believe there is any mechanism to tell the ADR that previously disclosed data has changed. | [CDR Support Portal Article](https://cdr-support.zendesk.com/hc/en-us/articles/900004795243-Note-on-privacy-safeguard-11-) |
| 419 | Is the account.openStatus attribute of GetAccounts API is supposed to be used for determining eligibility of accounts statuses for Consent flow, such as all accounts that are marked as 'Open' are expected to be available to Customers when they reach Consent flow? Expanding from this, does it mean that only those accounts can be marked as 'Open' which are 'set up in such a way that it can be accessed online'? | the openStatus relates to whether the account is open and can be transacted on, or has been closed by the customer/bank. It is not supposed to be an exhaustive representations of the account lifecycle each bank uses for their accounts (e.g. frozen or suspended). <br> Closed accounts are eligible accounts that should be shown in the consent flow's Account Selection step. Part 3.2 (4) of the Rules lays out the eligibility conditions for closed accounts and related data. Please note there are also phasing considerations for banks listed in Division 6.2 related to closed accounts. <br> Related KB articles: <br>  - https://cdr-support.zendesk.com/hc/en-us/articles/900004434743-Offline-accounts <br>  - https://cdr-support.zendesk.com/hc/en-us/articles/900003831546-Consent-on-closed-accounts <br>  - https://cdr-support.zendesk.com/hc/en-us/articles/900002843943-Expected-API-Behaviour-for-Closed-Accounts |
| 421 | What is the order of precedence of following scenarios, when deciding the correct error response? <br>- expired/invalid access token
- expired/invalid/revoked consent <br> - invalid SP status (Inactive, Removed) <br> - invalid ADR status (Suspended, Revoked, Surrendered)|  this is not defined by the data standards and is implementation specific. That said, it would make sense to consider coarse-grained errors first (e.g. validate the ADR status before the SP status, or validate the AT is valid before validating consent). |
| 422 | I would like to clarify the CDR error codes for following 2 scenarios <br> 1. the value sent as "product-category" query parameter is not a valid product category according to CDS specification (AU.CDR.FieldType.Invalid.Field ?) <br> 2. the value sent as "product-category" query parameter is a valid product category according to CDS specification, but it is not offered by the DH at the moment (AU.CDR.Invalid.Field ?) | If the value provided is not a valid value for a well-defined enumeration, then the HTTP status code would be 400 (Bad Request) because "request has malformed, missing or non-compliant JSON body or URL parameters". <br>If the value _is_ a valid enumeration value however the bank does not support that value, a 422 (Unprocessable Entity) would be most reasonable because "the request was well formed but was unable to be processed due to business logic specific to the request". |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |


### Response pending

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 107 |  | Answer in progress |
| 139 |  | Answer in progress |
| 174 |  | Answer in progress |
| 189 |  | Answer in progress |
| 196 |  | Answer in progress |
| 203 |  | Answer in progress |
| 209 |  | Answer in progress |
| 214 |  | Answer in progress |
| 221 |  | Answer in progress |
| 225 |  | Answer in progress |
| 232 |  | Answer in progress |
| 244 |  | Answer in progress |
| 250 |  | Answer in progress |
| 256 |  | Answer in progress |
| 257 |  | Answer in progress |
| 259 |  | Answer in progress |
| 261 |  | Answer in progress |
| 263 |  | Answer in progress |
| 265 |  | Answer in progress |
| 268 |  | Answer in progress |
| 283 |  | Answer in progress |
| 290 |  | Answer in progress |
| 291 |  | Answer in progress |
| 292 |  | Answer in progress |
| 293 |  | Answer in progress |
| 299 |  | Answer in progress |
| 301 |  | Answer in progress |
| 303 |  | Answer in progress |
| 308 |  | Answer in progress |
| 310 |  | Answer in progress |
| 311 |  | Answer in progress |
| 312 |  | Answer in progress |
| 318 |  | Answer in progress |
| 319 |  | Answer in progress |
| 321 |  | Answer in progress |
| 323 |  | Answer in progress |
| 324 |  | Answer in progress |
| 329 |  | Answer in progress |
| 331 |  | Answer in progress |
| 333 |  | Answer in progress |
| 334 |  | Answer in progress |
| 335 |  | Answer in progress |
| 336 |  | Answer in progress |
| 337 |  | Answer in progress |
| 338 |  | Answer in progress |
| 339 |  | Answer in progress |
| 340 |  | Answer in progress |
| 341 |  | Answer in progress |
| 346 |  | Answer in progress |
| 347 |  | Answer in progress |
| 350 |  | Answer in progress |
| 351 |  | Answer in progress |

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


# Useful Links

| Type | Organisation | Note | Link |
| :-- | :-- | :-- |
| Rules | ACCC |  |


