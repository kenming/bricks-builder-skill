---
title: "License, updates, and your account"
description: "Update Bricks safely, manage your license and sites, and understand staging and local URLs."
canonical: "https://academy.bricksbuilder.io/builder/license/license-and-updates/"
markdownUrl: "https://academy.bricksbuilder.io/builder/license/license-and-updates.md"
pageType: "article"
section: "builder"
category: "license"
lastmod: "2026-12-21T13:28:00.000Z"
---
For first-time installation and activation, follow [Installation and setup](/getting-started/installation-setup/).

This article covers **automatic updates**, **staging and safe updates**, **which URLs count toward your license**, and **managing activations** in your Bricks account.

## Define the license key in wp-config.php {#constant}

Starting with Bricks 2.4, you can define your Bricks license key as a PHP constant in `wp-config.php`:

```php
define( 'BRICKS_LICENSE_KEY', 'your-license-key' );
```

Add the constant above the line that says `/* That's all, stop editing! Happy publishing. */`.

Use this when you manage WordPress sites from a blueprint, clone sites for development, or prefer to keep the raw license key out of the WordPress options table.

When `BRICKS_LICENSE_KEY` is defined, Bricks uses it as the active license key. The license screen at **Bricks > License** shows that the key is defined by the constant and provides a **Re-validate license** button.

If a license key is also saved in the database, Bricks keeps using `BRICKS_LICENSE_KEY` while the constant is active. The license screen shows a notice and a **Remove saved database key** button. This removes the local `bricks_license_key` option only. It does not remotely deactivate the license.

To use a different key, update the constant value and re-validate the license. To return to a database-stored key, remove the constant and activate the license from **Bricks > License**.

## How to update Bricks {#how-to-update}

If you have activated your Bricks license key on your site, you'll automatically receive update notifications in your WordPress dashboard. You can then perform the update to the latest version of Bricks with one click from your WordPress dashboard.

![](imgs/bricks-wp-dashboard-how-to-update-c92fa4e105.png)

For a manual update, open [Downloads](https://my.bricksbuilder.io/#/downloads) in your Bricks account and download the latest ZIP file. To download an older release, go to **Previous versions** and click **Download ZIP** next to the version you need.

When a **Testing release** is available, you’ll find it under **Additional downloads**. Install it only on a test site.

### Test on staging & read the changelog

We recommend to perform updating a mission-critical software like Bricks first on a staging server. Especially if your website is live, receives a lot of traffic, you are running marketing campaigns, offers, etc. Once you confirmed that everything is working as expected you can update your live site.

Every noticeable host offers, mostly free of charge, an easy one-click staging solution. Please reach out to your host if you are not sure how this works.

Every update is accompanied by an in-depth release changelog. Please take the time to go over it at [https://bricksbuilder.io/changelog/](https://bricksbuilder.io/changelog/) before you perform the update.

This way you know exactly what changed, if any adjustments or steps need to be performed on your end, which new features are available, and so on.

### Local, staging & intranet installations don't count against your license limit {#local}

These rules are enforced by the Bricks account/licensing service. During license activation, validation, and update checks, the Bricks theme sends the current site/license data, including the site URL/domain and Bricks version, to the licensing service. The service then decides whether a URL counts toward your license limit.

On [Activated sites](https://my.bricksbuilder.io/#/sites), Bricks labels each site **Live**, **Staging**, or **Local**. Only active live sites use a license slot.

Bricks checks the hostname only. It matches complete parts of the hostname separated by dots and ignores the URL path. For example, `staging.yoursite.com` qualifies as staging, but `example.com/staging` does not.

**Local URLs:**

- `192.168.x.x` (IP addresses only)
- `127.0.0.1`
- `localhost` and its subdomains, such as `shop.localhost`. A domain like `mylocalhost.com` does not qualify.
- `.local` (top-level domain)
- `ddev.site` and its subdomains (e.g. `shop.ddev.site`)
- `.test` (top-level domain)
- `.wip` (top-level domain)

<span id="staging"></span>

**Staging URLs:**

- `dev` or `test` as a complete subdomain label, as in `dev.yoursite.com` or `test.yoursite.com`. A domain like `mydev.com` does not qualify.
- `staging` as a complete label anywhere in the hostname, as in `shop.staging.yoursite.com`
- BlogVault: `.wpstage.net`
- Cloudways: `.cloudwaysapps.com` & `.cloudwayssites.com`
- DreamHost / DreamPress: `.stage.site`, `.dream.press`, and subdomains of `dreamhosters.com`
- Flywheel: `.mysites.io` & `.flywheelsites.com`
- GoDaddy: `.myftpupload.com`
- Hostinger: `.hostingersite.com`
- InstaWP: `.instawp.site` & `.instawp.xyz` & `instawp.com` & `.instawp.co` & `.instawp.link`
- Kinsta: `.kinsta.cloud`
- Lando Pantheon: `.lndo.site`
- Nexcess: `.nxcli.net` & `.nxcli.io`
- Pantheon: `.pantheonsite.io`
- Plesk: `.plesk.page`
- Pressable: `.mystagingwebsite.com`
- Raidboxes: `.myrdbx.io`
- Rocket.net: `.onrocket.site` & `.wpdns.site`
- Runcloud: `.temp-site.link`
- SiteGround: `.sg-host.com`
- SpinupWP: `.spinupwp.site`
- TasteWP: `.tastewp.com`
- WP Engine: `.wpenginepowered.com` & `.wpengine.com`
- WP Stagecoach: `.wpstagecoach.com` & `.wpsc.site`
- wp-space.de: `.wpspace.partners`
- xCloud: `1wp.site`, `.wp1.site`, `wp1.sh`, `wp1.host`
- ZipWP: `.zipwp.link`

<span id="intranet"></span>

**Intranet (top-level domains):**

- `.intranet`
- `.internal`
- `.private`
- `.corp`
- `.home`
- `.lan`

**With a Bricks Starter license (1 active site limit), you can build your site locally with Bricks & use your Starter license on your live site simultaneously.**

To use your license on another site, deactivate it in your WordPress dashboard under **Bricks > License**, then activate it on the new site.

On [Activated sites](https://my.bricksbuilder.io/#/sites), both **Manage > Remove** and **Manage > Block** free up the slot used by an active live site.

- **Remove** takes the site off the list. If the key is still entered on the site, it can reappear at its next license check.
- **Block** prevents the domain from activating again with that license. Removing a blocked site from the list leaves the block in place.

To restore access, choose **Manage > Unblock**. If you’ve reached your live site limit, free up a slot before unblocking a live site. See [Restrict License Key Usage](/builder/license/restrict-license-key-usage/).

We monitor any potential misusage (attempts to avoid purchasing a sufficient plan) and reserve the right to limit further license activations.
