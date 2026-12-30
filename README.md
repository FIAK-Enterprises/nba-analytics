# FIAK Enterprises — NBA Analytics

Quantitative basketball research, tracking tools, and outlier scouting models by Fahad Iqbal.

Live site: `https://fiak-enterprises.github.io/nba-analytics/`

## Active Modules
- **01 — True Contest** (`/nba-analytics/true-contest/`): Possession-normalized shot-contest impact across six NBA.com Second Spectrum spatial zones, regularized with 2025–26 out-of-sample validated Empirical Bayes priors.

## Automated Updates
- **GitHub Actions:** `.github/workflows/daily-update.yml` runs daily at 11:00 UTC (6:00 AM ET) and can also be triggered manually via **Actions → Daily NBA True Contest Update → Run workflow**.
- **Local Fallback:** Because `stats.nba.com` occasionally rate-limits cloud runner IPs, run `bash scripts/update_local.sh` from your local clone to refresh and push in one step.
