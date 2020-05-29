## ACCC & DSB Data Holder Working Group Agenda & Meeting Notes (28th of May 2020)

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
| Decision Proposal | Decision Proposal 119 - Enhanced Error Handling Payload Conventions | [Link here](https://github.com/ConsumerDataStandardsAustralia/standards/issues/119) |
| Question | <p> Will it be required that the ADR who has as a result of accumulating the multiple ADHs data respond to requests or be obligated to provide this accumulated or consolidated data to all of the respective any or all the original ADHs? </p> <p> In effect if you took a traditional PFM use case would where a consumer can “see all their accounts in one place”, that a consolidated view of transaction data forms the minimum data set that is eligible for reciprocity???? </P><p> I do appreciate the who question in regard to roles and privacy etc requirements on intermediaries (fully accredited or not0 and provision of data to non-accredited third parties is awaiting determination. But the question would equally apply to any ADR an accredited ADI or other entities that may accumulate multiple ADhs' data. |<p> Under the Rules, reciprocal data holder obligations are turned on for accredited persons that are not ADIs only in respect of CDR data that is: </p> <br> > Generated and held by the accredited person; and <br> >Generated and held in respect of a product that is publicly offered by the accredited person and generally known as one of the types in phase 1, phase 2, or phase 3 (see Clause 1.4 of Schedule 3). <br> <p> That is, an accredited non-ADI will not be a data holder of CDR data that was disclosed to it under the CDR Rules. </p> <p> For example, a non-bank lender who has also been accredited to operate as an ADR could be a DH for CDR data that it generates and holds, but not for CDR data that it holds because it was disclosed to it via the CDR regime. </p> <p> Note that this response is concerned with non-ADI reciprocity (referred to as second case reciprocity). </p>  |
| Question | Get Status and Get Outages (which falls under the Common API section on the CDS page, even though they are I think referred to as Admin APIs) - Are they required for Product Data Launch? MV responded prvisouly.  | Common APIS; are in scope when an organistion becomes a data holder, not required for PRD but required when Consumer data is exposed. |
| Question | Is the CDS Conformance Suite repository publically available to build and run? As I noticed, the github link given in the documentation is not accessible. | <p> To distinguish the difference between validation tools and conformance tools we provide the following clarification. </p> <p> The DSB has developed two validation tools, these enable participants to  validate the schema and syntax provided in the participants endpoint. </p> <p> By contrast the ACCC is developing a Conformance Test Suite.  The CTS will only be made available to participants in the process of onboarding to the CDR ecosystem.  For Data Recipients this means you must be accredited.  For Data Holders you must be registered in the months immediately preceding your commencement date for consumer data sharing. </p>  |
| Question | In a previous meeting, you mentioned a facility you had developed to utilise product data already available. Could you please provide more information regarding where to find this facility and how to utilise it?  | The Product Comparator Tool can be found [here](https://consumerdatastandardsaustralia.github.io/banking-products-comparator/) | 
| Question | Can you please clarify whether wholesale products form part of product data. It was noted in the last meeting that they do not but this is not reflected in the minutes. | No, Wholesale Products are not included as part of the Product Data for Phase 01 |
| Question | Are all the questions raised via these meetings and their answers logged in GitHub or do some remain solely in the meeting minutes? As the number of questions rises, being able to locate and be across all information provided is becoming problematic.| Thanks for the feedback, we are looking into better means to catalogue and store these questions/ answers |
| Question | 2.2. Number of CDR consumer complaints received for each complaint type, in accordance with your complaints handling process. Please provide more detail about complaint types | <p> We anticipate that data holders would have a complaints handling process in place whereby they categorise CDR consumer complaints they receive in a particular way. For example, they may categorise a CDR consumer complaint to be one that relates to the availability or functionality of the data holder’s consumer dashboard, or one that relates to a data holder not providing all the requisite information when seeking authorisation, or a privacy-related complaint, etc. </p> <p> However, rather than prescribing the complaint types, the current CDR rules leave it open for the data holder to categorise their CDR complaint types to align with their own complaint handling processes and report on the number of complaints for each complaint types on this basis. </p> |
| Question | <p> Are all possible fees for a product to be included? There are many different sorts of fees, some of which are highly unlikely for the majority of consumers and could actually confuse them E.g. </p> <br> > Chequebooks are an option on a number of products and there could be chequebook fees applicable but only if they decide to have a chequebook <br> > Service fees in uncommon situations e.g. Trace on Electronic Debit/Credit, printed Transaction Listing, Overseas Visa card replacement, Telegraphic Transfer.  | Data Holders should be representing the fees associated to the products they offer in a similar way to how they advertise products through existing channels. Where fees are publicly advertised it would be expected they would be represented in the PRD data. Banks have current obligations related to the disclosure of fees and rates for the products they offer to the market. The CDR is no different – it is simply a new channel which would still be governed by those obligations |
| Question | Can you please confirm that Voluntary and Required Product data referred to in the CDR Rules is NOT the same as the fields shown as Mandatory and Optional in the Data Standard?  i.e. all data items in the Data Standard are Required Product Data and Voluntary Product data refers to additional fields or APIs that Data Holders can decide to add if they wish. |<p> That is correct. Voluntary and Required Product Data referred to in the CDR Rues is NOT the same as the fields shown as Mandatory and Optional in the Data Standard. </p> <p> Required product data are data clusters which must be disclosed by a data holder pursuant to a valid product data request. Voluntary product data are data clusters which may be disclosed by a data holder pursuant to a valid product data request. Clause 3.1 in Schedule 3 of the CDR Rules defines required product data and voluntary product data. </p> <p> On the other hand, mandatory and optional fields in the data standards are fields which respectively must and may have a non-null value. For example, where the standard has a mandatory field, data holders are required to share that field, but where they do not have the data it must be represented as a default value or an empty value as applicable. </p> <p>In brief, the data cluster language in the rules relates to the type of data which may or must be disclosed by a data holder; while the mandatory/optional fields language in the standards relates to the parameters for the APIs used to request and disclose CDR data. </p> |



## CDR Stream Updates
Provides a weekly update on the activities of each of the CDR streams and their workplaces
* ACCC Rules
* ACCC CDR Register (Technical)
* DSB CX Standards
* DSB Technical Standards - Energy & Banking

## Presentation
* No Presentation this week

## Q&A
Questions will be received by the community via WebEx chat before the questions are opened to the floor. Participants can pre-submit questions to the [DSB mailing box](mailto:CDR-Data61@csiro.au).

Currently received pre-submitted questions:

| \# | Question | Answer |
| :-- | :-- | :-- |
| \#1 | I was hoping you could provide guidance when is the obligation date for CDS technical standards v1.3.1? I would like to request that obligation dates be included in future version releases as currently there is no clear way to tell by when we need to comply.  | - |
| \#2 | 2.2. Number of CDR consumer complaints received for each complaint type, in accordance with your complaints handling process.  | - |
| \#3 | 3.3. Number of consumer data requests received from accredited persons on behalf of eligible CDR consumers | - |
| \#4 | Clarification of questions: 7,8,10,13,14 from 14th of May 2020| - |
| \#5 | Follow up of:  <p>  Question regarding the term “publicly offered” (clause 1.4 of Schedule 3 to the CDR Rules) </p> <p> Has any guidance been provided by the ACCC regarding what is intended by the term “publicly offered?”  Clarification is sought as to how this term should be interpreted. </p> <p> Should CDR data holders have regard to whether a product is considered “wholesale” or “retail” when determining if a product is in scope?  If so, which definition of “wholesale” or “retail” should be relied upon?  Where is this further information provided by the ACCC?  We need to be able to evidence our decisions for inclusion/exclusions of products.  Some of our product departments are adamant that their products are not intended to be included in CDR, however when interpreting the CDR Rules there is no justification for exclusion. </p> | - |
| \#6 | Follow up on: 1)	Section 3.2 of the CDR Rules (Joint account management services) provide details about revoking accounts owner by joint account holders. How should this process happen if an individual account owner wanted to revoke 1 of 2 accounts they are sharing with the ADR:- <br> a.	Does consent need to be fully withdrawn and then re-consent OR <br> b.	Can individual owners also have the capability of revoking an account? | - |
| \# | Question 1. The announcement stated that the application process is initially open to the fintech community and prospective data recipients can apply for accreditation at the Consumer Data Website. What is the effective date for its opening and URL.  | - |
| \# | Question 2. Who can initially apply. It continues to be stated in the Accreditation Guidelines that Unrestricted is currently the only level of accreditation. So in effect ADIs ??. Additional levels of accreditation are still to be finalised and approved. Or may other Fintechs apply yet? .  | - |
| \# | Question 3 May a Fintech Open Banking Solution provider or hosting service provider apply yet?  Appreciating the details on Intermediaries and Third Parties are still being finalised.  | - |
| \# | Question 4 Would you please confirm an Open Banking Solution Provider contracted by a ADR ADIs or Fintechs be set as their endpoint connection to a DH.  | - |

# Notes
* TBA

## Question and answers

| \# | Question | Answer/ Action |
| :-- | :-- | :-- |
| \#Template | - | - |
| \#Template | - | - |
| \#Template | - | - |
| \#Template | - | - |
| \#Template | - | - |
| \#Template | - | - |


**Other business**
* TBA

### Appendices
* TBA

## Next Steps
* TBA