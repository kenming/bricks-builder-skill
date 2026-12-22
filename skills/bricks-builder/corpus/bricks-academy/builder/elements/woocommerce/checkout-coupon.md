---
title: "Checkout coupon"
description: "Displays the coupon prompt and form on the Checkout page."
canonical: "https://academy.bricksbuilder.io/builder/elements/woocommerce/checkout-coupon/"
markdownUrl: "https://academy.bricksbuilder.io/builder/elements/woocommerce/checkout-coupon.md"
pageType: "article"
section: "builder"
category: "elements"
lastmod: "2026-12-21T13:28:00.000Z"
---
Displays the coupon prompt and form on the Checkout page.

## Where this element works

Checkout templates (and order-received context for thank-you flows).

## Key settings

- **Location** (select)
- **Toggleable form** (checkbox)
- **Text** (text)
- **Justify content** (justify-content)
- **Gap** (number)
- **Button** (separator)
- **Disable text** (checkbox)
- **Icon** (icon)
- **Icon typography** (typography)
- **Icon expanded** (icon, since 2.5) - Alternate icon while the toggleable form is open.
- **Icon expanded typography** (typography, since 2.5) - Styling for the expanded icon.
- **Transition (ms)** (number, since 2.5) - Opening and closing duration when **Toggleable form** is enabled. Set `0` for an immediate change.
- **Disable coupon message** (checkbox)

## Usage tips

- Use checkout elements only in Checkout templates so forms and order data render correctly.
- Test logged-in and guest checkout flows after styling changes to ensure all states remain usable.
