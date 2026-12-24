# DomainDash skills

Look after client websites from Claude, ChatGPT or another assistant. [DomainDash](https://domaindash.io) checks uptime, SSL certificates, DNS and domain registration. This skill shows your assistant how to use those checks for the jobs an agency does each week.

## What you can ask

- "Give me the Monday review of our sites."
- "example.com is down. Work out why and draft a message to the client."
- "Write last month's report for example.com."
- "Check these ten domains before my pitch tomorrow."
- "Pause checks on example.com while we move it."

## Install

In Claude Code, which adds the connector too:

```text
/plugin install domaindash --marketplace domaindash/skills
```

With the skills CLI:

```bash
npx skills add domaindash/skills
```

Or copy `skills/domaindash` into your assistant's skills folder.

## Connect DomainDash

The skill needs the DomainDash connector and a team on a trial, Pro or Business plan. Add this address to your assistant as a new connector, then sign in and choose your team:

```text
https://api.domaindash.io/mcp
```

The [connected apps guide](https://docs.domaindash.io/guide/integrations/connected-apps) covers each step, including who on your team can connect.

## What it can access

Your assistant can read the sites, incidents and check history of the team you choose, and run checks from your monthly allowance. It can add, pause or resume sites only if an owner or admin allows that when they connect. It can't delete anything.

Your assistant sends what it reads to its own provider. This repository has no scripts, and the skill never asks for a password or key.

## Help

Email [inbox@domaindash.io](mailto:inbox@domaindash.io) or read the [docs](https://docs.domaindash.io). Our [privacy policy](https://domaindash.io/privacy) covers how we handle your data.

## License

MIT
