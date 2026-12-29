<a href="https://domaindash.io"><img src=".github/assets/header.webp" alt="DomainDash. Look after client sites. Just ask. Claude explains why acmecorp.com is down and drafts a message to the client." width="100%"></a>

# DomainDash skills

Ask Claude, ChatGPT or another assistant which client sites need you today, and get an answer you can act on. [DomainDash](https://domaindash.io) checks each site's uptime, SSL certificate, DNS and domain registration. This skill teaches your assistant to turn those checks into the work an agency does each week.

```text
/plugin install domaindash --marketplace domaindash/skills
```

Not using Claude Code? See [Install](#install).

[Website](https://domaindash.io) · [Guide](https://docs.domaindash.io/guide/integrations/connected-apps) · [Docs](https://docs.domaindash.io) · [Pricing](https://domaindash.io/pricing) · [Contact](https://domaindash.io/contact)

![Claude answers "Give me the Monday review of our sites". It puts a domain that expires in 9 days first, then covers a slow site, last week's outage and a certificate to renew.](.github/assets/weekly-review.webp)

<p align="center"><sub>A real answer in Claude Code, using a demo team's sites.</sub></p>

## What you can ask

| You want | Try asking | What you get |
| --- | --- | --- |
| [A weekly review](skills/domaindash/references/weekly-review.md) | "Give me the Monday review of our sites." | What to do first, then problems, last week's incidents and renewals due within 30 days |
| [Help with an outage](skills/domaindash/references/outage.md) | "example.com is down. Work out why and draft a message to the client." | The likely cause, who can fix it and a message without jargon |
| [A client report](skills/domaindash/references/client-report.md) | "Write last month's report for example.com." | An email with uptime, response time and incidents, plus a list of what to add before you send it |
| [A look at a prospect](skills/domaindash/references/domain-review.md) | "Check these ten domains before my pitch tomorrow." | A table of expiry dates and faults, with the findings worth raising |
| [Deploy tracking](skills/domaindash/references/deploy-tracking.md) | "Set up DomainDash deploy tracking for this project." | A pull request that logs each deployment, so an incident shows what changed before it. Needs a coding assistant such as Claude Code |

### Client reports you can paste into an email

The report covers a calendar month in plain words. DomainDash can't know how you fixed a problem, so your assistant leaves a gap for you to fill in.

![Claude writes a November report for a client: 99.9% uptime, a 0.4 second average response time and one 42-minute outage, with a gap for the cause.](.github/assets/client-report.png)

### It asks before it changes anything

If you allow changes, your assistant can add a site, or pause and resume its checks. DomainDash describes each change first and waits for a second request to confirm it. The skill tells your assistant to get your yes in between.

![Claude is asked to pause checks on a site. It explains that nobody will hear about an outage while checks are paused, then asks whether to go ahead.](.github/assets/confirm-a-change.png)

## Install

You need a DomainDash team on a trial, Pro or Business plan. [Start a free trial](https://domaindash.io) if you don't have one. You won't need a card.

**Claude Code.** The plugin adds the skill and the DomainDash connector:

```text
/plugin install domaindash --marketplace domaindash/skills
```

**Other assistants.** Add the skill with the [skills CLI](https://skills.sh), or copy `skills/domaindash` into your assistant's skills folder:

```sh
npx skills add domaindash/skills
```

Then add this address to your assistant as a new connector:

```text
https://api.domaindash.io/mcp
```

## Connect your team

Your assistant opens DomainDash in your browser. Sign in, pick a team and choose **Allow access**.

<p align="center">
  <img src=".github/assets/connect.png" alt="The DomainDash page for connecting Claude to a team. It lists what Claude can see, with an empty box for letting it add sites and pause or resume checks." width="480">
</p>

Members may need approval from an owner or admin first. The [connected apps guide](https://docs.domaindash.io/guide/integrations/connected-apps) covers that, and how to disconnect an assistant later.

## What it can access

- **One team.** Your assistant sees the sites, incidents and check history of the team you pick, and none of your other teams.
- **Your check allowance.** New checks count towards your plan's monthly allowance. Reading results you already have uses none of it.
- **Changes, if you allow them.** Owners and admins can tick a box to let it add, pause and resume sites. On a team with deploy tracking, the same box lets it approve GitHub repos. It can't delete a site or add one that costs extra.
- **Your provider's terms.** Your assistant sends what it reads to its own provider, such as Anthropic or OpenAI. Read our [privacy policy](https://domaindash.io/privacy) for how we handle your data.

This repository contains instructions and no scripts. The skill never asks for a password or key.

## What DomainDash checks

- [Uptime and response time](https://domaindash.io/features/uptime-monitoring), as often as every minute
- [SSL certificates](https://domaindash.io/features/ssl-monitoring), including expiry
- [Domain registration](https://domaindash.io/features/domain-monitoring), so a client's domain doesn't lapse
- DNS records

DomainDash also keeps a record of your [incidents](https://domaindash.io/features/incidents) and hosts [status pages](https://domaindash.io/features/status-pages) for your clients. You can [check a domain](https://domaindash.io/check) now without an account.

## Help and feedback

Email [inbox@domaindash.io](mailto:inbox@domaindash.io) if something doesn't work, or if there's a job you'd like the skill to cover. Please email security reports to the same address.

## Working on the skill

[`SKILL.md`](skills/domaindash/SKILL.md) holds the rules for all jobs, and each job has its own file in [`references`](skills/domaindash/references). Try your changes in Claude Code, then validate them:

```sh
claude --plugin-dir .
claude plugin validate .
```

Give your pull request a [conventional commit](https://www.conventionalcommits.org) title, such as `feat:` or `fix:`. release-please uses it to work out the next version.

## License

[MIT](LICENSE) © DomainDash Platforms Ltd
