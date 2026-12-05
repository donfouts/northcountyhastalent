# North County Has Talent

Website for **northcountyhastalent.com**: a static [Astro](https://astro.build) site with a no-code editing panel at `/admin` ([Sveltia CMS](https://github.com/sveltia/sveltia-cms)). There's no database. All content is Markdown/JSON in this repo, and each save from `/admin` commits to GitHub and triggers a rebuild.

See [Requirements.md](Requirements.md) and [Recommendations.md](Recommendations.md) for the plan and decisions.

## Local development

Requires Node 20.3+ (Node 22+ recommended; Amplify builds on 22).

```sh
npm install
npm run dev            # Vintage Marquee (production theme)
npm run dev:garden     # unused alternate theme
npm run dev:fair       # unused alternate theme
npm run build          # outputs to dist/
```

Copy `.env.example` to `.env` to set `PUBLIC_THEME` and `PUBLIC_WEB3FORMS_KEY`.

## Where things live

| What | Where |
|---|---|
| Performers, sponsors, charities, events | `src/content/<collection>/*.md` |
| Page headlines & copy | `src/content/pages/*.md` |
| Contact email, donate link, announcement bar | `src/content/settings/site.json` |
| Uploaded photos (auto-optimized at build) | `src/assets/uploads/` |
| Theme colors / fonts | `src/styles/global.css` (one block per theme) |
| Per-theme hero & motifs | `src/components/Hero.astro`, `Wordmark.astro`, `Bunting.astro` |
| Typeset logo (swap for real logo later) | `src/components/Wordmark.astro` |
| CMS fields | `public/admin/config.yml` |

### How events drive the site
- The event with `status: upcoming` controls the homepage call-to-action buttons (`auditionsOpen`, `ticketsOnSale`), the Tickets page and the date line.
- Events with `status: past` appear under **Past Events** with their photo gallery.
- Performers and sponsors are tagged with the events they took part in. The homepage lineup shows the upcoming event's performers, or falls back to the most recent past event's.

## Hosting (AWS Amplify)

The production theme is **Vintage Marquee**. It's the default; `garden` and `fair` remain in the code but aren't deployed.

| | |
|---|---|
| Amplify app | `northcountyhastalent` (`d269d23ai2vdw2`), us-west-2, foutsdev account |
| Branch | `main` → production. Every push, including `/admin` saves, rebuilds and goes live in about 2 minutes. |
| URLs | https://ncht.foutsdev.com (preview domain), https://main.d269d23ai2vdw2.amplifyapp.com |
| Environment variables | `PUBLIC_THEME=marquee`, `PUBLIC_WEB3FORMS_KEY` |
| Build | `amplify.yml` (Node 22, `npm ci`, `npm run build`, serves `dist/`) |
| Rewrites | `/<*>` → `/404.html` (404-200), so missing pages return a real 404 |
| CLI access | IAM user `ncht-deploy` (local profile `ncht`): full control of this Amplify app and the media bucket, nothing else. Domain changes (Route 53, new custom domains) need an admin login. |

### Pointing the real domains at it (when the host is ready)
1. Amplify console → the app → **Hosting → Custom domains → Add domain** → `northcountyhastalent.com`, with `www` and the apex both mapped to `main`.
2. Amplify shows a certificate-validation CNAME plus the records for the apex and `www`. The host adds those at their registrar. If the registrar can't do CNAME/ALIAS at the apex, use `www` as the main address and forward the apex to it.
3. Forward `northcountyhastalent.org` (and later `fallbrookhastalent.org`) to `https://northcountyhastalent.com` with a 301 at the registrar.
4. Then remove the `ncht.foutsdev.com` preview domain if you no longer want it.

## Media storage

There are two places, each with one job:

| Where | What | Who puts it there |
|---|---|---|
| **This repo**, `src/assets/uploads/` | The web copies the site shows | The host, via `/admin`. The editor shrinks each photo to at most 2400px and converts it to WebP (about 300–600 KB) **on upload**, and the build makes the smaller sizes visitors download. 50 photos add roughly 20–30 MB to the repo. |
| **S3**, `s3://ncht-media-originals-506145782106` (private, us-west-2) | Full-resolution originals: photographer exports, logo source files | You, via the AWS console or `aws s3 cp`. Folders: `events/<event>/`, `performers/`, `sponsors/`, `branding/`. |

The S3 bucket blocks all public access and is encrypted and versioned: overwritten or deleted files can be recovered for 90 days. Files move to cheaper Infrequent Access storage after 30 days. About 1 GB of originals costs under 3¢ a month. The site never reads from S3; it's an archive, so a lost laptop or Drive folder doesn't lose the event photos.

Upload a batch of originals:

```sh
aws s3 cp ./2026-selects/ s3://ncht-media-originals-506145782106/events/2026-fallbrook/ --recursive --profile ncht
```

### Adding an event's gallery
In `/admin` → **Events** → the event → **Photo gallery (bulk upload)**, select all the photos at once. They show in the order listed. Use **Captioned photos** only for the few that need a caption; those show first. The first photo (or the **Cover photo**, if set) is used on the Past Events card and as the homepage image.

## Forms

The sponsor and audition forms post to [Web3Forms](https://web3forms.com). Create an access key for the destination inbox (currently `Info@FallbrookHasTalent.org`) and set it as `PUBLIC_WEB3FORMS_KEY`. Without a key, the forms show a "demo mode" notice.

## Editor login (/admin)

1. **Now:** at `/admin`, choose "Sign in with token" and use a GitHub fine-grained personal access token with *Contents: read & write* on this repo.
2. **For the host:** deploy [sveltia-cms-auth](https://github.com/sveltia/sveltia-cms-auth) (free Cloudflare Worker) with a GitHub OAuth app, then set `base_url` in `public/admin/config.yml`. The host signs in with their own GitHub account, added as a repo collaborator.

## Launch checklist
- [x] Choose a theme (Vintage Marquee) and set up the production app
- [ ] Point `northcountyhastalent.com` at Amplify; redirect `northcountyhastalent.org` to it
- [ ] 301 `fallbrookhastalent.org/*` (`/get-tickets/` → `/tickets/`, `/sponsors-contact/` → `/sponsors/`, `/performer/` → `/performers/`)
- [ ] Switch the contact email and Web3Forms key to the new-domain mailbox
- [ ] Archive the 2026 originals in S3, then bulk-upload the selects via `/admin` → Events → 2026 Fallbrook Has Talent → Photo gallery
- [ ] Replace performer bios with the host's original wording and add performer photos
