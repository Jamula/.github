# Common rules

These are the shared default-branch rules for every repository in the Jamula organization. They are enforced by the organization ruleset [Default-Org-Ruleset](https://github.com/organizations/Jamula/settings/rules/16162572) (`16162572`).

A repository may add stricter rules of its own. It must not copy another repository's checks into the organization ruleset.

Observed 2026-12-20. The ruleset targets all repositories and the default branch. It has no bypass actors.

## Enforced for every repository

### Branch lifecycle

- Restrict deletions.
- Require linear history.
- Block force pushes.

### Pull request

- A pull request is required before merging.
- Required approving reviews: 0.
- All review conversations must be resolved before merge.
- Allowed merge method: squash.
- Copilot code review is requested automatically.
- Copilot reviews new pushes.
- Copilot does not review draft pull requests.

### Security

- Secret scanning alerts created by the pull request must be closed before merge.
- Both generic patterns and provider patterns block the merge.

## Common repository settings

These are set on the repositories, not copied into the organization ruleset.

- Code Quality analysis is off. CodeQL security scanning remains the code-scanning check.
- Where a repository already has a code-coverage rule, the floor is 98% line coverage and the maximum drop is 0. Games-STO, Andreja, and this `.github` repository do not have a coverage rule.
- Secret scanning, push protection, and Dependabot security updates stay enabled. They are platform checks, not extra CodeQL runs.

## Common on repository rules, not yet on the organization ruleset

Dismiss stale pull request approvals when new commits are pushed. Every repository that has its own pull-request rule already sets this. It is not part of the organization ruleset yet.

## Not common

Do not move these to the organization ruleset. They differ by repository, or one organization value would block repositories that do not have the check.

- Required status checks. Each repository names its own.
- Merge queue. Only Spellbook and SoftwareFactory use one.
- Required CodeQL result thresholds. Only some repositories set these, and the thresholds differ.
- Review of draft pull requests. Only Games-STO and Andreja request it.
- Approval of the most recent push. Only Spellbook requires it.
- Tag and release rules. Spellbook has a separate tag ruleset.

CodeQL default setup still lists `javascript` and `typescript` beside `javascript-typescript` on several repositories. GitHub did not apply a language-list trim. Live analyses already use one JavaScript/TypeScript job, so that list is not a second scan.

## Where this applies

Active repositories inherit the organization ruleset. This `.github` repository has no additional branch ruleset. BillsSorter is archived and was not used to decide the common rules.

Repository rulesets may still repeat a rule that the organization already enforces. The organization ruleset is the source for the shared rules. A repository ruleset should keep only rules that are stricter or specific to that repository.
