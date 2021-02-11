## ACCC & DSB | CDR Implementation Call Agenda & Meeting Notes (11th of February 2021)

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
| News | Introduction and update from Treasury | Update from Kate O'Rourke, First Assistance Secretary |
| Standards | Version 1.6.0 Published | Link to change log [here](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.6.0.html#v1-6-0-release-notes) |
| Standards | Version 1.7.0 Proposed | Link to Project Board with proposed changes [here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/9) |
| Maintenance | 6th Maintenance Iteration planned for 2021 | Read about the [Maintenance Iteration](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance) - If you would like to join these please reach out to contact@consumerdatastandards.gov.au |
| DSB Newsletter | To subscribe to DSB Newsletter | Link [here](https://csiro.us18.list-manage.com/subscribe?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906) |
| ACCC Newsletter | To subscribe to ACCC Newsletter| Link [here](https://www.accc.gov.au/media/subscriptions/consumer-data-right-updates) |
| ACCC Newsletter | 29th of January 2021 Edition | View in browser [here](https://mailchi.mp/accc.gov.au/consumer-data-right-newsletter-29-january-2021)
| DSB Newsletter | 29th of January 2021 Edition | View in browser [here](https://consumerdatastandards.gov.au/2021/01/dsb-end-of-week-wrap-up-29th-of-january/) |
| Consultations | Decision Proposal 149 - Energy Draft Feedback Cycle 1 <br> Feedback is now open on any issue related to draft. This thread will remain open until February 12th 2021. At that time proposed changes will be incorporated and a second consultation cycle will commence. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/149) |
| Consultations | Decision Proposal 153 - Technical Standards Changes to Accommodate V2 Rules <br> This decision proposal contains a review of the amendments to the CDR rules published on the 23rd of December 2020 to identify changes to the technical CDR standards. This includes the API standards, high level standards and the information security profile. This decision proposal does not cover consumer experience standards or guidelines which will be addressed separately. <br> This thread will remain open until February 19th 2021. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/153) |
| Consultations | Decision Proposal 154 - Enhanced Error Handling: Error Code Payload Structure and Transition Arrangements <br> This decision proposal is seeking to address the list of transition arrangements and payload changes to support standardised error codes across the CDR ecosystem. <br> Feedback is planned to be closed on 19th February 2021. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/154) |
| Consultations | Decision Proposal 155 - Enhanced Error Handling: Error Code Catalogue <br> This decision proposal is seeking to address the list of standardised error codes and HTTP status codes for error handling across the CDR ecosystem. <br> Feedback is planned to be closed on 19th February 2021. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/155) |
| Consultations | Decision Proposal 156 - Enhanced Error Handling: Custom Error Code Discovery Service <br> This decision proposal is seeking to address how participants — particularly ADRs — may discover custom error codes not covered by the standardised error code catalogue are used by servers where commercial / voluntary extensions to the core CDR APIs are offered. <br> Feedback is planned to be closed on 19th February 2021. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/156) |
| Consultations | Noting Paper 157 - CX Standards Arising from v2 Rules. <br> This noting paper outlines the anticipated Consumer Experience Data Standards changes arising from the v2 rules being made on 23rd December 2020. <br> Feedback is now open on this noting paper. Feedback is planned to be closed on Friday 12th February, 2021. | [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/157) |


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
No presentation this week.


## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:support@cdr-support.zendesk.com).

Current received pre-submitted questions:

### Answer provided

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 336 | What is the intended usage of server v/s client certificate, from a data recipients perspective? <br> For a data recipient, during communication(server to server API) with data holder or registry should we use client or server certificate? <br> Also data recipient needs to host the jwks and revoke end points. In this case do these end points need to support two-way SSL(MATLS)? What is the type of certificate to be used here? | **Question**: What is the intended usage of server v/s client certificate, from a data recipients perspective? <br> **Answer**: Client certificates are used when calling MTLS protected endpoints hosted by either Data Holders or the CDR Register. <br> Please refer to: <br>1.  The Endpoints section of the Consumer Data Standards: https://consumerdatastandardsaustralia.github.io/standards/#end-points <br> 2. The Register APIs section of the CDR Register Design: https://cdr-register.github.io/register/#consumer-data-right-cdr-register-apis <br> **Question**:  For a data recipient, during communication(server to server API) with data holder or registry should we use client or server certificate? <br> **Answer**: The Client certificate. Please look at my first answer in this list. <br> **Question**: Also data recipient needs to host the jwks and revoke end points. In this case do these end points need to support two-way SSL(MATLS)? What is the type of certificate to be used here? <br> **Answer**: No. Again, please again refer to the endpoints section of the Consumer Data Standards as it is specified there. TLS endpoints can be protected with either public or ACCC CA issued server certificates.  |
| 384 |  | So it is mentioned in the article that providers can perform the collection on behalf of a principal - so we would like to confirm at a high level how this will be supported by the CDR register. Currently it is our understanding based on the existing CDR documentation that registration and authentication for the software product with the CDR register is tied to the Data Recipient's brand ID so collection on behalf of principals is not supported in its current state?


No this is not correct. The registration process is tied to the software product id. This is not changed by the introduction of the collection arrangement. Instead, the Provider will be positioned to manage the software product on behalf of the Principal and therefore collect consumer data on behalf of the Principal.

1. How will this affect the initial dynamic client registration process with the data holders? What changes will be required in the requests we send for the Dynamic Client Registration? Will the client ID returned in the response be for the Software Product or would it be for the Data Recipient itself?


It won't. Dynamic Client Registration is always in the context of the Software Product registering with a Data Holder Brand. This position does not change. The client ID returned by the Data Holder brand will be for the software product. Please refer to the [Dynamic Client Registration](https://cdr-register.github.io/register/#dynamic-client-registration) section of the CDR Design.


2. Will the following scenario be possible under the aforementioned collection arrangement: where the Principal (as a Accredited person) has its own Software Product and for which it is registered with CDR and Data Holder to establish consent as part of the collection arrangement. Principal collects the consent from the own Software Product.
The Principal software product passes the consent details to the provider software product(in the collection agreement) only for data retrievals from the data holder on behalf of the Principal. And if so how would initial established consent by the Principal be associated together with the CDR data collection by the Provider? Would it be via the same Software Product ID provided for both initial registration and through the authentication with the Data Holder?



The collection arrangement is not executed by the Provider having their own software product. As described above, the Provider is managing the software product on behalf of the Principal. Any software products that the Provider has in the ecosystem are not utilised as part of the collection arrangement.

V1.3.0 of the CDR Register design adds functionality which allows the retrieval of an SSA from the CDR Register, using authentication at the software product level as well as the data recipient brand level. This is key as it allows us to define the access control of which software products the Principal can allocate to the Provider. This increases the types of models supported in the ecosystem. To repeat comments above, this new functionality does not impact the Dynamic Client Registration process.  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


### Response pending

Updating the table belwo - if your question/ ticket has not received a response yet the team continues to work on a response. We do apologise for the delay on some tickets, the teams are doing their best to get to everyone's questions.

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
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
