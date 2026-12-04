# Ranki WordPress Plugin: Developer Setup

## Stack

- PHP 7.4 or newer, WordPress 5.6 or newer, tested up to 7.2. No Composer, no npm, no build step.
- Version 1.18.0 as of 30 October 2026. The plugin header is the source of truth.

## Repo layout

```
ranki-publisher/
  ranki-publisher.php   the whole plugin, about 3,200 lines
  ranki-tracker.js      enquiry and call tracking, inlined into pages
  readme.txt            WordPress.org readme, holds Stable tag
ranki-publisher.zip     manual-install package, rebuilt on each release
assets-src/             banner.html and icon.html, sources for the directory artwork
```

The WordPress.org SVN checkout is a separate folder, `ranki-workspace/ranki-publisher-svn/` (`trunk/`, `tags/`, `assets/`), not part of this git repo.

## Local development

1. Run a local WordPress (Local, XAMPP or a Docker image).
2. Symlink the plugin in: `ln -s <this repo>/ranki-publisher <local wp>/wp-content/plugins/ranki-publisher`
3. Activate it in WP admin. Edits take effect on the next page load.

## Releasing

A release is an SVN commit, never a zip upload. WordPress.org serves whatever `Stable tag:` names.

1. Bump three things to the same number: the header `Version:`, the `RANKI_VERSION` constant, and `Stable tag:` in `readme.txt`. Add a changelog entry in `readme.txt`.
2. Test on one client site.
3. Copy `ranki-publisher/` into `ranki-publisher-svn/trunk/` and commit, then copy trunk to `ranki-publisher-svn/tags/<version>/` and commit that.
4. Rebuild the zip: `rm ranki-publisher.zip && zip -r ranki-publisher.zip ranki-publisher/`. Only sites installed before the directory listing ever need it.
5. Set `CURRENT_PLUGIN_VERSION` in `ranki/src/lib/pluginVersion.ts` (frontend repo) to the newest published tag. The admin clients list compares each site against it. It is synced by hand and sat on 1.8.6 from August to December 2026, so every site looked up to date.

There is no self-update code in the plugin and none may be added (removed in 1.7.5, WordPress.org forbids it).

## Configuration

No environment variables. The backend address is the `RANKI_API_BASE` constant. Everything else is in the client site's `wp_options`:

| Option | What |
|--------|------|
| `ranki_secret_key` | the site's key, generated on activation |
| `ranki_post_author_id`, `ranki_default_category` | who new posts are credited to and where they are filed |
| `ranki_preferred_source` | Google preferred-source button on or off |
| `ranki_lead_details` | send the enquiry's own details, or only that one happened |
| `ranki_sso_enabled` | one-click admin login allowed or not |

## What it talks to

Only the Ranki backend (`https://ranki-backend-production.up.railway.app/api`): `/wp-sync/poll` every 5 minutes and `/wp-sync/done` with results, sending `X-Ranki-Key`, `X-Ranki-Site` and `X-Ranki-Plugin-Version`. Incoming requests must carry the key in the `X-Ranki-Key` header; it is not accepted in the URL.
