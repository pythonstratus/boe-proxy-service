Hi Jaya,

I've attached two versions of the deck for the Micky McFall briefing. Use whichever fits.

- Short version (3 slides): the problem, why the current fix misses it, and the recommendation and asks. This meets the 3-slide limit.
- Long version (7 slides): adds a summary, the scope of the problem, a process flow, UPU API status, next steps, and a backup stats table.

Key takeaways
- 5,298 items were held in ICS2 in October 2026 for missing or invalid destination postcodes. 84% of them came from Retail.
- The problem is nationwide. Holds came from about 50 Retail districts across all four areas (Atlantic, Central, Southern and WestPac), plus about 25 commercial accounts.
- All of the holds were going to about 30 EU, EEA and Swiss destinations, in line with ICS2's scope.
- EMCDB only calls the UPU lookup when the postcode is blank. Invalid postcodes go through unchecked, so the current fix can't address most of these errors.
- Recommendation: validate or autofill the postcode when the address is entered, starting with Retail. Pursue Postal ESRI and the UPU autofill in parallel, and stand up a monthly stats dashboard.

How I analyzed the data
- I reviewed both email threads to reconstruct the timeline, how EMCDB and the UPU API currently work, and where the contract and licensing stand.
- I worked from the October 2026 extract (Oct2026-Missing Postal Codes) and confirmed the full row count of 5,298 items, which matches Barry's figure.
- I checked the reason fields. Every record carries reason code 13 (addressee postal-address locality code) with referral ERR.
- I profiled the account and destination fields to see how widely the problem is spread across districts, commercial shippers and destination countries.
- I also corrected the Qlik expression in column R. As written, it counts the prior month as well as the current one, so I adjusted it to count October only.

Open items, marked TBD in the decks
- Monthly totals: all manifests, with and without a postcode, and the UPU hit rate.
- Counts by district and by account, to pick a pilot site and the outreach targets.
- Why items flagged as blank still reach ICS2 when EMCDB is expected to fill them.

Happy to walk through it or adjust anything before the meeting.

Thanks,
Santosh
