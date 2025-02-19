## Meeting Details
- **Date and time:** 19/02/2025, 2:00pm – 4:00pm AEDT
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_NGQ2OTQwNTUtYjczZi00OWIyLTlmYTQtYmE2ZTMyYzVmMzll%40thread.v2/0?context=%7b%22Tid%22%3a%22e99d2042-c1e3-4d13-a60e-20d3bb39177c%22%2c%22Oid%22%3a%2262e6f9ec-e9d9-4a08-8f58-0a9463fccac8%22%7d)
- **Dial-in details:**
  - Meeting ID:  463 293 161 365   
  - Passcode: 7mH3c3TR 
- **Chair:** Eunice Ching, DSB
- **MI Solution Architect:** Nils Berge, DSB 
- **Maintenance overview:** [Further information](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/blob/master/README.md)
- **Maintenance issues:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues)
- **Maintenance project board:** [See here](https://github.com/orgs/ConsumerDataStandardsAustralia/projects/19)
- **Maintenance Iteration Decision Proposal:** Consultation on [Decision Proposal 364 - Maintenance Iteration 22](https://github.com/ConsumerDataStandardsAustralia/standards/issues/364)
- **Maintenance Iteration Meeting Schedule, Agenda and Meeting Notes:** [See here](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-22-Agenda-and-Meeting-Notes)

## Housekeeping
### Recording
The Maintenance Iteration Calls are recorded for note taking purposes only. All recordings are kept securely, as are the transcripts which may be made from them. No identifying material will be provided without the participant's consent. Participants may email contact@consumerdatastandards.gov.au should they have any further questions or wish to have any material redacted from the record.

### Acknowledgement of Country
We acknowledge the Traditional Custodians of the various lands on which we work today and the Aboriginal and Torres Strait Islander people participating in this call.

We pay our respects to Elders past and present and recognise and celebrate the diversity of Aboriginal peoples and their ongoing cultures and connections to the lands and waters of Australia.

### Time management of Maintenance Iteration Meetings (if required)
- After the first meeting to groom the backlog, if the number of candidates and the anticipated complexity of them indicates  timeboxing discussions is required, these time management practices will be put in place:
   - 5 minute delay will be removed. Meetings will commence at 2:00PM AEST.
   - Each discussion will be timed, if the discussion is not concluded within the allotted time, the discussion will be taken offline.
      - Allotted time will be determined based on the number of candidates in the iteration.
      - If the discussion on all issues has concluded and time remains, any issues scheduled for offline discussion can be revisited.
   - Start times will be estimated for each Domain and advertised when the Agenda is published.

# Agenda
- 15 min
  - Introductions
  - Apologies
  - Release Plan
- 100 min
  - Candidate Selection
  - Additional candidates proposed
- 5 min
  - Any other business

## Introductions

The purpose of this meeting is to confirm the candidates for MI22.  A number of items were proposed in the last meeting which were dependent on participants to review, note the actions for each item, and three new items have been proposed.

### Apologies
* Hemang Rathod is an apology for today, Mark will cover Energy issues.

## Release Plan
* Current version is 1.33.0, however the decision on [Decision Proposal 338 - Updates to Banking Products and Accounts - Binding Standards](https://github.com/ConsumerDataStandardsAustralia/standards/issues/338#issuecomment-2664265747) was made yesterday and resulting changes will be published in v1.34.0.
* Changes resulting from this MI will be published in version 1.35.0 or later.

## Candidate selection
Domain | # | Issue | Comments
| - | - | - | - | 
| MI22 | 683 | [Maintenance Iteration 22 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/683) | Two minor fixes are proposed on this issue one Energy and one Banking [Update: an additional minor fix for CX added]
| CX | 674 | [CX Guidelines - Updates stemming from 2024 Consent Review changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/674) <br>**ACTION** Participant review and feedback is welcomed.| 
| CX | 684 | [CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684) **ACTION** Participant review and comment required. | 
| Security | 650 | [Weaken JARM Encryption Requirements for ADRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/650) <br> **ACTION** Biza has more information and will post an update for further discussion. | 
| Security / <br>Register | 682 | [Spec alignment - OpenID Provider Configuration and issuer value](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/682) <br> **ACTION** Participants to consider the impact of this change for a discussion on options.|
| Register | 679 | [Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679)
| Banking | 656 |  [A status of POSTED should indicate the final update for a transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656) <br> **ACTION** Data Holders requested to comment on the accuracy of the assumption that Option one would solve the problem. | Issue [#173 Behaviour where posted transactions only have an associated date](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/173) is related 
| Banking | 553 | [Running balance available under transaction detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553) |
| Banking | 681 | [Retirement date for Get Transaction Detail V1](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/681) <br> **ACTION** Data Holders and ADRs to advise on an appropriate period of time to support V1 and V2.|
| Banking | 678 | [New Error Code for Product Data Requests where the Data Holder does not hold the required Product Reference Data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/678) |
| Energy | 680 | [Jurisdiction Code of ISO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/680) <br> **ACTION** Participants to comment on whether this could be considered a non-breaking change. |
| Energy | 677 | [Energy transaction fields should be conditional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/677) <br>  **ACTION** Participants to comment on whether this could be a non-breaking change. <br> **ACTION** Participants to consider other changes that could be made that affect the same endpoint.
| NFR | 660 | [Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) <br> **ACTION** Participants to review options and provide comment.|

## Additional candidates proposed 

**Register**

* [#671 - Remove deprecated Register scope detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/671)

**Banking**
 
* [#642 - Update guidance for Banking account rate detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/642)

**Energy**

* [#662 Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards/issues/364#issuecomment-2649770440)


## Any other business
Participants are invited to raise topics related to the Data Standards that would benefit from the groups' consideration.

## Useful Links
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