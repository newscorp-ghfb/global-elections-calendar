<!--
TEMPLATE. Copy to the target repo as .github/pull_request_template.md.
This is the GENERIC one for an app repo. dj-asg-core has its own, different
template at its .github/pull_request_template.md — do not copy that one out.
-->
## What does this PR do?
<!-- One or two sentences — what changed and why -->

## Summary of changes
<!-- Bullet points -->
-
-

## Pre-merge checklist

The commit hooks have already checked secrets, data files, notebook outputs and the commit messages — see [`dj-asg-core/guidelines/commit-standards.md`](https://github.com/newscorp-ghfb/dj-asg-core/blob/main/guidelines/commit-standards.md). The boxes below are the things no hook can check. If you're not sure what one means, ask in the PR comments rather than guessing — that's normal, not a problem.

- [ ] The hooks ran on every commit here — `prek install` is set up, and I didn't use `--no-verify`
- [ ] The PR title matches the branch: `<type>[(<scope>)]: <summary>`, with the branch's type
- [ ] No credentials, connection strings or absolute local paths (`C:/Users/...`) in the diff <!-- preflight:allow quotes the shape it warns against -->
- [ ] TLS verification is not disabled anywhere (`verify=False`, `disable_warnings`) <!-- preflight:allow quotes the shape it warns against -->
<!-- The two markers above stop preflight_scan.py reporting this checklist as a
     finding in every repo forever. They are line-scoped and the scan lists
     them back, so they suppress these lines only. Keep them on the same line
     as the text they exempt. -->

- [ ] No SQL or shell command built by string-concatenating external input
- [ ] If this adds a data dependency: the data itself is on Drive or in GCS, and the README says where
- [ ] New files are where this repo's README says they belong
- [ ] I ran `open-pr` and I understand the changes I'm committing
- [ ] I read through my own changes one more time before asking someone to review them
