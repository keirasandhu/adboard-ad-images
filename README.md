# Adboard Ad Swipe — Image Assets

Static CDN host for the Adboard.io marketing ad swipe file. Each folder contains static image snapshots and video poster frames pulled from the public Meta Ad Library, organized by advertiser.

Used as the stable backing store for the Notion swipe file at https://www.notion.so/35f5089f85cf811d930de9b5400971bc — Meta CDN URLs expire after ~60-90 days, GitHub raw URLs don't.

## Structure
- `hormozi/` — Alex Hormozi + Skool (24 files)
- `sabri-suby/` — Sabri Suby + King Kong Co. (88 files)
- `russell-brunson/` — Russell Brunson + ClickFunnels (30 files)
- `dan-kennedy/` — Magnetic Marketing / Dan Henry (12 files)
- `iman-gadzhi/` — Iman Gadzhi (29 files; Hills Eyewear excluded)

## Refresh

When the Notion DB gets a weekly refresh, drop new files into the appropriate folder and `git push`. Raw URL format:
`https://raw.githubusercontent.com/keirasandhu/adboard-ad-images/main/<advertiser>/<file>.jpg`
