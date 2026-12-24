# Write a client's monthly report

The client reads this, so write for someone who doesn't know what a server is.

## Gather

1. Call `get-site-report` with the domain and the month as `YYYY-MM`. It covers last month if you leave the month out.
2. Follow `coverage.note` and `incidents_note` if they are set. If there is no uptime figure, tell the person and stop.
3. For each incident where the site was down, call `get-incident`. Leave out notes the team wrote (source `user`) that aren't public, and tell the person if one matters.

For several clients, finish one report before you start the next. Never mention one client in another's report.

## Write

Under 200 words, ready to paste into an email:

1. One sentence on how the month went.
2. Uptime and average response time. Add what the uptime means in minutes or hours down.
3. Each incident: the date, how long it lasted and what visitors saw.
4. Anything to plan for. Mention a certificate or domain only if it expires within 60 days, and say that is as of today.

If `period.finished` is false, say the month is still in progress.

Report problems as they happened. A client who finds a hidden outage stops trusting the report.

## Hand it over

After the report, list what the person should check or add before they send it:

- what they did to fix each incident
- work they did for the client that month, which DomainDash can't see
- any expiry date we last checked more than 7 days ago
