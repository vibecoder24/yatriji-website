# yatriji.com

A copy of the TrailsUnseen site, served at yatriji.com.

**Do not edit the site here.** Everything except this file, `CNAME` and `.github/` is overwritten from [trailsunseen/website](https://github.com/trailsunseen/website), which is what trailsunseen.com serves. Change the site there and this copy follows.

## How it stays the same

The job in `.github/workflows/sync.yml` runs twice an hour. If the site in trailsunseen/website has changed, it copies it here and GitHub Pages publishes it.

To copy straight away, without waiting: Actions, "Copy from trailsunseen.com", Run workflow. Or:

```bash
gh workflow run sync.yml -R vibecoder24/yatriji-website
```

GitHub switches the job off if this repo sees no change for 60 days. Switch it on again under Actions.

## What differs from trailsunseen.com

Only `CNAME`, which holds the address. The pages are the same files, so each still names its trailsunseen.com address as the main one for search engines.

The live repo's `tests/` and `deploy.sh` are not copied.
