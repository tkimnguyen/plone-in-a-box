# Plone in a Box usage counts

Updated 2027-01-01 by `scripts/usage-stats.py`; every row is in `usage.csv`.

## Servers created on Linode

| StackScript | Servers created | Still running | As of |
|---|---:|---:|---|
| 2318969 Juizi Dashboard | 0 | 0 | 2027-01-01 |
| 692002 deprecated duplicate | 22 | 0 | 2027-01-01 |
| 931893 Plone in a Box | 21 | 0 | 2027-01-01 |

## Servers that send usage statistics

Only servers whose owners turned usage statistics on (`plone-stats`), each counted once, from its newest report; a server that hasn't reported for 8 days no longer counts as reporting.

| What | Value | Servers |
|---|---|---:|
| servers | ever reported | 0 |
| servers | reporting in the last 8 days | 0 |

## Launch Stack on AWS (template fetches by week)

CloudFormation fetches the template to show the Launch Stack page, and probably again to create the stack, so this counts interest more than servers. Curl is the release workflow's own check.

| Week of | By CloudFormation | Browsers | Curl | Other |
|---|---:|---:|---:|---:|
| 2026-12-28 | 0 | 0 | 1 | 0 |
| 2026-12-14 | 0 | 1 | 0 | 0 |
| 2026-11-30 | 0 | 0 | 5 | 0 |

## Image downloads (every pull, including CI and weekly updates)

| Package | Downloads | As of |
|---|---:|---|
| ghcr.io/collective/plone-in-a-box-backend | 695 | 2027-01-01 |
| ghcr.io/collective/plone-in-a-box-frontend | 1010 | 2027-01-01 |

## GitHub visitors by week (unique visitors are summed over the days)

Clones are left out: most come from automated services that copy public repositories, so they don't measure use. They're still in `usage.csv`.

| Week of | Repository | Views | Unique viewers |
|---|---|---:|---:|
| 2026-12-28 | tkimnguyen/plone-in-a-box | 6 | 3 |
| 2026-12-28 | collective/plone-in-a-box | 19 | 6 |
| 2026-12-21 | tkimnguyen/plone-in-a-box | 13 | 9 |
| 2026-12-21 | collective/plone-in-a-box | 26 | 13 |
| 2026-12-14 | tkimnguyen/plone-in-a-box | 14 | 10 |
| 2026-12-14 | collective/plone-in-a-box | 29 | 17 |
| 2026-12-07 | tkimnguyen/plone-in-a-box | 13 | 5 |
| 2026-12-07 | collective/plone-in-a-box | 40 | 14 |
| 2026-11-30 | tkimnguyen/plone-in-a-box | 33 | 12 |
| 2026-11-30 | collective/plone-in-a-box | 63 | 30 |
| 2026-11-23 | tkimnguyen/plone-in-a-box | 80 | 21 |
| 2026-11-23 | collective/plone-in-a-box | 87 | 35 |
| 2026-11-16 | tkimnguyen/plone-in-a-box | 85 | 12 |
| 2026-11-16 | collective/plone-in-a-box | 38 | 8 |
