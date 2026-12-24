# Work through an outage

The person may be under pressure from a client. Lead with the state of the site.

## Gather

1. Call `get-site` with the domain.
2. If there is an open incident, call `get-incident` with its id. Look at which locations saw the problem.
3. Call `search-guides` with the check type and, if `get-site` gives one, the error code.
4. If the last check is more than 10 minutes old, offer to run a new one. Call `run-check`, wait, then call `get-check`.

If the domain isn't on the team, use `run-check` with all four check types.

## Work out where the fault is

Check in this order, because an earlier fault causes the later ones:

1. **Domain registration.** An expired or suspended domain takes down the site and its email. The registrar fixes this.
2. **DNS.** If the domain doesn't resolve, or its records changed around the time the trouble started, look at whoever runs the DNS.
3. **SSL certificate.** The server may be fine while browsers show visitors a warning. The hosting company or a developer fixes this.
4. **The server.** No response points to hosting. A 5xx code points to the site's code or its server. A 403 can mean a firewall is blocking our checks, so ask the person to open the site.

If one location fails and the others work, say the problem may be local to that region.

## Tell the person

- The state now, and since when.
- The most likely cause, and which result makes you think so.
- What to do, in order, and who does each step. Link the guide you used.

## Draft the message to the client

Offer this once the person understands the problem. Keep it under 100 words, with no technical terms:

> Hi [name], your website has been unavailable since [time]. We're working on it with [who]. I'll update you by [time].

- Leave the person to fill in names, promises and the time of the next update.
- Name a cause only if the data confirms it.
- Once the site is back, offer a second message: how long it was down, what fixed it, and what will stop it happening again. Ask the person for the last two.
