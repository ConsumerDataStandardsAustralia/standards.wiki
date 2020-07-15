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
| Decision Proposal - All | Decision Proposal 121 - Application of existing HTTP Error Response Codes to Enhanced Error Handling | [Decision Proposal 121](https://github.com/ConsumerDataStandardsAustralia/standards/issues/121) |
| Decision Proposal - All | Decision Proposal 122 - Extension of Supported HTTP Response Codes for Enhanced Error Handling | [Decision Proposal 122](https://github.com/ConsumerDataStandardsAustralia/standards/issues/122) |
| Workshop - Energy | Data Language for the Energy Sector | [Registration Link](https://www.eventbrite.com.au/e/dsb-energy-data-language-workshop-online-tickets-110220753240) |
| Standards | Version 1.4.0 Proposed Changes | Board of changes is located [here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/3) |
| Follow-up | <ol>We have previously submitted the following questions for Data Holder Work Group 04/06/2020, as well as Data Holder Work Group 18/06/2020:<ol> <li>Further to the item above, we are of the view that traffic throttled due to exceeding non-functional requirements does not constitute a refusal to disclose and would not be in scope for record keeping an reporting as a refusal to disclose. Throttled traffic is a reported measurement in the Get Metrics API. Could you please publish the answer in the minutes? </li> <li>We are of the view that each refused API call constitutes a separate refusal to disclose event for the purposes of record keeping and reporting. Could you please publish the answer in the minutes? </li> </ol> <p> When can we expect a response in writing, as no response has been provided to either of these items in the meeting minutes? </p> | Answers still pending |
| Follow-up | From 18/6 forum Q11, 12 and 13 still pending responses | These have been updated. |
| Clarification | <p>We’re grateful to our stakeholder for raising this issue.</p> <p>In one of the paragraphs of our guidance, we used ‘white labeller/brand owner’ terminology to illustrate that (a) the data holder that has the contractual relationship with the consumer may agree that the other data holder will respond to product data requests; but (b) in that case, the data holder with the contractual relationship would remain accountable for performance of the obligation by the other data holder.</p> <p>However, due to an error, the paragraph as published described what we understand is a relatively unusual situation, namely where the brand owner has the contractual relationship with the customer. We had intended to provide an example based on what we understand is the more common situation, namely where the white labeller has the contractual relationship with the customer.</p> | <p>Our corrected guidance is:</p> <p> ‘Where there are two data holders involved in providing a white label product, (for example, where a brand owner bank distributes a credit card on behalf of a white labeller bank) the ACCC expects the data holder that has the contractual relationship with the consumer to respond to product data requests.  We understand that the data holder that has the contractual relationship with the consumer is generally the white labeller.   The other party (generally the brand owner) may also respond to product data requests, however we do not propose to treat this as mandatory. > The data holder that has the contractual relationship with the customer (e.g. the white labeller) may agree with the other data holder (e.g. the brand owner) that the brand owner will perform that obligation on behalf of the white labeller. In that case the white labeller, as the data holder that has the contractual relationship with the consumer, remains accountable for performance of the obligation by the brand owner.’</p> <p> We apologise for any confusion this may have caused. In addition to today’s clarification, we plan to publish a clarification in our next newsletter. This should ensure all stakeholders who receive the newsletter are notified of the correction.</p> |

## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Energy & Banking

## Presentation
* No presentation this week.

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:CDR-Data61@csiro.au).

Currently received pre-submitted questions:

| \# | Question | Answer |
| :-- | :-- | :-- |
| \#1 | Can the ACCC please comment on the expected call volumes for the metrics endpoint? Specifically, we are interested in how often it is going to be called. | CDR Register will call DHs once per day, around 5:00AM AEST, every day. Adhoc calls may be required however this would be infrequent and would not occur en masse. |
| \#2 | <ol>Q. Page 108 of the CX Guidelines provides that DH should indicate the 'status of consent' as (Active, Withdrawn, Expired and Once off), we understand under the ‘Active’ category it will need to show ‘Paused’ or ‘Interrupted’ consents. Although we understand the scenario in which a consent (which is in Active state) can be paused by DH at its discretion e.g. in the event of suspicious activity. Please explain in detail the following: <ol> <li>How does Pause/Interrupted need to be displayed on the Dashboard to execute this and where? </li> <li>Can the Consumer pause/unpause the consent or is it only for DH admin to manage pause/unpause? </li> <li>If the consent is paused what are the error codes and explanation to be provided to ADR for not sharing the data in pause situation </li> <li>Does Consumer/ADR need to be notified that consent was paused by DH. </li> <br> <p> These are not properly understood in the industry and need to be explained in details with examples of the screen added in the CX Guidelines on page 108 under the Data Holder – Manage Authorisation Dashboard </p> </ol> | - |
|  |  |  |
|  |  |  |

# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
| \#1 | - | - |

**Other business**
* TBA

### Appendices
* TBA

## Next Steps
* TBA