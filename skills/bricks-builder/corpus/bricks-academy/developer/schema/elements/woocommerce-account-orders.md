---
title: "Account - Orders Schema"
description: "Schema for Bricks Account - Orders element"
canonical: "https://academy.bricksbuilder.io/developer/schema/elements/woocommerce-account-orders/"
markdownUrl: "https://academy.bricksbuilder.io/developer/schema/elements/woocommerce-account-orders.md"
pageType: "article"
section: "developer"
category: "schema"
lastmod: "2026-12-21T13:28:00.000Z"
---
import SchemaJson from '../../../../../components/SchemaJson.astro'

| Property | Value |
|---|---|
| `name` | woocommerce-account-orders |
| `category` | woocommerce_account |
| `tag` | div |
| `nestable` | false |

<SchemaJson path="elements/woocommerce-account-orders.json" />

## Controls

| Key | Type | Label | CSS |
|---|---|---|---|
| `tableBackgroundColor` | color | Background color | `background-color` on `.woocommerce-orders-table` |
| `tableBorder` | border | Border | `border` on `.woocommerce-orders-table` |
| `tableBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.woocommerce-orders-table` |
| `tableTypography` | typography | Typography | `font` on `.woocommerce-orders-table` |
| `theadPadding` | spacing | Padding | `padding` on `.woocommerce-orders-table thead th, .woocommerce-orders-table tbody td::before, .woocommerce-orders-table tbody th::before` |
| `theadBackgroundColor` | color | Background color | `background-color` on `.woocommerce-orders-table thead th, .woocommerce-orders-table tbody td::before, .woocommerce-orders-table tbody th::before` |
| `theadBorder` | border | Border | `border` on `.woocommerce-orders-table thead th, .woocommerce-orders-table tbody td::before, .woocommerce-orders-table tbody th::before` |
| `theadTypography` | typography | Typography | `font` on `.woocommerce-orders-table thead th, .woocommerce-orders-table tbody td::before, .woocommerce-orders-table tbody th::before` |
| `tbodyPadding` | spacing | Padding | `padding` on `.woocommerce-orders-table tbody td` |
| `tbodyBackgroundColor` | color | Background color | `background-color` on `.woocommerce-orders-table tbody td` |
| `tbodyBorder` | border | Border | `border` on `.woocommerce-orders-table tbody td` |
| `tbodyTypography` | typography | Typography | `font` on `.woocommerce-orders-table tbody td` |
| `tbodyHeadingPadding` | spacing | Padding | `padding` on `.woocommerce-orders-table tbody th` |
| `tbodyHeadingBackgroundColor` | color | Background color | `background-color` on `.woocommerce-orders-table tbody th` |
| `tbodyHeadingBorder` | border | Border | `border` on `.woocommerce-orders-table tbody th` |
| `tbodyHeadingTypography` | typography | Typography | `font` on `.woocommerce-orders-table tbody th` |
| `tbodyLinksTypography` | typography | Typography | `font` on `.woocommerce-orders-table tbody td a:not(.woocommerce-button)` |
| `buttonPadding` | spacing | Padding | `padding` on `.woocommerce-orders-table a.woocommerce-button` |
| `buttonBackgroundColor` | color | Background color | `background-color` on `.woocommerce-orders-table a.woocommerce-button` |
| `buttonBorder` | border | Border | `border` on `.woocommerce-orders-table a.woocommerce-button` |
| `buttonBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.woocommerce-orders-table a.woocommerce-button` |
| `buttonTypography` | typography | Typography | `font` on `.woocommerce-orders-table a.woocommerce-button` |
| `paginationMargin` | spacing | Margin | `margin` on `.woocommerce-pagination` |
| `paginationPadding` | spacing | Padding | `padding` on `.woocommerce-pagination` |
| `paginationBackgroundColor` | color | Background color | `background-color` on `.woocommerce-pagination` |
| `paginationBorder` | border | Border | `border` on `.woocommerce-pagination` |
| `paginationBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.woocommerce-pagination` |
| `paginationTypography` | typography | Typography | `font` on `.woocommerce-pagination` |
| `paginationButtonPadding` | spacing | Padding | `padding` on `.woocommerce-pagination a.woocommerce-button` |
| `paginationButtonBackgroundColor` | color | Background color | `background-color` on `.woocommerce-pagination a.woocommerce-button` |
| `paginationButtonBorder` | border | Border | `border` on `.woocommerce-pagination a.woocommerce-button` |
| `paginationButtonBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.woocommerce-pagination a.woocommerce-button` |
| `paginationButtonTypography` | typography | Typography | `font` on `.woocommerce-pagination a.woocommerce-button` |

## Inherited CSS controls

Shared CSS controls available on all elements. Keys are prefixed with `_` and support responsive/pseudo-class variants via colon syntax (e.g. `_typography:tablet_portrait:hover`).

| Key | Type | Label | CSS |
|---|---|---|---|
| `_content` | text | Content | `content` |
| `_margin` | spacing | Margin | `margin` |
| `_padding` | spacing | Padding | `padding` |
| `_marginInlineStart` | number | Margin inline start | `margin-inline-start` |
| `_marginInlineEnd` | number | Margin inline end | `margin-inline-end` |
| `_marginBlockStart` | number | Margin block start | `margin-block-start` |
| `_marginBlockEnd` | number | Margin block end | `margin-block-end` |
| `_paddingInlineStart` | number | Padding inline start | `padding-inline-start` |
| `_paddingInlineEnd` | number | Padding inline end | `padding-inline-end` |
| `_paddingBlockStart` | number | Padding block start | `padding-block-start` |
| `_paddingBlockEnd` | number | Padding block end | `padding-block-end` |
| `_width` | number | Width | `width` |
| `_widthMin` | number | Min. width | `min-width` |
| `_widthMax` | number | Max. width | `max-width` |
| `_height` | number | Height | `height` |
| `_heightMin` | number | Min. height | `min-height` |
| `_heightMax` | number | Max. height | `max-height` |
| `_aspectRatio` | text | Aspect ratio | `aspect-ratio` |
| `_position` | select | Position | `position` |
| `_top` | number | _top | `top` |
| `_right` | number | Right | `right` |
| `_bottom` | number | Bottom | `bottom` |
| `_left` | number | Left | `left` |
| `_insetInlineStart` | number | Inset inline start | `inset-inline-start` |
| `_insetInlineEnd` | number | Inset inline end | `inset-inline-end` |
| `_insetBlockStart` | number | Inset block start | `inset-block-start` |
| `_insetBlockEnd` | number | Inset block end | `inset-block-end` |
| `_zIndex` | number | Z-index | `z-index` |
| `_order` | number | _order | `order` |
| `_display` | select | Display | `display`, `align-items` |
| `_columns` | text | Columns | `columns` |
| `_columnGap` | number | Column gap | `column-gap` |
| `_visibility` | select | Visibility | `visibility` |
| `_overflow` | text | Overflow | `overflow` |
| `_opacity` | number | Opacity | `opacity` |
| `_cursor` | select | Cursor | `cursor` |
| `_isolation` | select | Isolation | `isolation` |
| `_mixBlendMode` | select | Mix blend mode | `mix-blend-mode` |
| `_pointerEvents` | text | Pointer events | `pointer-events` |
| `_perspective` | number | Perspective | `perspective` |
| `_perspectiveOrigin` | text | Perspective origin | `perspective-origin` |
| `_gridItemJustifySelf` | align-items | Justify self | `justify-self` |
| `_flexDirection` | direction | Direction | `flex-direction` |
| `_alignSelf` | align-items | Align self | `align-self` |
| `_justifyContent` | justify-content | Align main axis | `justify-content` |
| `_alignItems` | align-items | Align cross axis | `align-items` |
| `_gap` | number | Gap | `gap` |
| `_flexGrow` | number | Flex grow | `flex-grow` |
| `_flexShrink` | number | Flex shrink | `flex-shrink` |
| `_flexBasis` | text | Flex basis | `flex-basis` |
| `_useMasonry` | checkbox | %s layout | — |
| `_masonryColumn` | number | Columns | `--columns` |
| `_masonryGutter` | number | Spacing | `--gutter` |
| `_masonryHorizontalOrder` | checkbox | Horizontal order | — |
| `_masonryTransitionDuration` | number | Transition | — |
| `_masonryTransitionMode` | select | Reveal animation | — |
| `_typography` | typography | _typography | `font` |
| `_background` | background | _background | `background` |
| `_shapeDividers` | repeater | Custom shape | — |
| `_gradient` | gradient | _gradient | `background-image` |
| `_border` | border | Border | `border` |
| `_boxShadow` | box-shadow | Box shadow | `box-shadow` |
| `_transform` | transform | Transform | `transform` |
| `_transformOrigin` | text | Transform origin | `transform-origin` |
| `_motionElementParallax` | checkbox | Element parallax | — |
| `_motionElementParallaxSpeedX` | number | Horizontal speed | `--brx-motion-parallax-speed-x` |
| `_motionElementParallaxSpeedY` | number | Vertical speed | `--brx-motion-parallax-speed-y` |
| `_motionBackgroundParallax` | checkbox | Background parallax | — |
| `_motionBackgroundParallaxSpeed` | number | Background speed | `--brx-motion-background-speed` |
| `_motionStartVisiblePercent` | number | Parallax start point | — |
| `_cssCustom` | code | Custom CSS | — |
| `_cssClasses` | text | CSS classes | — |
| `_cssId` | text | CSS ID | — |
| `_cssFilters` | filters | CSS Filters | `filter` |
| `_cssTransition` | text | Transition | `transition` |
| `_attributes` | repeater | Name | — |
| `_scrollSnapType` | select | Type | `scroll-snap-type` on `html`, `scroll-snap-align` on `.brxe-section` |
| `_scrollSnapAlign` | select | Align | `scroll-snap-align` on `.brxe-section` |
| `_scrollSnapStop` | select | Stop | `scroll-snap-stop` on `.brxe-section` |
