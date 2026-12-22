---
title: "Bricks components as blocks"
description: "Expose Bricks components as Gutenberg blocks so editors can insert styled, property-driven Bricks content directly inside the block editor."
canonical: "https://academy.bricksbuilder.io/integrations/gutenberg/components-as-blocks/"
markdownUrl: "https://academy.bricksbuilder.io/integrations/gutenberg/components-as-blocks.md"
pageType: "article"
section: "integrations"
category: "gutenberg"
lastmod: "2026-12-21T13:28:00.000Z"
---
https://youtu.be/HPpr1QLwgAk

Build a component in Bricks, then make it available as a block in the WordPress block editor. Editors can insert a styled card, testimonial, or call to action and change the values you expose through component properties.

The design stays linked to the main component. Updating that component in Bricks updates its block instances across the site.

## Enable components as blocks

Components as blocks is experimental and disabled by default. You can enable it from the WordPress dashboard under `Bricks → Settings → General → Block editor → Bricks components in the block editor`.

Three options are available:

- **Disabled** (default)
- **Enable individual components manually**
  - Components must be enabled individually to appear in the block editor.
  - In the builder:
    - Open the **Components panel**, hover over a component, click **Use in block editor**, confirm, then save in the builder.
    - Or edit a component, toggle **Use in block editor → Enabled** from the component settings header, and save.
  - A filter in the Components panel lets you view only components enabled for the block editor.
- **Enable all components automatically**
  - All Bricks components are instantly available in the block editor.

When a component is enabled for block editor use, additional block-specific settings appear in the component settings header under "Use in block editor":

- **Block category**: Choose which block category the component should appear under inside the block editor.
- **Block icon**: Select the icon shown in the block picker.
- **Block preview image**: Set an optional preview image that appears in the block inserter.

The block title comes from the component root element's name. The component description supplies the block description. Use a name editors can recognize, such as **Project enquiry**, and a description that explains when to use it.

## Insert a component in the block editor

1. Open or create a post/page in the block editor.
2. Click **Add block (+)** and search for your component by name.
3. Select the component. It renders directly inside the editor.

The component behaves like any other block. You can add text above or below, reorder it, or combine it with other block editor blocks.

### Wide and full-width blocks

The block editor's **Wide width** and **Full width** options apply to the outer WordPress block wrapper. The elements inside the component still use their Bricks layout settings.

A Bricks Container has a default maximum width of 1100px. A component with a Container at its root, or a Container nested inside a full-width root element, can therefore remain constrained even when the Gutenberg block is set to **Full width**.

For a full-width component block, use a Section, Block, or Div with 100% width as the outer element. Set the width or maximum width of any inner Container intentionally, then select the required alignment for the block in Gutenberg.

If the editor preview still differs from the frontend, check both the selected Gutenberg alignment and every Bricks layout element that can set a width or maximum width.

## Customize component properties

When you select a Bricks component block in the block editor, its editable properties appear in the **Block settings sidebar** in the same way as editing an instance in Bricks.

All property types are supported:

- Text
- Rich text
- Icon
- Select
- Toggle
- Global classes
- Image
- Image gallery
- Link
- Query loop *(Query editor (PHP), External APIs, and Query manager are not supported at this time)*
- Repeater *(since Bricks 2.5)*

Each block instance can have unique property values, while the component design remains consistent.

Since Bricks 2.5, the block toolbar of a selected component block also has a **Component properties** button. It opens a searchable list of the same properties, plus **Variant** when the component has variants. Changes in the toolbar, the sidebar, and on the canvas edit the same block values, so all three stay in sync.

{/* screenshot: Selected component block in the block editor with the Component properties toolbar button open, showing the property search and one property control. */}

### Repeater rows

Since Bricks 2.5, connected [Repeater properties](/builder/features/components/#repeater-properties) let editors manage structured lists in the Block settings sidebar. Open an item to edit its fields. Use **Add item**, **Duplicate**, **Delete**, and the up/down controls to manage the list. Nested repeaters expose their own items inside the parent row.

Deleting all rows leaves an empty list for that block instance. Use **Reset** to return to the main component's default rows.

## Edit properties on the canvas {#canvas-editing}

Since Bricks 2.5, you can edit some properties directly in the component preview. Select the component block first, then click the content you want to change.

- **Text**: Click the text and type. Line breaks are not available.
- **Rich text**: Click the text and type. The inline toolbar offers bold, italic, strikethrough, code, subscript, superscript, and underline.
- **Image**: Click the image, then click **Select image** or **Replace image** above it to choose a file from the WordPress media library.

{/* screenshot: Selected component block in the block editor with a heading being edited inline on the canvas and the Replace image button shown above an image in the same component. */}

Canvas editing works when one property is connected directly to the text of a Heading, Button, Basic Text, or Rich Text element, or to the image of an Image element. Use the sidebar or the **Component properties** toolbar button instead when:

- More than one property is connected to the same element setting.
- The value contains dynamic data tags or shortcodes, or the element uses a word limit.
- The image uses dynamic data.
- The element is inside a query loop.
- The rich text contains links, attributes, or block-level markup such as lists or multiple paragraphs.

Other property types, such as Select, Toggle, Link, and Global classes, are always edited in the sidebar or with the **Component properties** toolbar button.

## Fill component slots {#slots}

Since Bricks 2.5, component blocks support [component slots](/builder/features/components/#slots). Blocks you add to a slot render in that slot on the frontend, for that block instance only.

1. Select the component block in the block editor.
2. Below the component preview, click **Add content to** followed by the slot name, for example **Add content to Actions**. Each slot that does not have a slot area yet gets its own button.
3. Add regular WordPress blocks inside the slot area, such as paragraphs, images, or buttons.

{/* screenshot: Component block in the block editor with an Actions slot area containing a Buttons block, and an "Add content to" button below for a second, empty slot. */}

Slots use the name you gave them in Bricks. An unnamed slot shows **Component slot**. If the component has several slots, an unnamed slot shows its position instead, for example **Component slot 2**.

Bricks matches slot content to the slot's internal ID, not its name or position. Renaming or reordering slots in the main component keeps the content in place.

If you delete a slot from the main component, its blocks stay in the post and the block editor shows **Slot removed:** followed by the slot name. These blocks are no longer rendered on the frontend. Move them into another slot area to show them again, or delete them.

## Display component blocks in a Bricks template {#frontend-styling}

To display Gutenberg content inside a Bricks Single template:

1. Add a **Post Content** element to the template.
2. Set its **Data source** to **WordPress**.
3. Set the template conditions to the posts or pages that should use it.
4. Save the template, then save or update the post in the WordPress editor.

The Post Content element renders the post's blocks, including Bricks component blocks. Choose **Bricks** as the source only when the post content itself was built with Bricks. See [Post Content](/builder/elements/single/post-content/) for source options.

### External CSS files

Component blocks also work with the **External files** [CSS loading method](/builder/setup/settings/#css-loading-method). Saving a WordPress post containing components generates the required element styles. Bricks loads these styles when the post renders through WordPress-sourced Post Content.

If a component looks unstyled after an update, save the WordPress post and regenerate Bricks CSS files under **Bricks > Settings > Performance**. If the problem remains, check that the uploads directory is writable and clear any cached CSS.

## Centralized design updates

All block instances remain linked to the main component in Bricks. Any design change you make in Bricks (such as adjusting layout, typography, or spacing) applies site-wide to every instance, including those inside the block editor.

## Buttons and editorial links

A Button inside a component block keeps its Button styling. The default **Theme Styles > Links** selector excludes Bricks Buttons in WordPress Post Content, while ordinary editorial text links still receive Link styles. See [Links and Buttons in WordPress content](/builder/styling/theme-styles/#links-and-buttons) if you need to change that behavior.

![An Atelier North article rendered through a Bricks template, with styled component content and an orange enquiry Button alongside an editorial text link.](imgs/academy25-journal-frontend-1b6154b736.webp)

## Use cases

- **Reusable design elements**: Insert testimonials, event cards, promo blocks, or signup forms into posts.
- **Design consistency**: Global updates in Bricks apply throughout your entire site.
- **Content flexibility**: Editors can update text, images, and toggles per instance, and add their own blocks to slots, without leaving the block editor.
- **Workflow separation**: Designers build components in Bricks, editors use them in the block editor.

Report problems with component blocks in the [Bricks forum](https://forum.bricksbuilder.io/), including the Bricks version and whether the issue appears in the block editor, on the frontend, or both.
