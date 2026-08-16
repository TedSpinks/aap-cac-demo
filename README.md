# AAP CaC Demo Repo

Minimal repo for the "Platform Shared" AAP project.

`site.yml` is deliberately trivial:
- Runs with `connection: local`, so it works regardless of what's in the target inventory — no real SSH access needed.
- Takes two variables, `target` (string) and `dry_run` (bool), meant to be supplied by a job template survey.
- `dry_run` drives Ansible's real per-task `check_mode`, so toggling it in the survey demonstrates actual check mode, not a simulated one.
- Writes a small marker file to `/tmp` on the execution node as visible proof the job ran.

Not meant to do anything useful beyond exercising job templates, surveys, and workflows in AAP.
