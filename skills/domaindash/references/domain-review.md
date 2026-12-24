# Check domains before a pitch or a handover

The person wants to know the state of domains they don't look after yet.

## Before you run it

1. Tidy the list. Remove duplicates and reduce each URL to its host.
2. Work out the cost. All four check types on 10 domains is 40 checks from the monthly allowance. Tell the person the total, and offer SSL and domain registration alone if they want fewer.
3. Split a list of more than 50 domains into several calls.

## Run it

1. Call `run-check` with the domains and the check types. Set your own `idempotency_key`, so a retry doesn't use the allowance twice.
2. Wait a few seconds, then call `get-check` with the id. Repeat until it is complete. If it is still running after two minutes, share what you have and offer to look again.
3. If `has_more` is true, call `get-check` again with the next `page`.

## Report

Start with a table: the domain, whether it responds, when the certificate expires and when the domain expires. Sort the most serious first.

Then give the findings worth raising. For each one, say what a visitor or the business would notice, and what fixing it involves.

Keep to what one check can show:

- It is one moment from one location. It can't show uptime or how often a site goes down.
- A slow response once is not a slow site.
- Some registries hide expiry dates. Write "not published" for those.
- Put a failed lookup down as "couldn't check". It isn't a fault with the site.

For a pitch, help the person raise a finding as something useful to know. Don't suggest that the site was hacked or that the current supplier was careless.

If they win the work, offer to add the sites to DomainDash.
