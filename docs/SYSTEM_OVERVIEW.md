# Ranki WordPress Plugin — System Overview

## What this is
A WordPress plugin installed on **every client's WordPress site**. It lets the Ranki backend publish blog posts, upload images, update content, and set SEO metadata — automatically, without manual WordPress access.

## Why it's designed this way (pull-queue architecture)
Many WordPress hosts block inbound requests from external services (Railway, etc). So instead of Ranki pushing to WordPress, **WordPress pulls from Ranki**:

1. Every 5 minutes, the plugin's WP-Cron job runs
2. The plugin calls the Ranki backend: "any jobs for me?"
3. If yes, the plugin executes them locally (publish, update, upload)
4. Plugin reports results back to Ranki

This means: **only outbound requests from WordPress, no inbound**. Works on every host including restrictive ones.

### The traffic-powered backup poll (added in 1.8.2)
WP-Cron is not a real cron. It only fires when someone visits the site, and on some hosts it is broken outright: the host's scheduler accepts the event, says yes, and then never runs anything. This happened to a live client whose queue sat still for 12 days while their website was perfectly healthy, which is the worst kind of failure because nothing looks wrong from the outside.

So the plugin no longer relies on WP-Cron alone. It also rides on ordinary page views:

1. A normal visitor loads a page on the client's site
2. The plugin takes a 5 minute lock (`ranki_poll_lock` transient) so only one visit in any 5 minute window does this
3. It finishes sending the page to the visitor first (`fastcgi_finish_request`), then polls Ranki on the `shutdown` hook

The visitor waits for nothing, and the queue keeps moving on any site with even light traffic, regardless of whether WP-Cron works. Admin pages, AJAX, REST requests, and cron runs are all skipped so this only ever piggybacks on real front-end visits.

Three things now keep the queue moving, and they are deliberately redundant: WP-Cron every 5 minutes, front-end traffic every 5 minutes, and Ranki's own backend pinging `wp-cron.php` from the outside.

### One key, one site (added in 1.8.7)
Every poll sends `X-Ranki-Site` alongside `X-Ranki-Key` and `X-Ranki-Plugin-Version`. Ranki records the host on first contact (`clients.plugin_site_host`) and refuses a key presented from a different one, so copying a site to staging no longer lets the copy take articles meant for the live site. The poll is also what tells Ranki the plugin is installed, running, and on which version, which is why it, not an outbound ping, is the authoritative health signal.

## What it does
- **Publishes new posts** with featured image, SEO meta (Rank Math / Yoast), JSON-LD schema
- **Updates existing posts** (edit content, meta)
- **Uploads images** to the WordPress media library
- **Tracks leads and calls** on the client's site (form submissions, phone link clicks) via `ranki-tracker.js`, which is what fills the Leads dashboard in Ranki
- **Health check** (`/ping`) for Ranki to verify the plugin is alive
- **Reports its own version** to Ranki on every queue poll, so the admin dashboard can flag out-of-date installs
- **Issues one-click admin login tokens** so Daniel can jump straight into a client's WP admin from the Ranki dashboard
- **Writes Rank Math settings on Ranki's behalf**: the technical indexing / sitemap / breadcrumb config (`seo-config`) and the client's Local SEO business facts (`local-seo`). Both report every real before and after value so Ranki can show a true diff, and neither is written without an approved preview
- **Corrects a published post's meta description** (`update-meta`), so a meta fix reaches sites whose host blocks the usual route
- **Exports historical form leads** (`export-leads`) and reports which form plugins are active on the site, so leads from before Ranki was installed can be recovered
- **Adds Google's "preferred source" button** to the end of every article, but only on sites Google actually lists as a source, checked by the plugin. Turn it off or move it with the `[ranki_preferred_source]` shortcode
- **Reports the site's own address** on every poll, which binds a key to one site
- **Shows a Status panel in WP admin** so the site owner can see whether Ranki has connected, plus Post Author and Post Category settings for where articles are filed and who is credited

## How it's installed
Two channels, and they matter:

- **WordPress.org directory** (now live): clients install "Ranki Publisher" from WP admin → Plugins → Add New → Search. Updates arrive through the normal WordPress update notice.
- **Manual zip**: Daniel uploads `ranki-publisher.zip` via WP admin → Plugins → Add New → Upload. Used for sites onboarded before the directory listing.

On activation:
1. Generates a 40-character secret key, stores in `wp_options['ranki_secret_key']`
2. Schedules a 5-minute WP-Cron event
3. Shows "Ranki Publisher" under WP Settings, where Daniel copies the site URL + secret key into the Ranki dashboard

Note: earlier versions also wrote `.htaccess` rules on activation to whitelist Ranki's Cloudflare Worker IPs. That no longer happens, the proxy handles host security itself now.

## Endpoints it creates

### REST API (preferred)
- `POST /wp-json/ranki/v1/publish` — new post
- `POST /wp-json/ranki/v1/upload-image` — upload image
- `POST /wp-json/ranki/v1/ping` — health check
- `POST /wp-json/ranki/v1/update-content` — update existing post
- `POST /wp-json/ranki/v1/set-schema`: write JSON-LD schema onto an existing post
- `POST /wp-json/ranki/v1/event`: visitor-facing lead / call tracking (called by `ranki-tracker.js`, rate limited per IP)
- `POST /wp-json/ranki/v1/sso-token`: mints a single-use one-click admin login link
- `POST /wp-json/ranki/v1/update-meta`: correct the meta description on an already-published post. Since 1.14.6 it also accepts the title, focus keyword and canonical address, writes only the fields actually sent, and replies with what it stored

### Pull-queue job actions
These arrive as jobs on the 5-minute poll rather than as endpoints: `publish`, `upload-image`, `update-content`, `update-meta`, `seo-config`, `local-seo`, `export-leads`.

### Direct query-string fallback (for hosts that block `/wp-json/`)
- `/?ranki_action=publish`
- `/?ranki_action=upload-image`
- `/?ranki_action=ping`
- `/?ranki_action=update-content`

Both work identically. Some restrictive hosts block `/wp-json/` so the query-string fallback exists.

## SEO metadata it writes
When publishing, the plugin writes:
- Post title, content, featured image
- Rank Math fields: `rank_math_focus_keyword`, `rank_math_title`, `rank_math_description`
- Yoast fields (as fallback): `_yoast_wpseo_focuskw`, `_yoast_wpseo_title`, `_yoast_wpseo_metadesc`
- Custom meta: `_ranki_schema_jsonld` (JSON-LD schema, output via `wp_head`)
- Category (auto-detected by matching focus keyword to existing categories, or creates new)

## One-click admin login (added in 1.8.0)
Daniel can open a client's WordPress admin from the Ranki dashboard without knowing or storing their password. The flow:

1. Ranki asks the plugin for a token (`/sso-token`, authenticated with the usual secret key)
2. The plugin mints a random single-use token, valid for **60 seconds**, and returns a login URL
3. Opening that URL burns the token first, then logs the browser in

Guardrails worth knowing before touching this: the token is single-use and burned **before** the login happens (so a leaked or replayed link is dead), it only ever logs in an **administrator** account, and every use is recorded in the `ranki_sso_log` option (last 20 entries) so the site owner can see exactly when someone logged in this way.

## What changed in 1.16.2 to 1.18.0 (September to October 2026, all released)
- **The FAQ block is stored exactly as Ranki sent it** (1.16.2, 23 September).
- **The Rank Math sitemap refreshes when Ranki publishes** (1.16.3, 11 October). Rank Math only clears its cached sitemap from wp-admin and WP-Cron, so posts published by Ranki never reached it. One client's sitemap had been frozen since 9 September.
- **The site key is only accepted in a request header** (1.17.0, 30 October). It used to be accepted in the web address too, where it ends up in server logs. Ranki itself only ever sent it as a header.
- **Site owners can switch off one-click support login** and see its last five uses (1.17.0).
- **Tighter enquiry limits** (1.17.0): each visitor can log at most 10 an hour and the site 100, and repeats within a minute are dropped, so spam cannot flood a client's leads.
- **Rank Math and Yoast articles name the real author** (1.18.0, 30 October). With an SEO plugin active the article used to name whichever WordPress user published it. When the client has the author card on, the name, bio, photo and profile link Ranki stores go into the SEO plugin's own article markup, so there is one article with the right person on it.

## What changed in 1.14.6, 1.16.0 and 1.16.1 (September 2026, all released)
- **Leads from Gravity Forms, Ninja Forms, Fluent Forms and Formidable are now actually counted** (1.16.0). These four submit themselves in a way the page-side tracker never sees, so a client's own form inbox filled up while Ranki reported zero form leads. They are now recorded on the server as the form is processed, and the tracker is told about them so the same lead is never counted twice. The page the visitor first landed on is kept in a cookie, so these leads are still credited to the article that brought them.
- **Past Gravity Forms enquiries can be pulled into Ranki** through the existing lead export job, with the name, email, phone and message, not just a count. A form that asks for first name and surname separately now reports the full name.
- **Switched-off forms are included in a lead recovery** (1.16.1). One client recovered 16 enquiries against 19 in their own list because forms they had since turned off were skipped. Each form now also reports how many entries it holds (active, spam, trashed), so a shortfall explains itself.
- **Ranki's site audit can fix a title, focus keyword or canonical address** without a WordPress login (1.14.6), not just the description.

## What changed in 1.15.0 (September 2026, released as part of 1.16.x)
- **The enquiry itself is sent, not just the fact that one happened.** A client used to see that a form was submitted and had to go to their own inbox to act on it. The name, email, phone and message the visitor typed now travel with the conversion event and show on their Ranki dashboard beside the page it came from.
- **What is never sent:** passwords, payment fields and file uploads. Field labels and values are stripped of tags and truncated, and at most 12 extra fields ride along (`ranki_sanitize_contact()`).
- **The site owner can turn it off** under Settings, Ranki Publisher, Enquiry Details (`ranki_lead_details_enabled()`). Untick it and the plugin records only that an enquiry happened, exactly as before.
- The backend half is `migrations/034_lead_details.sql` in `ranki-backend`, which adds `client_conversions.contact` as jsonb. Rows from a site on an older plugin have it null.

## What changed in 1.11.0 through 1.14.5 (August 2026)
- **Yoast sites are configured the same way Rank Math sites already were** (1.12.0 / 1.13.0), including allowing the extra Yoast meta keys that were previously being dropped. The plugin also **reports which SEO plugin is really active on every check-in**, so Ranki can flag a site running a different one from the one on record instead of writing settings that go nowhere.
- **Never publish onto a slug a category, tag or page already owns.** The plugin checks before creating the post.
- **Long non-Latin addresses stay whole** (1.14.4). Hebrew slugs were being cut. 1.14.5 also matches **both spellings** of a Hebrew address when clearing a stale redirect, and a redirect rule that sent an address back where it came from is cleared rather than left in place.
- **Article video embeds survive publishing.** WordPress's own save-time filter was stripping them; trusted video iframes are now let through, and default link protocols are kept in the content sanitizer.
- **Each conversion carries the page the visitor arrived on**, not just the page holding the form, so a lead is credited to what actually brought it.

## Version
Current: **1.18.0** (released 30 October 2026; single file, ~3,000 lines of PHP, plus `ranki-tracker.js` for lead tracking, no external deps)

Live on the WordPress.org plugin directory. Versions 1.7.5 through 1.14.4, then 1.14.6, 1.16.0 to 1.16.3, 1.17.0 and **1.18.0** are published there. 1.14.5 and 1.15.0 were never tagged separately, their changes shipped inside the later versions.

Since 1.8.2 the plugin also **opts itself into WordPress auto-updates once** (1.8.6). WordPress leaves plugin auto-updates off until someone turns them on per plugin, so a released fix was waiting on a manual click on every site. If a client would rather update by hand, switching auto-updates off for Ranki Publisher sticks.
