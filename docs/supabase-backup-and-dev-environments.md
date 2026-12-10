# Proposal: Supabase backups and development environments

Addresses issue #13. This is an exploratory proposal for maintainers to review. It changes no infrastructure, permissions, or workflows.

## Summary

| Area | Recommendation |
|------|----------------|
| Backups | A scheduled GitHub Actions job runs `supabase db dump`, encrypts the result, and stores it with a short retention period. A maintainer also keeps a monthly offline copy. |
| Development | Developers work on a local Supabase stack (Docker) with synthetic seed data. A second free Supabase project is optional and used only as shared staging. |
| Production access | Production credentials stay with one or two maintainers. Developers do not get production dashboard or database access. Migrations reach production only through the existing workflow. |
| Cost | $0. Everything below uses the Free plan, the Supabase CLI, and GitHub Actions. |

## Where we are today

- The project is on the Supabase Free plan. Developers share access to the production database to inspect tables and test changes.
- `.github/workflows/supabase-migrations.yml` applies `supabase/migrations/**` to production when changes land on `main`. The job runs in the GitHub `production` environment.
- The repository has **no baseline schema**. No migration contains a `CREATE TABLE`, and the view `public_requests` is not defined in any migration. There is also no `supabase/config.toml` and no `seed.sql`. A fresh database cannot be rebuilt from this repository alone. This is the main blocker for both restores and local development.
- The repository is **public**. Anything the backup job produces must be treated as publicly reachable unless it is encrypted or stored elsewhere. The data includes developer names and emails.

## Free plan limits that matter

Checked against Supabase documentation in December 2026. Confirm before relying on them, because limits change.

- **No automatic backups and no point-in-time recovery.** These start on the Pro plan ($25/month, daily backups kept 7 days). Supabase's guidance for Free projects is to export data regularly with the CLI.
- **Inactivity pause.** A Free project with too little database activity over a week is paused. A paused project can be restored from the dashboard for 90 days.
- **Two active projects.** The quota is counted across the Owner and Admin members of an organization, so a volunteer's other projects can use it up.
- **500 MB database size** per active project.
- **No branching.**

## 1. Backups

### Recommended approach

A weekly (or daily, if the data changes often) GitHub Actions job that:

1. Runs `supabase db dump` for the schema and again with `--data-only` for the data.
2. Encrypts both files with [age](https://github.com/FiloSottile/age) using a **public key** stored in the repository. Only maintainers hold the private key.
3. Uploads the encrypted file as a workflow artifact with 30 days of retention.

Why encrypt: the repository is public, and artifacts on public repositories can be downloaded by other GitHub users. Plain-text dumps must never be uploaded as artifacts.

Additionally, one maintainer downloads and keeps one encrypted dump each month somewhere outside GitHub. This covers the case where the repository or the org is lost.

A draft workflow is in the appendix. It is untested and not enabled.

### Things to verify before enabling

- **Connection string.** The direct database host on the Free plan may be IPv6-only, and GitHub-hosted runners are IPv4. Use the pooler connection string from the Supabase dashboard if the direct one fails.
- **Which schemas to dump.** Decide whether the `auth` schema (user accounts) is included. It holds personal data, and it is the part that is hardest to recreate.
- **Scheduled workflows on public repositories** are disabled by GitHub after about 60 days without repository activity. Someone needs to notice. A failure notification helps.
- **Pause prevention.** A scheduled dump may or may not count as the "user database activity" Supabase looks at. Do not rely on it as a keep-alive.

### Restore runbook (to be tested)

1. Create or pick an empty target project (never restore directly over production without a second maintainer reviewing).
2. Decrypt: `age -d -i backup.key schema.sql.age > schema.sql`, and the same for the data file.
3. Apply the schema, then the data, with `psql "$TARGET_DB_URL" -f schema.sql` and then `-f data.sql`.
4. Check row counts on `developers`, `projects`, `requests`, and `project_assignments`, and open `/queue` and `/developers` against the restored project.

**A restore test should be done once before this is considered finished, and then every quarter.** An untested backup is not a backup.

## 2. Development environments

### Options

| Option | Pros | Cons |
|--------|------|------|
| **Local Supabase** (`supabase start`) | Free. Safe to break. No shared state. Works offline. Tests migrations exactly as production will run them. | Needs Docker and a reasonably powerful machine (the CLI recommends about 7 GB of RAM). Needs the baseline schema first. |
| **Second free Supabase project** (shared staging) | Close to production. Good for demos and for previews. | Uses one of the two free project slots, which may be counted against a volunteer's quota. Pauses after a week of inactivity. Shared state is easy to break. |
| **Both** | Local for daily work, staging for a final check before merge. | More to maintain. |

### Recommendation

Local Supabase as the default for every developer. Add a staging project only if the quota allows and the team wants one. Preview deployments (for example on Vercel) should be pointed at the staging project, or at local data, and never at production keys.

### Prerequisite: a baseline schema

1. Run `supabase init` and commit `supabase/config.toml`.
2. Run `supabase db pull` against production to capture the current schema as a baseline migration. This also records the baseline as applied in the remote migration history.
3. Decide how the baseline relates to the existing migration files. The cleanest option is to treat the baseline as the new starting point, keep the older files in git history only, and use `supabase migration repair` so production's history still matches. This needs a maintainer who understands the existing history. It should be reviewed carefully before it touches production.
4. Verify with `supabase db reset` on a clean machine. It should finish with no errors.

### Test data

Add `supabase/seed.sql` with **synthetic** developers, projects, requests and assignments. Cover the availability cases from `src/lib/developers.ts`: no assignments, ended assignments, open-ended assignments, future end dates, and former members. Never seed from a production dump.

## 3. Production access

| Change | Effect |
|--------|--------|
| Limit the Supabase dashboard and database password to one or two maintainers. | Removes the main path to accidental deletion. |
| Developers use local Supabase for inspection and testing. | They no longer need production for day-to-day work. |
| Keep schema changes going through migrations and the existing workflow only. | Every production change is reviewed and recorded. |
| Protect `main` (pull request and at least one review required). | Nothing reaches production unreviewed. |
| Add required reviewers to the GitHub `production` environment. | A second person approves each production migration run. |
| Keep `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ACCESS_TOKEN`, and `SUPABASE_DB_PASSWORD` only in the production environment, the hosting provider's production settings, and the maintainers' password manager. | Contributors and forks can't read them. |
| Rotate the database password and tokens when a maintainer leaves. | Closes the gap left by shared access. |

If someone occasionally needs to look at production data, give them a read-only Postgres role limited to non-personal views, rather than the dashboard login. This is optional and needs its own review.

## Costs and maintenance

- Cost: $0 as long as the project stays inside the Free limits. Database size (500 MB) is the one to watch.
- Maintenance: check that the backup job is green weekly, run a restore test quarterly, rotate secrets when maintainers change, and re-run `supabase db pull` checks when the schema is changed outside migrations.

## Risks

- Backups are only as good as the encryption key. Losing the private key means losing the backups. Keep it in two places.
- Free plan limits can change. Revisit this proposal if Supabase changes the Free plan or if the data grows beyond 500 MB.
- If the team's data becomes critical, the Pro plan's daily backups and point-in-time options are the straightforward upgrade. That is a decision for maintainers, not part of this proposal.

## Suggested follow-up issues

1. Add `supabase/config.toml` and a baseline schema, and verify `supabase db reset`.
2. Add `supabase/seed.sql` with synthetic data, and document local setup in the README.
3. Add the scheduled encrypted backup workflow, then run and document a restore test.
4. Review production access: dashboard members, secrets, branch protection, and `production` environment reviewers.
5. Point preview deployments at non-production Supabase credentials.

## Acceptance criteria from #13

- [x] Free backup options evaluated (section 1)
- [x] Practical backup and restore approach recommended (section 1)
- [x] Development environment options evaluated (section 2)
- [x] Production access recommendations documented (section 3)
- [x] No paid services required
- [ ] Approach reviewed with maintainers

## Sources

- Supabase pricing: https://supabase.com/pricing
- Project pausing: https://supabase.com/docs/guides/platform/free-project-pausing
- Billing FAQ (free project quota): https://supabase.com/docs/guides/platform/billing-faq
- Local development workflow: https://supabase.com/docs/guides/local-development/cli-workflows
- CLI reference: https://supabase.com/docs/reference/cli

## Appendix: draft backup workflow (untested, not enabled)

Save as `.github/workflows/supabase-backup.yml` only after maintainers approve this proposal and the secrets exist.

```yaml
name: Supabase encrypted backup

on:
  schedule:
    - cron: "17 5 * * 1" # weekly, Monday 05:17 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  backup:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: supabase/setup-cli@v1
        with:
          version: latest

      - name: Install age
        run: sudo apt-get update && sudo apt-get install -y age

      - name: Dump schema and data
        run: |
          supabase db dump --db-url "$SUPABASE_DB_URL" -f schema.sql
          supabase db dump --db-url "$SUPABASE_DB_URL" --data-only -f data.sql
        env:
          SUPABASE_DB_URL: ${{ secrets.SUPABASE_DB_URL }}

      - name: Encrypt (never upload plain-text dumps)
        run: |
          age -r "$BACKUP_AGE_PUBLIC_KEY" -o schema.sql.age schema.sql
          age -r "$BACKUP_AGE_PUBLIC_KEY" -o data.sql.age data.sql
          shred -u schema.sql data.sql
        env:
          BACKUP_AGE_PUBLIC_KEY: ${{ vars.BACKUP_AGE_PUBLIC_KEY }}

      - uses: actions/upload-artifact@v4
        with:
          name: supabase-backup-${{ github.run_id }}
          path: |
            schema.sql.age
            data.sql.age
          retention-days: 30
```
