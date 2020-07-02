## ACCC & DSB Data Holder Working Group Agenda & Meeting Notes (2nd of July 2020)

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
| Maintenance | Banking Maintenance Iteration 03 | [Decision Proposal 108](https://github.com/ConsumerDataStandardsAustralia/standards/issues/108) |
| Decision Proposal - Energy | Decision Proposal 110 - Additional Account Holders | [Decision Proposal 110](https://github.com/ConsumerDataStandardsAustralia/standards/issues/110) |
| Decision Proposal - All | Decision Proposal 119 - Enhanced Error Handling Payload Conventions | [Decision Proposal 119](https://github.com/ConsumerDataStandardsAustralia/standards/issues/119) |
| Decision Proposal - All | Decision Proposal 120 - CDR Error Codes for Enhanced Error Handling | [Decision Proposal 120](https://github.com/ConsumerDataStandardsAustralia/standards/issues/120) |
| Decision Proposal - All | Decision Proposal 121 - Application of existing HTTP Error Response Codes to Enhanced Error Handling | [Decision Proposal 121](https://github.com/ConsumerDataStandardsAustralia/standards/issues/121) |
| Decision Proposal - All | Decision Proposal 122 - Extension of Supported HTTP Response Codes for Enhanced Error Handling | [Decision Proposal 122](https://github.com/ConsumerDataStandardsAustralia/standards/issues/122) |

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
| \#1 | <ul> Will ADRs be requesting to Authorise scopes that are not in scope for non-majors in Phase 1? The following authorisation scopes are not “in-scope” for non-majors in Phase 1 <ul> <li> Common:customer:detail:read </li> <li> Bank:regular_payments:read </li> <li> Bank:payees:read </li> </ul> | - |
| \#2 | <ol> We wanted to check whether ADRs will be requesting for these from us (particularly during the overlap between big banks and non-majors). If yes, what is the guidance from ACCC? Do we: <ol> <li> Inform the customer that these scopes are not available but continue to collect their consent for these scopes so they can be shared in phase 2? </li> <li> Remove these scope items in the Account Confirmation screens – i.e. not allow the customer to have these and make the customer re-apply when the scopes are available? </li> </ol> | - |
| \#3 | It is our assumption based on the rules that sharing duration of any consent cannot be greater than 12 months even in the case of a consent renewal/linked consent (through use of CDR_arrangement_id). Can you please confirm the appropriate behaviour as DP 99 is a little unclear on this front?  | - |
| \#4 | It is our assumption that the scope and the account list between linked consents (via CDR_arrangement_id) can differ between the two consents. Can DSB please confirm? | - |
| \#5 | What would be the error code provided by the data holder if an unauthorised tpp submitted a data request  |  |
| \#6 | In the CX guidelines, it mentions "pending" consents. What is the meaning of "pending consents" pg. 106 |  |
| \#7 | Also the the guidelines, it mentions paused/interrupted consents. pg. 108. What is a paused consent? |  |
| \#8 | <ul> Where the consumer dashboards should reside? From what has been suggested by Brian below, customers should access consumer dashboards from the existing digital channels such as Mobile Banking and Online Banking. After considering below two scenarios, I just want know whether we can place the dashboard outside of the existing channels and only protected by OTPs (new OTPs every time): <ul> <li> If a loan product as a DR, which needs customers’ previous transactions from other financial institutions, before the loan has been approved and accepted, customers don’t have access to the digital channels and haven’t setup any online banking passwords. How do they manage their consents after their previous data has been imported? </li> <li> If customers left the bank and closed their accounts, therefore lost their access to the digital channels, how do they manage their authorizations from our bank after they share their data with other financial institutions? </li> </ul> |  |
| \#9 | We have daily files from Cuscal including cleared credit card transactions. When member open either Mobile banking or Online Banking and look at their transactions, there is real time service calls to Cuscal to retrieve latest available balances and pending transactions. From Open Banking perspective, is it ok for us only provided the confirmed transactions and available balances from the daily file without querying Cuscal for the pending transactions please? |  |
| \#10 | The consumer data standards specify that only the following cipher suites SHALL be permitted but doesn’t not say that all four are mandatory. CloudFlare doesn’t support the TLS_DHE ciphers in their environment. The link below provides their reasoning. I have extract the follow summary: DHE ciphers should be completely disabled in Intermediate compatibility configuration to improve overall server stability and security. If DHE ciphers are disabled on server side - in this case server will be protected from DoS attacks via very expensive SSL handshakes with DHE ciphers. Allowing DHE ciphers opens an additional DoS vector through very expensive SSL handshakes. So, servers with disabled DHE ciphers are more protected from DoS attacks at TLS layer and this is means what such servers are more stable. https://github.com/mozilla/server-side-tls/issues/268 Is it okay that we will only have the 2 supported ciphers listed above?  |  |
| \#11 |  |  |
| \#12 |  |  |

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