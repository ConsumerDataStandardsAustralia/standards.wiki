## ACCC & DSB Data Holder Working Group Agenda & Meeting Notes (30th of April 2020)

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
**Outstanding questions**
| Type | Topic | Update |
| :-- | :-- | :-- |
| Question | Please note - question to be verified against answer _Question posted here in [Issue 162](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/162_)| <p>The ACCC refers data holders to Schedule 3, rule 3.1 of the Competition and Consumer (Consumer Data Right) Rules 2020 which sets out the meaning of required product data and voluntary product data for the banking sector. Generally:</p> <p> **Required product data is**: <br> > Data specifically about depositing money (except as part payment for goods or services), advances of money, purchased payment facilities and other financial activities which are publicly offered by the data holder; <br> > Data about the eligibility criteria, terms and conditions, price, availability or performance of such a good or service; <br> > Data which is held in a digital form; Where the data is about availability or performance of the good or service, the data is publicly available.</p>**Voluntary product data is**: <br> > Data specifically about depositing money (except as part payment for goods or services), advances of money, purchased payment facilities and other financial activities which are publicly offered by the data holder; <br> > May be about any other aspect of the good or service, is not required to be held in a digital form, and may not be publicly available. </p> <p> <br> Both classes of data are sometimes called ‘product data’, ‘product specific data’ or ‘product reference data’. In the banking sector, product data may include terms and conditions, interest rates, fees and charges, discounts and product features on products, such as transaction accounts, term deposits, credit card and debit card accounts. </p> <p> When a data holder responds to a product data request, the data holder must include any required product data (that is the subject of the PRD request) that is otherwise contained in a Product Disclosure Statement or on their website.  This is a qualitative metric to ensure the PRD that is being shared is commensurate with the information that is otherwise/already publicly available on those products. </p> <p> The standards include some “optional” fields because those fields may not be applicable to every product that could be requested through that API.  While the fields may be designated “optional”, it is required that the “optional” data will be provided by where this data is “required product data” and meets the qualitative metrics detailed above.  In other words, some required product data may be “required” to be shared under an “optional” field. </p> <p> Financial institutions cannot charge fees for required product data requests, but may charge fees for voluntary product data requests. </p> <p> The ACCC expects that data holders will approach their PRD sharing obligations in good faith, having regard to the obligations outlined above about what information is required to be shared. In light of experience, the ACCC may determine that further refinement to the obligations in the Rules is needed to support PRD sharing that will facilitate meaningful comparison of products and promote switching. </p> <p> The ACCC welcomes feedback from data holders about key issues they encounter in meeting their PRD obligations, in order to ensure the policy objectives of PRD sharing are met. The ACCC has not developed a tool for Data Holders to test conformance with the Standards for product reference data and at this stage, the DSB will continue to update the Payload Validation Tool on CDS. If you have any questions concerning the requirements under the Rules to share required product data, Data Holders can contact the ACCC by emailing accc-cdr@accc.gov.au . </p>|
| Question | I could not see any difference between the Get Products v2 and v3 api specifications, was that intentional or am I missing something? | - |

## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Energy & Banking

## Presentation
No presentation is scheduled for this week.

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:CDR-Data61@csiro.au).

Currently received pre-submitted questions:

| \# | Question | Answer |
| :-- | :-- | :-- |
| \#1 | During the DSB/ACCC Data Holder Working Group held on 16/04/2020, a participant asked a question about the on-sharing of data (question 1 of Question and Answers). When will a response be provided by the ACCC?  | - |
| \#2 | [Issue 198](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/198) | - |
| \#3 | Account Status Rules and standards refer to Open and Closed accounts, but in reality there are also Pre-Open or Pre-Active accounts.  There is no guidance that we have found on at what point an account moves into an Open Status and we believe it would preferable to have a uniform approach across the regime.  Three examples: <br> A Home Loan goes through stages until it is approved and then drawn down.  We would currently view drawn down as the first status that corresponds to Open <br> A Term Deposit is opened but the term does not begin until the funds are deposited.  We would view the depositing of funds as the first status that corresponds to Open. <br> A savings account is created and at a later point a deposit is made.  We would view the creation as the first status that corresponds to Open | - |
| \#4 |<p> Transaction Status </p> <p> We are mapping transactions to transaction types in the standards.  Should a reversal be treated as the same transaction type as the original transaction.  Eg is a reversal of a Transfer Outgoing a Transfer Incoming or is it still a Transfer Outgoing but the ‘sign’ of the amount indicates a reversal? </p> <p> No definitions are provided in the standards for transaction types and we do not know what is expected for many common transactions.  It is not clear if a transfer connotes funds to another account within the same organisation that the consumer also operates or whether it may mean any payment to any account anywhere.  As an example - It is not clear what an ATM withdrawal should be mapped to.  Or a Pay Anyone via online channel.  Again, it would clearly benefit the entire regime if there is consistency in the application of these type. </p? | - |

# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
| \#1 | Question: given the non-majors regulatory date being moved from 1 july to 1 october for product data, are participants able to voluntary deploy their product apis earlier? particularly version 2?  | Answer  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


**Other business**
* TBA

## Next Steps
* TBA