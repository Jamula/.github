# Organization release guidance

## Organization default

The default initial product version for Jamula repositories is **v0.1.0**.
Use a `v`-prefixed release tag, such as `v0.1.0`, for product releases.
This guidance does not define a version freeze, version-bump rules,
prerelease rules, or a release-approval process.

## Organization tag-protection intent

The intended organization ruleset applies to the `v*` tag pattern:

- Initial creation of matching tags is allowed.
- Updates to existing matching tags are blocked.
- Deletion of matching tags is blocked.
- No bypass is allowed.

## GitHub Releases and production deployment

A GitHub Release is a published record associated with a tag. Publishing a
GitHub Release does not itself deploy to production; deployment is a separate
activity and follows any applicable repository-specific procedures.

For example only, see the [Travel v0.1.0 GitHub Release](https://github.com/Jamula/Travel/releases/tag/v0.1.0).
Travel-specific Cloudflare commands and deployment procedures belong in
Travel's own documentation, not in this generic organization guidance.

## Repository-specific policies

The release policies for `FamilyHub` and `stfc` are repository-specific; they
are not the organization default. Refer to those repositories' own guidance
when working on them.
