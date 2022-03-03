
![CDR Implementation Call Banner](https://consumerdatastandards.gov.au/sites/consumerdatastandards.gov.au/files/2022-02/20220201_dsb_cdrImplementationCall.png)

## Agenda & Meeting Notes

**When:** Weekly every Thursday at 3pm-4.30pm AEDT <br>
**Location:** WebEx, quick dial +61-2-9338-2221,,1650705270## 

**Meeting Details:**  

**Desktop or Mobile Devices**
https://treasuryau.webex.com/treasuryau/j.php?MTID=m9614a7c6166155d3d950a8999e437f9f
Once connected to your meeting remember to start your audio and video  
Please mute when you are not speaking.  

**Video Conferencing (VC) Rooms**  
Use the remote control or touch panel and dial the number indicated below:  
External VC Room: 1650705270@webex.com

**Phones - AUDIO ONLY**
* Primary Australia: +61-2-9338-2221 
* Quick Dial: +61-2-9338-2221,,1650705270## 
* Other Global Numbers: https://treasuryau.webex.com/cmp3300/webcomponents/widget/globalcallin/globalcallin.do?MTID=m311f46c87a3ab9ae5335a6c0ea431da4&MTID=m311f46c87a3ab9ae5335a6c0ea431da4&MTID=m311f46c87a3ab9ae5335a6c0ea431da4&MTID=m311f46c87a3ab9ae5335a6c0ea431da4&serviceType=MC&serviceType=MC&serviceType=MC&siteurl=treasuryau&siteurl=treasuryau&siteurl=treasuryau&apiname=globalcallin.php&apiname=globalcallin.php&apiname=globalcallin.php&rnd=6124483603&rnd=6124483603&rnd=6124483603&tollFree=0&tollFree=0&tollFree=0&ED=1403111402&ED=1403111402&ED=1403111402&needFilter=false&needFilter=false&needFilter=false&actappname=cmp3300&actappname=cmp3300&actname=/webcomponents/widget/globalcallin/gcnredirector.do&actname=/webcomponents/widget/globalcallin/gcnredirector.do&renewticket=0
* Meeting Number/Access Code: 165 070 5270  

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
| Standards | Version 1.16.0 Published | Link to change log [here](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.16.0.html) |
| Maintenance | DSB Maintenance Iteration 10: Agenda & Meeting Notes on 2nd of March 2022 | [Link to the agenda and minutes](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-10:-Agenda-&-Meeting-Notes-(02-March-2022)) |
| TSY Newsletter | To subscribe to TSY Newsletter | Link [here](https://treasury.us13.list-manage.com/subscribe?u=e54a19c87733c17ab89a2f684&id=170630ff88) |
| DSB Newsletter | To subscribe to DSB Newsletter | Link [here](https://consumerdatastandards.us18.list-manage.com/subscribe?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906) |
| TSY Newsletter | 16th of February 2022 | View in browser [here](https://mailchi.mp/efc6b592679a/consumer-data-right-newsletter-25-january-4949310) |
| DSB Newsletter | 25th of February 2022 | View in browser [here](https://consumerdatastandards.gov.au/2022/02/dsb-end-week-wrap-25th-february-2022) |
| Consultation | Normative Standards Review (2021) | No Close Date <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/203) | 
| Consultation | Decision Proposal 229 - CDR Participant Representation | Placeholder: no close date <br> [Link to consultation](https://github.com/ConsumerDataStandardsAustralia/standards/issues/229) |
| Action | Article on Token Expiry and mutability | Planned and in draft |
| Design Paper | Design Paper: Consumer Data Right Rules and Standards for the Telecommunications Sector | Link to [DSB GitHub](https://github.com/ConsumerDataStandardsAustralia/standards/issues/235) <br> Link to [Treasury page](https://treasury.gov.au/consultation/c2022-250645) |


## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their stream of work

| Organisation| Stream | Member |
| :-- | :-- | :-- |
| ACCC | CDR Register | Hopeson Chiao |
| ACCC | CTS | Andrea Gibney |
| DSB | CX Standards | Michael Palmyre |
| DSB | Technical Standards - Register | Ivan Hosgood |
| DSB | Technical Standards - Energy  | Hemang Rathod |
| DSB | Technical Standards - Banking | Mark Verstege |
| DSB | Technical Standards - Engineering | James Bligh |

## Presentation
None.


## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can submit questions outside of the CDR Implementation Call to the [CDR Support Portal](mailto:support@cdr-support.zendesk.com).

We are using Sli.do for Question and Answer.  Join our Q&A live here: https://www.sli.do/ Code: #169517

### Answer provided

The following table will be updated after the meeting.

| Ticket \# | Question | Answer |
| :-- | :-- | :-- |
| 1316 | As per CDS specs previous months availability metric description say "A maximum of twelve entries is required if available."  My understanding is that if previousMonths data is not available we don't have to include it in availability metrics response. For example, if we don't have data available before October 2021, our response will be as following:{  "currentMonth": 1.0,  "previousMonths": [    1.0,    0.98,    0.97  ]}Is my understanding correct? | Yes, this is correct. |
| 1321 | The standards provide some clear guidelines around payload conventions and the ability to extend payloads with proprietary properties, but doesn't seem to explicitly define standards nor mention the required behaviour when it comes to additional payload properties that aren't intended as proprietary extensions. <br> For example, if a payload response includes the following CommonPhoneNumber object with an additional, undocumented property of 'carrier' that does not meet the extensibility convention: <br>{  "isPreferred": true,  "purpose": "HOME",  "countryCode": "string",  "areaCode": string",  "number": "string",  "extension": "string",  "fullNumber": "string",  "carrier": "string"} <br> Is this payload considered valid? <br> What is the expected behaviour from both a DH and ADR point of view? <br> If it is deemed a valid object, then I would expect that the DH is OK to serve it up and ADRs should either use the additional property if they choose to or ignore it. <br> If it is deemed an invalid object, then I would expect the DH should treat it as a bug and rectify it, while ADRs should either ignore the additional property or reject the object as invalid. | The purpose of including the extensibility standards was specifically to provide a mechanism to safely including additional fields. <br> Adding additional outside of these rules would not be considered valid so no, the schema presented would not be compliant.  The reason for this is that there are many ways to create a client and the inclusion of arbitrary additional fields could easily break a client implementation depending on the choices they have made. <br> That said, there is no obligation on the ADR to reject the valid data if an additional field exists. <br> In this context I would concur with the expected behaviour for both DH and ADR that you propose.  DH should treat is as a bug and ADR should ignore the field, use the field or throw an error at their discretion. |
| 1349 | in the Register old website  there was a section on back off patterns and responsibility of each party in case the others are down. Has that been ported to the CDR spec or we should use the old website for this? | There is a requirement that the data holder notifies the data recipient of the withdrawal of authorisation and to aid participants, the Register design specified backoff patterns as implementation guidance. Due to this categorisation, it was not transferred to the Consumer Data Standards.  <br> However, the short and long-term approaches specified at https://consumerdatastandardsaustralia.github.io/register/#backoff-patterns are still relevant. |
| 1362 | Can you please confirm which Performance tier applies to Get Bulk Direct Debits and Get Direct Debits For Specific Accounts when the customer is present? <br> The table within the Performance Requirements section confirms that the "Large Payload" applies to these 2 endpoints for unattended calls.  However, these 2 endpoints are not listed in the "Low Priority" tier when the customer is present. <br> Accordingly, can you please confirm whether the "Low Priority" tier or the "Large Payload" applies when a call is made to these 2 endpoints and the customer is present | This appears to be a standards defect.  We'll raise an issue on standards maintenance. <br> The sentence under Large Payload should be: 'Any calls to the following endpoints:' rather than 'Any Unattended calls to the following endpoints:'. |
| 1376 | Question: As part of a customer providing authorisation at the Data Holder's (DH) end for a given collection consent, is there any regulatory requirement for the DH to check if the customer has any existing active consent that could conflict with their current authorisation? | There is no such obligation.  In addition, concurrent consents are independent and additive.  There is no situation I am aware of where two different consents would interact in any way let alone conflict. |
| 1383 | As an Energy sector DH,  we are seeking clarification on whether we are compliant with CDR authentication standards, if, during the consumer authentication flow <br>-	We present the consumer 'One Time Password' (OTP) as stated in the standards; <br>-	And then present a second-factor authentication for our voluntary 2fa customers, who have requested 2fa in our digital channels. | The DSB does not certify compliance of specific implementations so don't interpret my response in this way. <br> That said, the following statement in the standards applies in this context: <br> "The delivery mechanism for the OTP is at the discretion of the Data Holder but MUST align to existing and preferred channels for the customer and MUST NOT introduce unwarranted friction into the authentication process" <br> Adding an additional authentication mechanism (2FA in this case) would be additional friction.  The correct approach would be to use the nominated 2FA mechanism to provide the OTP rather than giving two OTPs in two different channels. |
| | | |
| | | |
| | | |

### Useful Links

View a number of informative and useful links in the [Consumer Data Standards Implementation Guide on Information Links](https://cdr-support.zendesk.com/hc/en-us/articles/900004637183).
