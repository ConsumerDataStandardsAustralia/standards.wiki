## Meeting Details
- **Date and time:** 05/03/2025, 2:00pm – 4:00pm AEDT
- **Location:** Microsoft Teams [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_NGQ2OTQwNTUtYjczZi00OWIyLTlmYTQtYmE2ZTMyYzVmMzll%40thread.v2/0?context=%7b%22Tid%22%3a%22e99d2042-c1e3-4d13-a60e-20d3bb39177c%22%2c%22Oid%22%3a%2262e6f9ec-e9d9-4a08-8f58-0a9463fccac8%22%7d)
- **Dial-in details:**
  - Meeting ID:  463 293 161 365   
  - Passcode: 7mH3c3TR 
- **Chair:** Elizabeth Arnold, DSB
- **MI Solution Architect:** Nils Berge 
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
  - Release Plan
- 100 min
  - Candidate Discussion
- 5 min
  - Any other business

## Introductions

Today we're proposing discussion on four of the 16 confirmed candidates in MI22, (identified with a :bulb: on the agenda) plus four issues with outstanding actions. The remaining issues won't be discussed unless attendees have something to contribute.
 
The order for discussion on each domain is:
- CX
- Security
- Register
- Energy
- NFR
- Banking

## Release Plan
* Current version is 1.33.0 
* Changes arising from the Chair's decision on DP 338 for Banking and DP 361 LCCD for Energy will be published in v1.34.0
* Changes resulting from this MI will be published in version 1.35.0 or later

## MI22 Candidates 
Domain | # | Issue | Comments
| - | - | - | - | 
| MI22 | 683 | [Maintenance Iteration 22 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/683) |
| CX | 674 | [CX Guidelines - Updates stemming from 2024 Consent Review changes](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/674) | Refer to latest comments on the issue for updates.
| CX | 684 | [CX Guidelines - ADI or NBL to hold CDR data as a DH](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/684) | Refer to latest comments on the issue for updates.
| Security | 650 | [Weaken JARM Encryption Requirements for ADRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/650) <br> **ACTION** Data Holders to raise any concerns with the removal of the 'MAY' statement. | Outcome would be that Data Holders cannot require authorization response encryption.
| Security / Register | 682 | [Spec alignment - OpenID Provider Configuration and issuer value](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/682) |
| Register | 679 | [Update SSA specification](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/679) <br> **ACTION** Data Holders to raise any concerns with making some SSA fields modifiable to support ADR updates.|
| Register | 671 | [Remove deprecated Register scope detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/671)| Deprecated sector-specific scope detail will be removed.
| Energy | 680 | [Jurisdiction Code of ISO](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/680) | Proposing to close this issue, value not expected to be shared.
| Energy | 677 | [Energy transaction fields should be conditional](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/677) | Support for a non-breaking change noted.
| Energy | 662 | [Extend Get Generic Plan Detail to include a new field: tariffCode](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/662)| :bulb: For discussion
| NFR | 660 | [Revise the Availability Requirements NFRs](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/660) <br> **ACTION** Participants to review options and provide comment. | :bulb: For discussion
| Banking | 656 |  [A status of POSTED should indicate the final update for a transaction](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656) | :bulb: For discussion. See [proposed change](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/656#issuecomment-2668073662) 
| Banking | 553 | [Running balance available under transaction detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/553) <br> **ACTION** Participants to provide views on wording that provides the clearest interpretation | :bulb: For discussion
| Banking | 681 | [Retirement date for Get Transaction Detail V1](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/681) | Proposed as 10th November 2025.
| Banking | 678 | [New Error Code for Product Data Requests where the Data Holder does not hold the required Product Reference Data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/678) | Discussion and comments appear to show lack of support for this change. [#561 - Update Register API to return separate PRD and status/outage endpoint](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/561) deals with a similar scenario.
| Banking | 642 | [Update guidance for Banking account rate detail](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/642) | Change to guidance regarding provision of rate fields.
| Banking | TBA | [Additional credit card fields](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/471) <br> **ACTION** SISS Data Systems to create a more specific CR to be considered as a candidate in this (or future) MI.
| Banking | TBA | **ACTION** Frollo to summarise of key aspects from issues [#283](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/283), [#284](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/284), [#567](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/567) and [#569](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/569) in a new CR to be considered as a candidate in this (or future) MI. Further discussion with DSB may be required. |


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