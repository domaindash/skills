# Set up deploy tracking

The person wants DomainDash to know when they deploy, so an incident can show what changed just before it. You approve the repo in DomainDash and add one step to the GitHub Actions workflow that deploys the site. You need the project's files, so this job works in a coding assistant such as Claude Code.

It must never break a deploy. If you aren't sure where the step goes, ask.

## 1. Look, and change nothing

For each project:

1. Read the GitHub remote, the default branch and every file in `.github/workflows`. Read them as they are on the default branch, after a fetch.
2. Find the job that puts the live site online. Ignore previews, test environments, Storybook and package releases unless the person asks for them.
3. Find the site. Look for a `CNAME` file, or the live site's address in a workflow or config file, then match it with `list-sites`. One deploy often updates several sites, such as `app.example.com` and `api.example.com`. Include each one that the evidence supports.
4. If the deploy job calls a workflow kept in another repo, read that one too if you can.
5. Look for `domaindash/deploy-action`. If it's already there, plan to check it: include its repo in step 3, then compare its `team`, `sites` and `id-token: write` with what they should be.

Ask when a site is only a guess. Put the question under the plan and leave that project out until it's answered. Offer to add a missing site; never add it unasked. A connection covers one DomainDash team, and `list-sites` shows only that team. When a site isn't there, say it may be on another team or not added yet.

## 2. Show one plan and wait for a yes

List every project in one table: repo, workflow and job, sites, and what you'll do. Give a reason for each one you skip. Then say in words:

- which repos you'll approve, and for which DomainDash team
- that you'll open a pull request in each repo, and what it adds, including any permission

One yes covers the table. Don't ask again for each project unless something turns out different from the plan.

## 3. Approve the repos

Call `approve-deploy-repos` once with every repo in the plan, as `owner/repo`. Include any that already have the step; approving twice does no harm. Compare its summary with your plan. If they match, call it again with the same list and the `confirmation_code`; the yes you have covers it. If anything differs, show the person and ask.

- Leave out `branch` and `environment` unless the person asks for a limit. A branch limit refuses deploys that run from a tag or a release.
- When a workflow calls one kept in another repo, approve the repo that starts the run.
- Use `team.id` from the result in the workflow step. If a workflow already has the step with another id, tell the person and offer to fix it.
- `different_limits` means the repo was approved before with limits. Check that the workflow meets them. The tool can't change them, so give the person `settings_url`.

If you can't see the tool, the person needs to be an owner or admin, on a plan with deploy tracking, and to connect DomainDash again and tick the box that mentions GitHub repos. You can still prepare the pull requests. They can approve repos and copy the team id in DomainDash, under Settings, Developers, Changes. Until a repo is approved the step only warns, and the deploy still passes.

## 4. Edit the workflow

Work on a new branch from the default branch. If the project has uncommitted work, use a separate git worktree beside it and leave that work alone. Remove the worktree once the pull request is open, and put other projects back on the branch they were on.

Give the deploy step an `id` if it has none, and add this straight after it:

```yaml
- uses: domaindash/deploy-action@v1
  if: always()
  with:
    team: TEAM_ID_FROM_STEP_3
    sites: example.com
    version: ${{ github.ref_type == 'tag' && github.ref_name || '' }}
    status: ${{ steps.deploy.outcome }}
```

- **Why `always()` is safe.** It logs a failed deploy too. When the deploy was skipped or cancelled, the action sends nothing.
- **Pinning.** Some repos refuse any action that isn't pinned to a commit, and that can stop the deploy. Check with `gh api repos/OWNER/REPO/actions/permissions`: look at `sha_pinning_required`, and at `allowed_actions` for a list this action isn't on. If the repo requires pinning, you can't check, or the file pins its third-party actions, pin this one too, with the release in a comment, such as `# 1.0.0`. Get the commit from the `v1` tag of `domaindash/deploy-action`. Never write one from memory. Otherwise use `@v1`.
- **Permissions.** The job needs `id-token: write`. If the job lists `permissions`, add it there. If only the workflow does, add it there when it has one job; otherwise give the deploy job its own list, with everything the workflow lists plus this. If neither lists any, adding `permissions` takes away every default, so list what each step in the job uses, with at least `contents: read`. When you can't tell what a step uses, such as a script that isn't in the repo, use a separate job as below, so the deploy job stays as it is.
- **Live site and previews in one job.** Use a separate job as below, with the live deploy's own condition, for example `if: always() && github.event_name != 'pull_request'`. Then no preview is logged, and code in a pull request never runs with `id-token: write`.
- **A deploy job that only calls another workflow** has no steps. Add a job after it. It also suits a job that builds previews, and one whose permissions you can't work out:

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
          team: TEAM_ID_FROM_STEP_3
          sites: example.com
          version: ${{ github.ref_type == 'tag' && github.ref_name || '' }}
          status: ${{ needs.deploy.result }}
  ```

  `needs.deploy.result` covers the whole job. If that job also builds the site, a failed build would be logged as a failed deploy, though the site never changed. Report the deploy step in that case: add `outputs: { outcome: "${{ steps.deploy.outcome }}" }` to the deploy job, use `needs.deploy.outputs.outcome` as the `status`, and add `&& needs.deploy.outputs.outcome != ''` to the condition.

- **Version.** Drop the `version` line only if the workflow never runs on a tag or a release.
- **Self-hosted runners** need version 2.327.1 or later. An older one fails the whole job before the deploy, so check first.

Read the change back before you commit. It should add lines, and leave the deploy step's own behaviour alone. Run `actionlint` if the person has it.

## 5. Open the pull requests

Follow the repo's commit and pull request style. Say what the step does, which permission you added and why.

Commit straight to the default branch only if the person asks, and warn them first that it may start a deploy. If a branch rule refuses the push, open a pull request. Never work around the rule, merge the pull request or start a deploy yourself unless they ask.

## 6. Finish

Give the person one list: each pull request's link, anything you skipped and why. Tell them to merge, deploy, and then ask you "did the deploy arrive?" Answer that with `list-changes`. If nothing arrived, read the DomainDash step's log in the workflow run; it says why.

## Not on GitHub Actions

Point the person to Settings, Developers, Changes to create a deploy token, and to the [guide](https://docs.domaindash.io/guide/integrations/deploy-tracking) for the command. They save the token as a secret in their CI. Never ask them to paste a token into the chat.
