---
title: "Payment Options Schema"
description: "Schema for Bricks Payment options element"
canonical: "https://academy.bricksbuilder.io/developer/schema/elements/woocommerce-payment-options/"
markdownUrl: "https://academy.bricksbuilder.io/developer/schema/elements/woocommerce-payment-options.md"
pageType: "article"
section: "developer"
category: "schema"
lastmod: "2026-12-21T13:28:00.000Z"
---
import SchemaJson from '../../../../../components/SchemaJson.astro'

| Property | Value |
|---|---|
| `name` | woocommerce-payment-options |
| `category` | woocommerce_checkout |
| `tag` | div |
| `nestable` | false |

<SchemaJson path="elements/woocommerce-payment-options.json" />

## Controls

| Key | Type | Label | CSS |
|---|---|---|---|
| `wrapperDirection` | direction | Direction | `flex-direction` on `.brx-payment-options__control` |
| `wrapperJustifyContent` | justify-content | Justify content | `justify-content` on `.brx-payment-options__control` |
| `wrapperAlignItems` | align-items | Align items | `align-items` on `.brx-payment-options__control` |
| `wrapperGap` | number | Gap | `gap` on `.brx-payment-options__control` |
| `optionGap` | number | Gap | `gap` on `.brx-payment-options__label-group` |
| `optionHoverBackgroundColor` | color | Hover background color | `background-color` on `.brx-payment-options__option:hover` |
| `optionCheckedBackgroundColor` | color | Background color | `background-color` on `.brx-payment-options__option:has(> input[type="radio"]:checked)` |
| `optionCheckedBorder` | border | Border | `border` on `.brx-payment-options__option:has(> input[type="radio"]:checked)` |
| `optionCheckedBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.brx-payment-options__option:has(> input[type="radio"]:checked)` |
| `labelTypography` | typography | Typography | `font` on `.brx-payment-options__label` |
| `labelCheckedTypography` | typography | Typography | `font` on `.brx-payment-options__option > input[type="radio"]:checked ~ .brx-payment-options__option-layout .brx-payment-options__label` |
| `secondaryTypography` | typography | Typography | `font` on `.brx-payment-options__secondary-label` |
| `secondaryCheckedTypography` | typography | Typography | `font` on `.brx-payment-options__option > input[type="radio"]:checked ~ .brx-payment-options__option-layout .brx-payment-options__secondary-label` |
| `contentTypography` | typography | Typography | `font` on `.brx-payment-options__content` |
| `noticeTypography` | typography | Typography | `font` on `.brx-payment-options__empty` |
| `indicatorGap` | number | Gap | `--brx-indicator-gap` |
| `indicatorSize` | number | Size | `--brx-indicator-size` |
| `indicatorBorderWidth` | number | Border width | `--brx-indicator-border-width` |
| `indicatorBorderStyle` | text | Border style | `--brx-indicator-border-style` |
| `indicatorBorderColor` | color | Border color | `--brx-indicator-border-color` |
| `indicatorBackgroundColor` | color | Background color | `--brx-indicator-bg` |
| `indicatorFocusColor` | color | Focus ring color | `--brx-indicator-focus-color` |
| `indicatorCheckedColor` | color | Color | `--brx-indicator-check-color-checked` |
| `indicatorCheckedBackgroundColor` | color | Background color | `--brx-indicator-bg-checked` |
| `indicatorCheckedBorderColor` | color | Border color | `--brx-indicator-border-color-checked` |
| `optionMargin` | spacing | Margin | `margin` on `.brx-payment-options__option` |
| `optionPadding` | spacing | Padding | `padding` on `.brx-payment-options__option` |
| `optionBackgroundColor` | color | Background color | `background-color` on `.brx-payment-options__option` |
| `optionBorder` | border | Border | `border` on `.brx-payment-options__option` |
| `optionBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.brx-payment-options__option` |
| `contentMargin` | spacing | Margin | `margin` on `.brx-payment-options__content` |
| `contentPadding` | spacing | Padding | `padding` on `.brx-payment-options__content` |
| `contentBackgroundColor` | color | Background color | `background-color` on `.brx-payment-options__content` |
| `contentBorder` | border | Border | `border` on `.brx-payment-options__content` |
| `contentBoxShadow` | box-shadow | Box shadow | `box-shadow` on `.brx-payment-options__content` |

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
