# yatriji.com

A copy of the TrailsUnseen site, served at yatriji.com.

**Do not edit the site here.** Everything except this file, `CNAME` and `.github/` is overwritten from [trailsunseen/website](https://github.com/trailsunseen/website), which is what trailsunseen.com serves. Change the site there and this copy follows.

## How it stays the same

The job in `.github/workflows/sync.yml` copies the site here when the one in trailsunseen/website has changed, and GitHub Pages publishes it.

Start it after every publish to trailsunseen.com: Actions, "Copy from trailsunseen.com", Run workflow. Or:

```bash
gh workflow run sync.yml -R vibecoder24/yatriji-website
```

The job also runs by itself, but do not count on it being quick. It asks GitHub for a run every ten minutes, and GitHub runs far fewer than it is asked for on this account: hours can pass between runs.

GitHub switches the schedule off if this repo sees no change for 60 days. Switch it on again under Actions.

## What differs from trailsunseen.com

Only `CNAME`, which holds the address. The pages are the same files, so each still names its trailsunseen.com address as the main one for search engines.

The live repo's `tests/` and `deploy.sh` are not copied.
