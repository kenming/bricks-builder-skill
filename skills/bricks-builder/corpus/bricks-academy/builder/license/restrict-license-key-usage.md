---
title: "Restrict License Key Usage"
description: "Restrict where a Bricks license key can be used so updates stay available only on approved production, staging, or local sites."
canonical: "https://academy.bricksbuilder.io/builder/license/restrict-license-key-usage/"
markdownUrl: "https://academy.bricksbuilder.io/builder/license/restrict-license-key-usage.md"
pageType: "article"
section: "builder"
category: "license"
lastmod: "2026-12-21T13:28:00.000Z"
---
By default, you can activate your key on any site running Bricks, subject to your [license limit](https://bricksbuilder.io/pricing/). You can set separate activation rules for each license that supports them.

## Set activation rules

1. Open [Licenses](https://my.bricksbuilder.io/#/licenses) in your Bricks account.
2. Open the license card and select **Activation rules**. This tab appears only if the license supports activation rules.
3. Enter the [site address](#using-the-correct-site-url) in the appropriate list and click **Add**.

- **Whitelist – Only these sites can activate** limits activation to the sites you add. Leave the whitelist empty to allow any site that isn’t blacklisted.
- **Blacklist – These sites can't activate** prevents the listed sites from activating this license.

If a site appears on both lists, the blacklist takes precedence.

Enter each site separately. Wildcards (`*`) aren’t supported. To remove an entry, click the **×** next to its address.

![](imgs/bricks-account-sites-whitelist-blacklist-urls-f3ae340db4.png)

## Block an activated site

On [Activated sites](https://my.bricksbuilder.io/#/sites), choose **Manage > Block** to add the domain to that license’s blacklist. Blocking an active live site frees up its license slot. Bricks keeps running and visitors can still view the site, but the builder and updates are disabled.

Choose **Manage > Unblock** to restore access. If there aren’t enough free slots for the live sites on that domain, free up the required slots and try again.

**Manage > Remove** takes a site off the list and frees any slot it used. If the key is still entered on an unblocked site, the site can reappear at its next license check.

Removing a blocked site leaves the domain on the blacklist. If you’ve already removed the site, open **Licenses**, select the license, and remove the domain from the blacklist under **Activation rules**.

You may see a notice on [Activated sites](https://my.bricksbuilder.io/#/sites) that sites on licenses from the previous store can’t be blocked or removed there yet.

## Using the correct site URL

In your WordPress dashboard, go to **Settings > General** and copy **Site Address (URL)**.

By default, activation rules ignore the protocol, the `www.` prefix, and the path. For example, blocking `https://www.example.com/shop` also blocks `https://example.com` and any other installation on that host using the same license. A subdomain such as `shop.example.com` needs its own entry.

For some older licenses, Bricks checks the full URL, including `http://` or `https://` and the path. The **Activation rules** tab tells you when this applies.

![](imgs/bricks-account-whitelist-site-address-71c2acca23.png)

If you don't have access to the backend of the site, use the home page URL of the site, but without any trailing slash at the end.
