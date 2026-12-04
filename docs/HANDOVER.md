# Ranki WordPress Plugin: Handover

## The 30-second version

One PHP file (`ranki-publisher/ranki-publisher.php`, about 3,200 lines) plus `ranki-tracker.js`, installed on every client's WordPress site. WordPress polls Ranki every 5 minutes for jobs instead of accepting inbound requests. It publishes and updates posts, uploads images, writes SEO settings and schema, tracks enquiries and gives Daniel one-click admin login. It is live on the WordPress.org plugin directory, which is where updates come from. Version 1.18.0 as of 30 October 2026; the plugin header is the source of truth.

`CLAUDE.md` in the repo root is the short rulebook. This file is the reasoning behind it.

## The things you must know

### 1. Pull queue, not push
WordPress makes outbound requests to Ranki; Ranki does not push to WordPress. That is how it works on hosts whose firewalls block inbound traffic (SiteGround and others). Do not change it to a push model.

The poll is triggered three ways, deliberately redundant: WP-Cron every 5 minutes, ordinary front-end page views (a 5 minute `ranki_poll_lock` transient, then the poll runs on `shutdown` after `fastcgi_finish_request()` so the visitor waits for nothing), and the Ranki backend pinging `wp-cron.php` from outside. The page-view poll exists because one client's host accepted cron events and ran none, stalling their queue for 12 days while the site looked healthy. Do not "clean up" that `init` hook.

### 2. One secret key, sent in a header only
A 40 character key is generated on activation and stored in `wp_options['ranki_secret_key']`. Every request is checked with `hash_equals()` against the `X-Ranki-Key` header. Since 1.17.0 the key is never accepted in the URL or body, where it would end up in server logs. If the key is regenerated on the settings page it must be updated in Ranki admin too, or publishing stops.

### 3. One key, one site
Every poll sends `X-Ranki-Site` and `X-Ranki-Plugin-Version` with the key. Ranki records the host on first contact (`clients.plugin_site_host`) and refuses that key from any other host, so a staging copy cannot take articles meant for the live site. Moving a client to a new domain means clearing the recorded host, or the site polls and gets nothing.

### 4. SEO meta is written twice
In `meta_input` at `wp_insert_post()` and again with `update_post_meta()` afterwards, because some plugins clear meta on `save_post`. Do not collapse it to one write.

### 5. Schema goes in the head, never the post body
`wp_kses_post()` strips `<script>` tags from content, so the JSON-LD is stored in `_ranki_schema_jsonld` and printed on `wp_head`. With Rank Math or Yoast active only `FAQPage` and `VideoObject` are printed, so their graph is never duplicated. Always store through `ranki_schema_for_meta()`: `update_post_meta()` eats backslashes, which broke Hebrew FAQs.

### 6. Two ways in
REST (`/wp-json/ranki/v1/<action>`) is preferred. `/?ranki_action=<action>` is the fallback for hosts that block `/wp-json/`, and allows only `publish`, `upload-image`, `ping`, `update-content`, `set-schema` and `sso-token`. Both run the same handlers, so change logic once.

### 7. The plugin does not update itself
The self-updater was removed in 1.7.5 because WordPress.org forbids a directory plugin running its own. Sites update through the normal WordPress notice, and the plugin opts each site into WordPress auto-updates once (the owner can switch that off and it sticks). A release is an SVN commit; re-adding an updater would get the plugin pulled from the directory.

### 8. Ranki features are gated on the plugin version, and the gate is a hard refusal
In `ranki-backend/app/api/routes.py`: `local-seo/push` needs 1.8.8 (`LOCAL_SEO_MIN_PLUGIN`), `seo-config/push` needs 1.10.0 on Rank Math (`SEO_CONFIG_MIN_PLUGIN`) and 1.13.0 on Yoast (`YOAST_MIN_PLUGIN`). If you add a job action to the plugin, add its minimum version to the backend route at the same time, so an old site gets a clear "please update" and not a half-applied write.

### 9. Guards that must stay
- **Image uploads check the real bytes** (`ranki_is_allowed_image()`), on both upload paths, before anything is written to disk.
- **The enquiry endpoint is rate limited**: 10 an hour per visitor, 100 an hour per site, and a repeat within a minute is dropped. Its nonce is not single-use, so without the limits it could be replayed to flood a client's leads.
- **One-click admin login**: single-use token, burned before login, 60 second life, administrators only, last 20 uses logged, and the site owner can switch it off.

## Where to look

Search by function name in `ranki-publisher.php`:

| Task | Where |
|------|-------|
| Publish, update, image upload | `ranki_handle_publish()`, `ranki_handle_update_content()`, `ranki_handle_update_meta()`, `ranki_handle_upload_image()` |
| Category and author on a new post | inside `ranki_handle_publish()`: the settings-page choice wins, else a category from the keyword and user ID 1 |
| Queue poll, what it sends, job runner | `ranki_process_queue()`, `ranki_process_single_job()`, `ranki_report_job_done()` |
| Cron interval and the page-view poll | `ranki_sync_cron`, `cron_schedules`, `ranki_poll_lock` |
| Rank Math and Yoast settings | `ranki_apply_seo_config()`, `ranki_apply_local_seo()`, `ranki_apply_yoast_config()`, `ranki_apply_yoast_local_seo()` |
| Enquiry tracking | `ranki_handle_event()`, `ranki_record_lead()`, `ranki-tracker.js` |
| Past enquiries export | `ranki_handle_export_leads()` |
| One-click admin login | `ranki_sso_target_user()`, `ranki_handle_sso_token()` |
| Backend address | `RANKI_API_BASE` at the top of the file |

## Known gotchas

- **Some hosts accept cron events and run none.** If a queue is stalled and the site is fine, check when the plugin last polled before blaming the backend.
- **A featured image that fails is reported, not silent.** The post still publishes; a `media_error` comes back on the publish reply and the job-done report.
- **New permalinks need a hard rewrite flush** after publish (`ranki_purge_cache()`), or Hebrew and Arabic addresses redirect to the homepage.
- **Forms with server-side hooks** (Gravity, Ninja, Fluent, Formidable) are skipped by the browser tracker, otherwise each enquiry counts twice.
- **Author:** if the settings page has no author chosen, posts go to user ID 1. If that account is disabled on a client site, authorship looks odd.

## Releasing

See `CLAUDE.md` for the steps. In short: bump the header, `RANKI_VERSION` and `Stable tag:` together, commit to `ranki-publisher-svn/trunk/` and a new `tags/<version>/`, then set `CURRENT_PLUGIN_VERSION` in `ranki/src/lib/pluginVersion.ts` so the admin clients list flags sites that are behind. Test on one client site first.

## First day

1. Get a local WordPress running and symlink `ranki-publisher/` into `wp-content/plugins/`.
2. Activate it and copy the key from Settings, Ranki Publisher.
3. In Ranki admin, create a test client pointing at the local site with that key.
4. Trigger a publish and watch it land.

Owner: Daniel Dalal.
