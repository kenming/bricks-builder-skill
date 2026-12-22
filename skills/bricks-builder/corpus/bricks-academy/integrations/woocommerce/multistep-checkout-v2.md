---
title: "Checkout v2 multistep checkout"
description: "Create and customize a multistep WooCommerce checkout with Checkout v2, checkout step elements, navigation, validation, and interactions."
canonical: "https://academy.bricksbuilder.io/integrations/woocommerce/multistep-checkout-v2/"
markdownUrl: "https://academy.bricksbuilder.io/integrations/woocommerce/multistep-checkout-v2.md"
pageType: "article"
section: "integrations"
category: "woocommerce"
lastmod: "2026-12-21T13:28:00.000Z"
---
Checkout v2 can split the WooCommerce checkout form into multiple editable steps while keeping the native WooCommerce checkout form and submission flow in place.

Use this workflow when you want a guided checkout experience with separate sections for account login, customer details, shipping, extras, order review, and payment.

https://youtu.be/qLco1-Un_BQ

![](imgs/checkout-v2-multistep-frontend-8b9f79a83a.png)

:::note
Checkout v2 multistep checkout requires **Bricks > Settings > WooCommerce > Enable advanced modular elements**.
:::

## Create a multistep checkout

You can create a multistep Checkout v2 layout in either of these ways:

- Go to [Woo Setup Wizard](/integrations/woocommerce/woo-setup-wizard/), choose the Checkout area, then select **Advanced multistep (v2)**.
- Edit the assigned Checkout page with Bricks, select the Checkout v2 **Checkout** state, choose **Complete checkout** under **Insert a structure**, enable **Generate as multistep**, then click **Generate**.

![](imgs/checkout-v2-multistep-fadb6ddb72.png)

The generated structure adds the checkout form sections, checkout step wrappers, step navigation, and next/back interactions for a complete starter flow.

The layout uses the Bricks WooCommerce **Notice**, **Checkout coupon**, and **Checkout login** elements. Enable all three under **Bricks > Settings > WooCommerce** next to **Enable advanced modular elements**. In Bricks 2.4.3, the Woo Setup Wizard enables the Notice element setting on its own, but not Checkout coupon and Checkout login. Without those two settings, the Extras and Account login steps cannot render their coupon and login forms.

## Generated structure

A multistep checkout uses these generated support elements:

- **Checkout steps navigation**: Displays the step navigation list.
- **Checkout step nav item**: One navigation item inside the steps navigation.
- **Checkout step**: Wraps the content for one checkout step.
- **Checkout account fields**, **Checkout billing address**, **Checkout shipping address**, **Payment options**, **Place order**, and other generated checkout support elements.

Some of these support elements are generated-only or context-specific. If you do not see them in the regular Elements panel, create them through **Insert a structure** instead. After generation, you can select, style, move, and edit them in the Structure panel like other Bricks elements.

![](imgs/checkout-v2-multistep-structure-example-d11647cc2a.png)

## Step order and navigation

Checkout step order follows the order of the **Checkout step** elements in the Structure panel. The first step is the initial step.

Navigation items mirror the checkout steps by order. Items for steps the customer has not reached yet are disabled, unless the step has **Allow direct entry** enabled. Items for steps the customer has already passed stay clickable, so the navigation also works as a way back to edit earlier details.

If a checkout step is conditional, add the same condition to the matching navigation item so the visible navigation and visible steps stay aligned.

For the Shipping step, use **Checkout : Needs shipping** with a value of **Yes** on both the step and its navigation item. Use **Checkout : Needs shipping address** only on the **Ship to another address** control and shipping-address fields. A cart can still require shipping methods when WooCommerce is set to use the billing address for shipping.

Newly generated complete checkout structures include these conditions. If the layout was generated earlier or customized, review the Shipping step, navigation item, and address-field conditions manually because preset changes do not rewrite existing page content.

Each Checkout step has these controls:

- **Step ID**: Used by navigation, interactions, and direct step jumps.
- **Step label**: Used as the step label.
- **Allow direct entry**: Lets the customer jump to this step even if previous steps have not been reached.
- **Validate before leave**: Requires the current step to pass checkout field validation before moving forward.
- **Auto focus first field**: Focuses the first available field when the step becomes active.

Use stable, readable step IDs such as `customer-info`, `shipping`, `order-review`, or `payment` when you plan to target a step with interactions.

## Account Login step visibility

The generated complete multistep structure adds **Checkout : Login step needed** conditions to the Account Login navigation item, the Account Login step, and the Customer info Back button.

- Logged-out customer and **Enable log-in during checkout** enabled: Account Login is the first step, and Customer info includes a Back button.
- Logged-out customer and **Enable log-in during checkout** disabled: Account Login is not rendered. Customer info becomes the first step and has no Back button.
- Logged-in customer: Account Login and the Customer info Back button are not rendered.

If you build a custom multistep structure, apply the same **Checkout : Login step needed** condition to all three elements. Keeping the navigation item, step, and Back button under the same condition prevents an empty first step or a Back button with no previous step.

Account creation fields follow the WooCommerce checkout settings separately from the Account Login step. See [Checkout v2 account creation](/builder/elements/woocommerce/checkout-v2/#account-creation-during-checkout).

## Step buttons and interactions

Generated multistep layouts use regular Bricks buttons with the **Checkout step** interaction action. Next buttons use the **Next step** mode, Back buttons **Previous step**.

The generated Back buttons use the **Muted** button style. Depending on your theme colors, its default text and background can have low contrast. Adjust the Muted button style in your theme style, or change the style on the Back buttons.

The action can:

- Move to the next step.
- Move to the previous step.
- Go to a specific step by Step ID.
- Go to a specific checkout field by field key or field ID, such as `billing_postcode`.
- Scroll the target step or field into view.

![](imgs/interaction-checkout-step-action-eca0970e50.png)

Use the **Bricks checkout step changed** interaction trigger when you need to run another action after the active checkout step changes.

## Step numbers

For the navigation element, enable **Show step number** on **Checkout steps navigation** to render step numbers with CSS.

Inside custom headings or labels, use `{woo_checkout_current_step_number}` to output the current step number dynamically.

## Validation

Enable **Validate before leave** on a Checkout step when the customer must complete required fields before moving forward.

The generated layout has **Validate before leave** turned off on every step. A customer can then click **Next** through an empty Customer info step and only sees the missing fields after clicking **Place order**. For most stores, enable it on the Customer info, Shipping, and Payment steps.

With the setting on, clicking **Next** keeps the customer on the step, marks the empty required fields, and focuses the first one. Hidden fields, such as the shipping address while **Ship to a different address?** is unchecked, do not block the step. Pressing Enter in a checkout text field also moves to the next step, and places the order on the last step. The coupon and login forms keep their own Enter behavior.

Backward navigation is always allowed. Forward navigation checks the current step only when **Validate before leave** is enabled.

Free orders do not require a payment method selection. Required terms still apply, and orders that require payment must have a selected payment method.

If **Place order** still fails, for example on steps without validation, WooCommerce lists the missing fields as notices. Bricks then opens the step that contains the first invalid field and focuses that field.

## Payment section for free orders

The generated **Payment Options** wrapper uses `brx-woo-payment-section` to hide the payment heading and methods when the cart does not require payment. If this class is missing from an existing or custom layout, add it manually under **Style > CSS > CSS classes** on that wrapper, without a leading dot.

Keep the terms checkbox, step buttons, and **Place order** controls outside the wrapper. Apply the class to the payment section inside the Checkout step, rather than the entire step. See [Checkout v2 payment section for free orders](/builder/elements/woocommerce/checkout-v2/#payment-section-for-free-orders) for the full steps.

## Recommended review

After generating the multistep layout:

- Test the checkout as a guest and as a logged-in customer.
- Test with **Enable log-in during checkout** both enabled and disabled.
- Test optional and required account creation with WooCommerce username and password generation enabled and disabled.
- Test products that require shipping and products that do not require shipping.
- Review conditional steps, such as account login and shipping.
- Confirm the final payment step contains the payment options, terms, and place order button.
- Test a zero-total order, then change shipping or remove a coupon so payment is required. Confirm the payment section reappears and the terms and Place order controls stay available in both cases.
- Test required field validation and WooCommerce notices.
- Review mobile spacing for the step navigation and buttons.

## Related docs

- [Checkout v2 element](/builder/elements/woocommerce/checkout-v2/)
- [Woo Setup Wizard](/integrations/woocommerce/woo-setup-wizard/)
- [WooCommerce advanced modular elements](/integrations/woocommerce/advanced-modular-elements/)
- [WooCommerce v2 query loops and dynamic tags](/integrations/woocommerce/woocommerce-v2-query-loops-dynamic-tags/)
