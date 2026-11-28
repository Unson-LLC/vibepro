# CI runner backup for verify-skill

VibePro's public `.github/workflows/verify-skill.yml` retains the runner backup
switch from UNS-523. When the effective Actions variable `CI_RUNNER_BACKUP` is
`on`, the job uses `ubuntu-latest`. Otherwise it uses
`[self-hosted, Linux, X64, wsl-linux, nucbox-evo-x2]`. A repository variable
takes precedence over the organization variable.

The CI, CodeQL, npm publish, and post-merge release workflows use fixed runner
assignments. Jobs that require GitHub-hosted runners, including npm Trusted
Publishing, keep their hosted assignments.

During an outage, let active verify-skill attempts finish or cancel an approved
superseded attempt before retrying. Set the variable for VibePro and retry the
intended run once. Check the selected runner and record the run URL, head SHA,
and conclusion. Changing the variable leaves queued and running jobs in place.

After the primary runner recovers, let backup attempts finish and restore the
prior variable value. Verify that a subsequent run uses the self-hosted labels.
If an inherited organization value is still `on`, set a repository override
to `off` to return VibePro to its self-hosted runner.
