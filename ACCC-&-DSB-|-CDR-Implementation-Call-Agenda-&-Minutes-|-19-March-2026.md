![imp-call_header](https://github.com/user-attachments/assets/3e6dacc1-ab8b-42be-87bb-36723b0cdf9c)

## Agenda
**Sign up:** [Sign Up](https://eventactions.com/eareg.aspx?ea=Rsvp&invite=g6sy7u7r9jx0nnrhxkdga1p7kttduhgfa99e1ruj303etw2w8s8y)<br>
**When:** Third Thursday of the month at 3pm-3:45pm (Canberra time)<br>
**Location:** Microsoft Teams (dial in details are below)<br><br>
**Join on your computer, mobile app or room device**<br>
**[Click here to join the meeting](https://teams.microsoft.com/meet/48774217335495?p=fjLhJhCknXYPRytj87)**<br>
Meeting ID: 487 742 173 354 95<br>
Passcode: AN6KY2Lp<br> 
**Dial in by phone**<br>
[+61 2 9161 1229,,665346196#](tel:+61291611229,,665346196) Australia, Sydney<br>
[Find a local number](https://dialin.teams.microsoft.com/f7999197-2159-47cc-a598-0cf6791a5874?id=665346196)<br>
Phone conference ID: 665 346 196#<br><br>

***

# Agenda
1. [Introductions](#introductions)
1. [House Keeping](#house-keeping)
1. [CDR Stream updates](#cdr-stream-updates)
1. [General Updates](#General-Updates)
1. [Presentation](#Presentation)
1. [Q&A](#qa)
1. [Any other business](#any-other-business)

## Introductions
![imp-call_intro](https://github.com/user-attachments/assets/c5b88c01-ce20-4675-b662-6da904cc3a11)<br>

* 5 min will be allowed for participants to join the call.
* This call is jointly facilitated by the ACCC and the DSB, and we welcome observers from APRA, OAIC and the Treasury.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we meet today and pay our respects to their Elders past and present. 

## House Keeping
![imp-call_house-keeping](https://github.com/user-attachments/assets/1c4a8bb7-b1c4-4ecb-be53-92166b31dd2c)<br>

### Recording
The Consumer Data Right Implementation Calls are recorded for note taking purposes only. Recordings and transcripts are kept securely. No identifying material is provided without the participant's consent. Participants may email [contact@dsb.gov.au](mailto:contact@dsb.gov.au) with any questions or a request to have material redacted from the record.

### Community Guidelines
By participating in the Consumer Data Right Implementation Call you agree to the [Community Guidelines](https://cdr-support.zendesk.com/hc/en-us/articles/10222408124047-Consultation-meeting-information-and-community-guidelines). These guidelines intend to provide a safe and constructive space for members to discuss implementation topics with other participants and members of the ACCC and Data Standards Body.

## CDR Stream Updates
![imp-call_stream-updates](https://github.com/user-attachments/assets/d44071bd-0660-4334-80fa-f1e8871c6609)<br>
Provides an update on the activities of CDR streams.

| Organisation | Topic | Member | Minutes |
| :-- | :-- | :-- | :-- |
| AEMO | AEMO will provide an update on upcoming changes to the CDR end point.<br><br>In response to the question on notice from the February Implementation call:<blockquote>Regarding Energy Industry, we've recently been made aware of changes that AEMO have planned to make. Our reading of this is that there is no impact to the CDR. Specifically, some of their endpoints scheduled changes. Is this view shared amongst this group?</blockquote> | Ian | There are no changes to the actual CDR itself. The only change that we're making for CDR is the front door into AEMO. Currently you're using apis.preprod.aemo.com.au:9319 (pre-production address) and apis.prod.aemo.com.au:9319 (production address).<br><br>They will change to nem-apis.preprod.wgw.aemo.com.au (pre-production) and nem-apis.wgw.aemo.com.au (production).<br><br>These are available in the [API Technical Specification](https://tech-specs.docs.public.aemo.com.au/Content/TSP_API_changes/APITechnical_Specification_-_August_2026.pdf) on page 9 in relation to CDR and CDR common. There are no further changes. |
| ACCC | Update on the Register and Accreditation Application Platform | Christian | A major release was released late last week preparing for NBL tranche 1. The participant portal is now ready for NBL Data Holders to register product reference data, put in their brands and ACCC can facilitate through self-service on the portal to meet the tranche 1 obligation dates. There is [User Guides](https://www.cdr.gov.au/resources/user-guides/cdr-participant-portal-user-guide) which covers PRD only data holders obligations. This release also aligns with the standards in relation to the public base URI split and whitelabelling.  |

## General Updates
![imp-call_updates](https://github.com/user-attachments/assets/b265ca4c-db9e-45d5-b5a8-a96ccafa3719)<br>

:star: indicates change from the last call.

| Type | Updated | Links |
| :-- | :-- | :-- |
| Standards :star: | CDR Data Standards v1.36.0 was published 4 December 2025. The release contains changes from [Decision 376](https://github.com/ConsumerDataStandardsAustralia/standards/issues/376) (White label brand arrangements).<br><br>There are 2 [Future Dated Obligations](https://consumerdatastandardsaustralia.github.io/standards/#future-dated-obligations) approaching on 13 July 2026:<ul><li>[Get Products v5](https://consumerdatastandardsaustralia.github.io/standards/#cdr-banking-api_get-products)</li><li>[Get Product Detail v7](https://consumerdatastandardsaustralia.github.io/standards/#cdr-banking-api_get-product-detail)</li></ul>A reminder that the below 3 specific sections of the standards came into effect on March 16<ul><li>[Get Products v4](https://consumerdatastandardsaustralia.github.io/standards/#cdr-banking-api_get-products)</li><li>[Get Product Detail v6](https://consumerdatastandardsaustralia.github.io/standards/#cdr-banking-api_get-product-detail)</li><li>[Get Account Detail v4](https://consumerdatastandardsaustralia.github.io/standards/#cdr-banking-api_get-account-detail)</li></ul> | <ul><li>[Change log](https://consumerdatastandardsaustralia.github.io/standards/#changelog-and-archives)</li><li>[Future Dated Obligations](https://consumerdatastandardsaustralia.github.io/standards/#future-dated-obligations)</li></ul> |
| General :star: | **CDR Future Plan board**<br>The Data Standards Body (DSB) has retired the CDR Future Plan board previously published on GitHub.<br><br>The board was introduced to provide early visibility of upcoming areas of work across the DSB. Based on recent stakeholder feedback, the DSB is reviewing how forward work information is communicated. We are also exploring more streamlined ways of sharing information about upcoming focus areas and priorities to ensure it remains clear, useful and aligned with broader program communications.<br><br>Information about upcoming consultations, Consumer Data Standards release timing, and future obligations will continue to be published through existing channels, including the DSB website and DSB newsletter.<br><br>We will keep stakeholders informed and provide an update once a revised approach is finalised. If you have any questions, please contact us at contact@dsb.gov.au. | <ul><li>contact@dsb.gov.au</li></ul> |
| General :star: | **Upcoming DSB Reforms Consultation Paper**<br>The DSB plans to release a consultation paper for public feedback in late April (indicative timing). The paper will outline proposed changes to how we plan, prioritise and deliver standards and related work.<br>We'll be seeking input from participants to help ensure the proposed approach is practical, clear, and supports the needs of the broader ecosystem.<br>Stay tuned for further details on the consultation and how to get involved. |  |
| Guidance :star: | **CX Guidelines update: Data holder brands**<br>Minor updates have been made to the CX Guidelines website. Guidelines have been added for data recipients and data holders on surfacing data holder brands during consent, authentication and authorisation. An additional section has been added to demonstrate how data recipients can surface brand names and brand groups for [Provider selection for white labeled brands](https://cx.dsb.gov.au/consent/collection-and-use-consents#block-321f1af016ea801fa3bbe3544664f859).<br><br>These updates can be referenced alongside the recently updated ACCC guidance on Brands in the CDR ecosystem and White Labelled brands in the CDR, which are available on the CDR Support Portal.<br><br>See the [change log](https://cx.dsb.gov.au/overview/change-log) on the CX Guidelines website for more details. | <ul><li>[Provider selection for white labeled brands](https://cx.dsb.gov.au/consent/collection-and-use-consents#block-321f1af016ea801fa3bbe3544664f859)</li><li>[change log](https://cx.dsb.gov.au/overview/change-log)</li></ul> |
| DSB Newsletter :star: | The DSB Newsletter publishes monthly on the Friday following the implementation call and will include a summary of discussions from the call. | <ul><li>[20 February 2026 Newsletter](https://us18.campaign-archive.com/?u=fb3bcb1ec5662d9767ab3c414&id=ac3663cd5a)</li><li>[Subscribe](http://eepurl.com/i5Ubf2)</li><ul> |

## Presentation

None this month.

## Q&A
![imp-call_q+a](https://github.com/user-attachments/assets/2c245a36-8ab1-4214-9e97-fd41a698ceb7) <br>

Questions will be received by the community via Microsoft Teams chat before the questions are opened to the floor. Participants can submit questions outside of the CDR Implementation Call to the [CDR Support Portal](mailto:support@cdr-support.zendesk.com).

In regards to topics for questions, we ask the participants on the call to consider the [Community Guidelines](https://cdr-support.zendesk.com/hc/en-us/community/posts/900001462983-Community-Guidelines) when posing questions to the subject matter experts.

To view questions and answers from previous CDR Implementation Calls, click [here](https://cdr-support.zendesk.com/hc/en-us/sections/13682190502543-CDR-Implementation-Call-Q-A).

### Answers provided

| Ticket \# | Sector | Question | Answer |
| :-- | :-- | :-- | :-- |
| 2632 | Non-Bank Lenders | **Merchant Names: How transaction information can be managed**<br><br>There is one specific scenario that is both very important to NBLs and also appears to be in a grey area. It is as follows:<ul><li>NBL wishes to use merchant information (which is not customer specific) to categorise the transaction</li><li>To identify the merchant the `merchantName` and `merchantCategoryCode` are passed to an Large Language Models (LLM) to make a recommendation on the likely type of transaction that would be made with that merchant</li><li>The LLM can make can initiate a web search to find information on that merchant to assist in the recommendation</li></ul>The concern is not with the LLM, as models are available that can be run in jurisdiction and with no opportunity for the data provided to be shared with a third party. The concern is with the web search that the LLM might perform as this will end up using external web search engines with T&Cs that are not always conducive to the handling of CDR Data as per the rules.<br><br>By the time the web search occurs, the search query is going to be exclusively data that is essentially public (MCC and Merchant Name) and is in no way personal to, or attributable to, the customer.<br><br>Would the use of an LLM with the web search capability be acceptable under the CDR rules? | We have provided general information below which may assist.<br><br>An accredited data recipient (ADR) is required to comply with privacy safeguard 6 (PS 6) in relation to CDR data for which there are one or more CDR consumers (section 56EB of the _Competition and Consumer Act 2010_ (the Act) and see section 56AI(3) for the meaning of ‘CDR consumer for CDR data’).<br><br>PS 6 only permits an ADR to disclose CDR data for which there is a CDR consumer to third parties in certain cases – for example, through an outsourced service provider (OSP) arrangement (see rule 7.5(1)(f) of the _Competition and Consumer (Consumer Data Right) Rules 2020_ ([CDR Rules](https://www.legislation.gov.au/F2020L00094/latest/text)) and [Chapter 6 of the OAIC’s Privacy Safeguard Guidelines](https://www.oaic.gov.au/consumer-data-right/consumer-data-right-guidance-for-business/consumer-data-right-privacy-safeguard-guidelines/chapter-6-privacy-safeguard-6-use-or-disclosure-of-cdr-data-by-accredited-data-recipients-or-designated-gateways) which provide guidance on the meaning of ‘disclose’).<br><br>An OSP arrangement is not required if no CDR data is disclosed to a third party.<br><br>An OSP arrangement is generally required when an ADR discloses CDR data to an external party (such as an external web search engine), and a person is identifiable or reasonably identifiable from the CDR data or other information held by the ADR (see section 56AI(3)(c) of the Act). For more information on the relevant considerations when making this assessment, see the [Explanatory Memorandum](https://parlinfo.aph.gov.au/parlInfo/search/display/display.w3p;query=Id%3A%22legislation%2Fems%2Fr6370_ems_ce513d68-7222-49f4-a2fe-67e1c2b32fed%22;rec=0) to the bill which introduced the Consumer Data Right, particularly from paragraph 1.103 and [B.97] – [B.105] of [Chapter B of the OAIC's CDR Privacy Safeguard Guidelines](https://www.oaic.gov.au/__data/assets/pdf_file/0009/111141/V5-Chapter-B-Key-concepts.pdf).<br><br>We understand that some ADRs have implemented use cases that involve use of LLMs. You can refer to the [Find a Provider page](https://www.cdr.gov.au/find-a-provider?page=1) which provides a list of ADRs and their websites. The page also provides a link to each ADR’s CDR policy which may detail any OSPs the ADR uses to help implement such use cases. For guidance on OSP arrangements more generally, see the [fact sheet on CDR outsourcing arrangements](https://www.cdr.gov.au/resources/fact-sheets-providers#goto-cdr-outsourcing-arrangements) |
| 2662 | General (DH) | **Unexpected success response when updating jti via PUT /register**<br><br>We registering a client using the POST /register API. While updating the registration using PUT /register, we deliberately modified the jti value with a random string. In this case, the PUT /register request returns a successful response instead of an error, even though jti is an unmodifiable parameter, as it does not have a green tick mark in the CDS.<br><br>As you know, jti is a "Unique identifier for the JWT, used to prevent reuse of the SSA." | The `jti` value is expected to be a unique identifier for every JWT (see here), so the fact that you changed it, and it was accepted, would appear to be correct.<br><br>Your reference to the field being 'modifiable' appears to refer to the table in the Client Registration section.<br><br>As some of those fields are not part of the SSA itself, they are not really meant to be subject to the 'modifiable' statement - in particular for `jti` as the upstream standard requires it to change on every use. I understand that this can be confusing.<br><br>There is a standards maintenance issue to address this inconsistency, as outlined in statements -<ul><li>[Set jti to be 'modifiable'](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679#:~:text=retain%20it%20and,jti)</li><li>[jti (may already be assumed to be modifiable to support update requests)](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679#issuecomment-2732310573)</li><li>[Separate DCR request body schema with normative fields](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679#:~:text=The%20DCR%20Request%20body%20will%20refer%20to%20a%20string)</li></ul> |
| 2664 | Non-Bank Lenders | **Amending consent**<br><br>As a designated NBL data holder, our existing systems currently support a revoke-and-recreate capability (i.e. within the standard amend CX journey, the consumer creates a new consent reflecting the amended details, and separately manually revokes the prior consent).<br><br>If the revoked and new consents are appropriately linked (e.g. via a common arrangement ID), would this approach satisfy the CDR requirements for consent amendment? Or is there a clear expectation that amendment must occur without requiring the consumer to revoke the original consent? | We can't provide specific implementation advice, but the following details are relevant to the amendment process -<ul><li>[Dashboard Standards](https://consumerdatastandardsaustralia.github.io/standards/#consumer-experience_dashboard-standards)</li><li>[Specifying an existing arrangement](https://consumerdatastandardsaustralia.github.io/standards/#specifying-an-existing-arrangement) (extract below)<blockquote>If a Data Recipient Software Product provides the cdr_arrangement_id claim in the request object to the Data Holder's PAR endpoint, the Data Holder MUST revoke any existing tokens related to the arrangement once the new consent is successfully established and a new set of tokens has been provided to the Data Recipient Software Product.</blockquote></li><li>Revocations initiated by the consumer would normally require the DH to notify the ADR of the revoked arrangement ID. As the amended authorisation would be given the same arrangement ID as the original authorisation, a typical manual revocation notification to the ADR would cause them to revoke amended consent in the scenario you described.</li><li>As an amendment is not expected to involve manual revocation, your scenario may also impact Metrics reporting, in particular -<ul><li>_revokedAuthorisationCount:_ The number of revoked authorisations.</li></ul></li><li>**Most importantly** and directly related to the scenario you propose, the rules state:<blockquote>**4.24 Restrictions when asking CDR consumer to authorise disclosure of CDR data**<br>When asking a CDR consumer to authorise the disclosure of CDR data or to amend a current authorisation, the data holder must not do any of the following:<br>(a) add any requirements to the authorisation process beyond those specified in the data standards and these rules;<br>(b) provide or request additional information during the authorisation process beyond that specified in the data standards and these rules;<br>(c) offer additional or alternative services as part of the authorisation process;<br>(d) include or refer to other documents.<br></blockquote></li></ul>The standards do not support an experience where the consumer would be informed of a need to revoke an authorisation as part of an amendment. |
| Verbal Question 1 | Banking | Is there any update on the Treasury proposal to introduce a de minimis threshold in the banking sector? | The Treasury provided the below update post-call:<br><br>The introduction of a possible de minimis threshold for the banking sector is still under consideration by the Government. As noted previously, this work is only examining arrangements for the banking sector. Changes to other sectors are not being looked at. |
| Verbal Question 2 | Banking (DH) | I would like to know if FDOs will be published for the Data Holders to start using the new versions of the following Register endpoints.<br>If not, is there a page where I can find information about when the existing versions will get retired?<ol><li>Get Software Product Statuses (**V3**)</li><li>Get Data Recipients Statuses (**V3**)</li><li>Get Data Recipients (**V4**)</li></ol> | [Register Implementation Schedule](https://consumerdatastandardsaustralia.github.io/standards/#register-implementation-schedule)<br><br>There's not a specific FDO for calling those endpoints. They were essentially unchanged, but they adjusted some of the filters that were previously available that allowed their data recipient endpoints to be filtered by banking or energy, but those filters were never applied because all data recipients are kind of sector agnostic. Those new versions should be available now, but not sure if the ACCC has a plan for when previous versions may be deprecated. |
| Verbal Question 2 follow up | Banking (DH) | I've gone through the change and it's specific to the sector related enumerated value message, but it will be good to know if there is any plan to retire the existing version so that we can prepare for the change to start using the new versions. | To be followed up with the ACCC |
| Verbal Question 3 | Banking (DH) | In the data standards there is the "Lending Adjustment rate - Penalty" field.  Based on a sample of financial institutions, this does not appear to be in use. What did the Standards have in mind to be covered with this? | I think the original intention was that if you have a loan and you don't make repayments, you may get a penalty (eg an extra half a percent rate) and that would be specified as a penalty adjustment for a lending rate. |
| Verbal Question 4 | Banking (DH) | Are the traffic thresholds for Customer Present and AuthZ traffic to be considered discretely from the thresholds for unattended traffic? Specifically, with regard to the 50TPS per software product NFR, during low traffic periods should DH's support a minimum of 100TPS per software product in aggregate? | To be followed up with the DSB |
| Verbal Question 5 | Energy| When do AEMO anticipate they will have implementation dates for their API changes? How will these be communicated through to us? | The build phase is in progress our indicative delivery dates as of today are:<br><br>Pre-production July 2026<br>Production August 2026<br><br>Communications channels<ul><li>MSUG - Market Systems User Group (Every 6 weeks)</li><li>Implementation Forum (Held Monthly NEM Reform Changes)</li><li>ITF - Industry Testing Forum WEM (Targeted dates as communications come available)</li><li>ITDF - IT Development Forum (Gas Markets Monthly)</li><li>AEMO Support Hub Bulletins closer to Go-Live dates<br><br></li></ul>Special note the Legacy URL's and new URLs will run in parallel until late December 2026. |
| Verbal Question 6 | Non-Bank Lenders | **First Question: Products with rate ranges.**<br>I'm just keen to understand what the schedule is for the DSB and the Chair are to address support for products with rate ranges as it is a pressing issue for the viability and usability of the data once the PRD is published.<br><br>**Second Question: Campaigns for NBLs that do short-term campaigns.**<br>There are generally two approaches that NBL's are considering:<ol><li>When there's a campaign, they'll do a duplicate product just for that campaign. And they'll put an effective date, start date and end date and give it a new name, etc. So it'll appear in the PRD for a period of time with effective date and start date related to the campaign with eligibility criteria indicating eligibility and how you can apply for it under the campaign.</li><li>Keep the product that is the subject of the campaign and just republish it with a new discounted rate with the appropriate additional info associated with it. And then when the campaign is over, they'll republish again and remove it. So effectively, as the campaign becomes available and then ceases to be available, the core product gets updated.</li></ol>I just wanted confirmation that both of these seem completely viable under the DSB standards. | The DSB and ACCC are currently in the process to responding to all the questions from the NBL workshop and will come back ASAP. |

## Any Other Business
![imp-call_any-other-business](https://github.com/user-attachments/assets/0d3562fc-b14f-41bb-8091-9b30e5007eca) <br><br>
Attendees are invited to raise topics related to the Consumer Data Right that would benefit from the DSB and  ACCCs' consideration.

## The Next CDR Implementation Call
<img alt="The Next CDR Implementation Call" src="https://github.com/user-attachments/assets/47a427c8-d541-4eac-ad2d-07a4a34fb5c6" />

### 16 April 2026

Thursday, 3:00pm (Canberra Time)

Minutes from the previous Implementation Call (19 February 2026): https://github.com/ConsumerDataStandardsAustralia/standards/wiki/ACCC-&-DSB-%7C-CDR-Implementation-Call-Agenda-&-Minutes-%7C-19-February-2026

## Useful Links
![imp-call_useful-links](https://github.com/user-attachments/assets/08f0235b-92fc-4ffe-b769-6ab6469a8881)
View a number of informative and useful links in the [Consumer Data Standards Guide on Information Links](https://cdr-support.zendesk.com/hc/en-us/articles/900004637183).

<table>
  <tbody>
    <tr>
      <td><strong>Data Standards Body</strong></td>
      <td><strong>Consumer Data Right</strong></td>
      <td><strong>Digital ID</strong></td>
      <td><strong>Contact & Media</strong></td>
    </tr>
    <tr>
      <td><a href="https://dsb.gov.au/about/data-standards-chair">Chair</a></td>
      <td><a href="https://consumerdatastandardsaustralia.github.io/standards/">Standards</a></td>
      <td><a href="https://www.legislation.gov.au/F2024L01435/asmade/text">Accreditation Standards</a></td>
     <td><a href="https://dsb.gov.au/">Website</a></td>
    </tr>
    <tr>
      <td><a href="https://dsb.gov.au/news-and-announcements">News</a></td>
      <td><a href="https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19/views/1">Maintenance Iteration</a></td>
      <td><a href="https://www.legislation.gov.au/F2024L01443/asmade/text">AGDIS Standards</a></td>
      <td><a href="mailto:contact@dsb.gov.au">Email</a></td>
    </tr>
    <tr>
      <td><a href="https://dsb.gov.au/about/data-standards-advisory-committee">Advisory Committee</a></td>
      <td><a href="https://cx.dsb.gov.au/">CX Guidelines</a></td>
      <td></td>
      <td><a href="https://dsb.trumba.com/">Calendar</a></td>
    </tr>
    <tr>
      <td></td>
      <td><a href="https://cdr-support.zendesk.com/hc/en-us">Support Portal</a></td>
      <td></td>
      <td><a href="https://www.linkedin.com/company/data-standards-body">LinkedIn</a></td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td><a href="https://www.youtube.com/@datastandardsbodyAU">YouTube</a></td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td><a href="https://github.com/ConsumerDataStandardsAustralia">GitHub</a></td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td><a href="https://us18.campaign-archive.com/home/?u=fb3bcb1ec5662d9767ab3c414&id=a4414b3906">Newsletter</a></td>
    </tr>
  </tbody>
</table>