# Ranki WordPress Plugin: System Overview

## What this is

A WordPress plugin on every client's WordPress site. It lets Ranki publish articles, upload images, update content, write SEO settings and count enquiries, with no WordPress login needed after setup.

## Why it pulls instead of being pushed to

Many WordPress hosts block inbound requests from outside services. So WordPress asks Ranki for work:

1. Every 5 minutes the plugin calls the Ranki backend: "any jobs for me?"
2. It runs them locally (publish, update, upload, settings).
3. It reports the results back.

Only outbound requests leave WordPress, which works on every host.

WP-Cron is not a real cron: it fires on visits, and on some hosts it accepts events and runs none. So three things keep the queue moving, deliberately redundant: WP-Cron, ordinary front-end page views (one visit in any 5 minute window polls after the page has been sent, so the visitor waits for nothing), and the Ranki backend pinging `wp-cron.php` from outside.

Each poll also tells Ranki the site's address and plugin version. Ranki binds a key to the first address that uses it, so a staging copy of a site cannot take the live site's articles.

## What it does

- **Publishes posts** with featured image, SEO meta (Rank Math or Yoast) and JSON-LD schema, filed under the author and category chosen on the settings page.
- **Updates published posts**: content, and the title, description, focus keyword and canonical address (`update-meta` writes only the fields sent).
- **Uploads images** to the media library, after checking the real file bytes.
- **Counts enquiries and calls** (`ranki-tracker.js` plus server-side hooks for Gravity, Ninja, Fluent and Formidable forms). Each one carries the page the visitor arrived on and, unless the site owner turns it off, the name, email, phone and message. Passwords, payment fields and file uploads are never sent.
- **Exports past form enquiries** so leads from before Ranki was installed can be recovered.
- **Writes Rank Math and Yoast settings** on Ranki's behalf: indexing, sitemap and breadcrumb settings, and the Local SEO business facts. Each write reports the real before and after values.
- **Names the real author** in the article schema when the client has Ranki's author card on, including on Rank Math and Yoast sites.
- **Refreshes the Rank Math sitemap** when Ranki publishes, because Rank Math only clears its cache from wp-admin and WP-Cron.
- **Adds Google's preferred-source button** to articles, only on sites Google lists as a source. `[ranki_preferred_source]` places it by hand.
- **One-click admin login** for Daniel from the Ranki admin, with no stored password.
- **A status panel in WP admin** showing whether Ranki has connected.

## Ways in

REST, preferred (`POST /wp-json/ranki/v1/...`): `publish`, `upload-image`, `ping`, `update-content`, `update-meta`, `set-schema`, `sso-token`, and `event` (the visitor-facing enquiry tracker, the only route without the key).

Query-string fallback for hosts that block `/wp-json/` (`/?ranki_action=...`): `publish`, `upload-image`, `ping`, `update-content`, `set-schema`, `sso-token`.

Pull-queue job actions: `publish`, `upload-image`, `update-content`, `update-meta`, `seo-config`, `local-seo`, `export-leads`.

Every route except `event` needs the site key in the `X-Ranki-Key` header.

## Installing

- **WordPress.org directory:** search "Ranki Publisher" in WP admin, Plugins, Add New. Updates arrive through the normal WordPress notice, and the plugin opts the site into auto-updates once.
- **Manual zip:** `ranki-publisher.zip`, only for sites set up before the directory listing.

On activation it generates the 40 character key, schedules the 5 minute poll and adds Settings, Ranki Publisher, where the key is copied into Ranki admin.

## One-click admin login

1. Ranki asks the plugin for a token (`sso-token`, authenticated with the site key).
2. The plugin returns a login link holding a random single-use token valid for 60 seconds.
3. Opening the link burns the token first, then logs the browser in.

It only ever logs in an administrator, every use is recorded (last 20 kept, newest five shown on the settings page), and the site owner can switch the feature off.

## Version

1.18.0, released 30 October 2026. Published tags are listed in `ranki-publisher-svn/tags/`; the changelog is in `ranki-publisher/readme.txt`.
