# Review all sites

The person wants to know what to do this week, across every client.

## Gather

1. Call `get-team-summary`.
2. Call `list-incidents` with `state` set to `all` and `since` set to 7 days ago.
3. If `more_watch_count` is above zero, call `list-sites` with `health` set to `needs_attention`, then again with `down`.
4. Call `get-site` for each site that is Down or has an Urgent incident. Stop at five and list the rest by name.

## Write

Keep it under 250 words. Leave out a section that has nothing in it.

1. **Do first.** The most useful action this week, and why.
2. **Down or needs attention.** One line a site: what is wrong, since when, and who can fix it (the hosting company, the domain registrar or a developer).
3. **Happened last week.** Incidents that are over. Point out a site that had two or more, because the client may have noticed.
4. **Coming up.** Certificates and domains that expire within 30 days, soonest first. Many certificates renew on their own, so ask the person to confirm those. A domain needs someone to check the registrar's renewal and payment details.
5. **The rest.** How many sites are Healthy, and how many are waiting for a result or paused. Name the paused sites, in case someone forgot to resume them.

Then offer one next step, such as looking into the worst site or drafting a message to that client.
