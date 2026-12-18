# streak-keeper

A GitHub Action commits one line to `log.txt` every day at 04:00 UTC (noon Philippine time), so the contribution streak keeps going even on days I don't code.

- Runs in GitHub's cloud; no computer needs to be on.
- Run it by hand: **Actions → Daily streak commit → Run workflow**.
- Change the time: edit the `cron` line in `.github/workflows/daily.yml`.
