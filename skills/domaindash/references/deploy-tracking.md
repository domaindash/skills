# Set up deploy tracking

The person wants DomainDash to know when they deploy, so an incident can show what changed just before it. You approve the repo in DomainDash and add one step to the GitHub Actions workflow that deploys the site. You need the project's files, so this job works in a coding assistant such as Claude Code.

It must never break a deploy. If you aren't sure where the step goes, ask.

## 1. Look, and change nothing

For each project:

1. Read the GitHub remote, the default branch and every file in `.github/workflows`. Read them as they are on the default branch, after a fetch.
2. Find the job that puts the live site online. Ignore previews, test environments, Storybook and package releases unless the person asks for them.
3. Find the site. Look for a `CNAME` file, a production URL or a health check address, then match it with `list-sites`. One deploy often updates several sites, such as `app.example.com` and `api.example.com`. Include each one that the evidence supports.
4. Look for `domaindash/deploy-action`. If it's already there, the project is set up.

Ask when a site is only a guess. If the site isn't in DomainDash, say so and offer to add it. A connection covers one DomainDash team, so skip projects whose sites belong to another team and say why.

## 2. Show one plan and wait for a yes

List every project in one table: repo, workflow and job, sites, and what you'll do. Give a reason for each one you skip. Then say in words:

- which repos you'll approve, and for which DomainDash team
- that you'll open a pull request in each repo, and what it adds, including any permission

One yes covers the table. Don't ask again for each project unless something turns out different from the plan.

## 3. Approve the repos

Call `approve-deploy-repos` once with every repo. Compare its summary with your plan. If they match, call it again with the same list and the `confirmation_code`; the yes you have covers it. If anything differs, show the person and ask.

- Leave out `branch` and `environment` unless the person asks for a limit. A branch limit refuses deploys that run from a tag or a release.
- When a workflow calls one kept in another repo, approve the repo that starts the run.
- Keep `team.id` from the result for the workflow step.
- `different_limits` means the repo was approved before with limits. Check that the workflow meets them. The tool can't change them, so give the person `settings_url`.

If you can't see the tool, the person needs to be an owner or admin, on a plan with deploy tracking, and to connect DomainDash again and tick the box that mentions GitHub repos. You can still prepare the pull requests. They can approve repos and copy the team id in DomainDash, under Settings, Developers, Changes. Until a repo is approved the step only warns, and the deploy still passes.

## 4. Edit the workflow

Work on a new branch from the default branch. If the project has uncommitted work, use a separate git worktree and leave that work alone.

Give the deploy step an `id` if it has none, and add this straight after it:

```yaml
- uses: domaindash/deploy-action@v1
  if: always()
  with:
    team: team_abc123
    sites: example.com
    version: ${{ github.ref_type == 'tag' && github.ref_name || '' }}
    status: ${{ steps.deploy.outcome }}
```

- **Follow the file's habits.** If its actions are pinned to a commit, pin this one too, with the version in a comment. Look the commit up; never write one from memory.
- **Permissions.** The job needs `id-token: write`. If the job lists `permissions`, add it there. If only the workflow does, add it there, or give the job its own full list. If neither lists any, adding `permissions` takes away every default, so work out what each step in the job uses and keep that, with at least `contents: read`.
- **Live site and previews in one job.** Copy the live deploy step's own condition, for example `if: always() && github.event_name != 'pull_request'`. Otherwise a preview is logged as a deploy.
- **A deploy job that only calls another workflow** has no steps. Add a job after it:

  ```yaml
  log-deploy:
    needs: [deploy]
    if: always()
    runs-on: ubuntu-latest
    permissions:
      id-token: write
    steps:
      - uses: domaindash/deploy-action@v1
        with:
          team: team_abc123
          sites: example.com
          status: ${{ needs.deploy.result }}
  ```

- **Version.** Drop the `version` line if the workflow never runs on a tag or a release.
- **Self-hosted runners** need version 2.327.1 or later. An older one fails the whole job before the deploy, so check first.

Read the change back before you commit. It should add lines, and leave the deploy step's own behaviour alone. Run `actionlint` if the person has it.

## 5. Open the pull requests

Follow the repo's commit and pull request style. Say what the step does, which permission you added and why.

Commit straight to the default branch only if the person asks, and warn them first that it may start a deploy. If a branch rule refuses the push, open a pull request. Never work around the rule, merge the pull request or start a deploy yourself unless they ask.

## 6. Finish

Give the person one list: each pull request's link, anything you skipped and why. Tell them to merge, deploy, and then ask you "did the deploy arrive?" Answer that with `list-changes`. If nothing arrived, read the DomainDash step's log in the workflow run; it says why.

## Not on GitHub Actions

Point the person to Settings, Developers, Changes to create a deploy token, and to the [guide](https://docs.domaindash.io/guide/integrations/deploy-tracking) for the command. They save the token as a secret in their CI. Never ask them to paste a token into the chat.
