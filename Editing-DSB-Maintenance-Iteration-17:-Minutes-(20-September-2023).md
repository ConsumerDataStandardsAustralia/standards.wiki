# Meeting Minutes

## Release Plan

* Current version of the standards is 1.26.0 published on 24 August 2023, refer to the [release notes](https://consumerdatastandardsaustralia.github.io/standards/includes/releasenotes/releasenotes.1.26.0.html#v1-26-0-release-notes) for details.
* MI16 Decision Proposal is being drafted ready for the Chair's approval and will likely be published in v 1.27.0

## Maintenance Iteration 17 Candidates 
The issues listed below have been proposed as candidates for this iteration.
The DSB encourages participants to review these and post comments for consideration in developing solution proposals.

NOTE: New actions from this call marked with ⚡ 

**Consumer Experience:**
- None proposed 

**Security:**
- None proposed 

**Register:**
- None proposed 

**Banking:**
- None proposed

**Energy:**
- [#587 - EnergyBillingDemandTransactionV2 - Measure Unit](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/587)
  - Schema assumes all transactions will be measured in KW, although Queensland has demand transactions in KVA.  This issue had been raised previously where the outcome was to convert KVA to KW. In order to do this a power factor is required however some customers are on basic meters which means the power factor is not available.
  - Agreed to include this item as a candidate⚡ 
- [#613 - Time format change request for Energy Plan Data](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/613)
  - Request to retain time format of HH:MM because there's no way to obtain the offset.
  - Agreed to include this item as a candidate⚡ 

**Common:**
- None proposed

**Schema:**
- None proposed

**Errors:**
- None proposed

**NFRs:**
- None proposed

**Documentation:**
- See [#612 – Maintenance Iteration 17 Holistic Feedback](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/612) for minor documentation updates and other amendments.

## Other business
- None raised

## Next Steps
- DSB will analyse the issues identified as candidates to understand requirements for industry consideration.