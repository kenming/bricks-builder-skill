---
title: "Filter: bricks/dynamic_data/render_tag/{tag}"
description: "Handle a specific dynamic data tag without running unrelated single-tag render callbacks."
canonical: "https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag-tag/"
markdownUrl: "https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag-tag.md"
pageType: "article"
section: "developer"
category: "hooks"
lastmod: "2026-12-21T13:28:00.000Z"
---
Since Bricks 2.5, use `bricks/dynamic_data/render_tag/{tag}` to supply the result for one dynamic data tag when Bricks calls `\Bricks\Integrations\Dynamic_Data\Providers::render_tag()`.

Replace `{tag}` in the hook name with the exact parsed base tag, without braces, arguments, or modifiers. For example, `{acme_project_label}` and `{acme_project_label:plain}` both use `bricks/dynamic_data/render_tag/acme_project_label`. Names are not converted to slugs.

This hook applies to the single-tag rendering path used by image and other single-value controls. It does not automatically handle every tag inside inline text parsed by `Providers::render_content()`. See [Create Your Own Dynamic Data Tag](/developer/dynamic-data/create-your-own-dynamic-data-tag/) for tag registration and the separate content filters.

## Parameters

Register the callback with three accepted arguments:

- `$tag` (*string*): The tag without outer curly braces, including its arguments and modifiers. For `{acme_project_label:plain}`, the callback receives `acme_project_label:plain`.
- `$post` (*WP_Post*): The post context.
- `$context` (*string*): The render context, such as `text`, `link`, or `image`.

## Return values and precedence

If the tag-specific hook has a callback, Bricks uses its result instead of running the broad [`bricks/dynamic_data/render_tag`](/developer/hooks/filters/bricks-dynamic_data-render_tag/) filter. When no specific callback exists, the broad filter runs as before.

The specific callback supplies the complete result. Returning the original tag, `null`, `false`, `0`, or an empty string does not trigger the broad fallback. Other callbacks attached to the same specific hook still follow normal WordPress filter priority rules.

The broad filter contains Bricks' provider resolution. Bypassing it also skips the provider's argument, modifier, and fallback processing, and its [`bricks/dynamic_data/tag_value_parsed`](/developer/hooks/actions/bricks-dynamic_data-tag_value_parsed/) action. Handle the syntax your tag supports or delegate explicitly.

Return a value appropriate to the consumer. For an image control, return an array whose first item is an attachment ID or image URL. Use an attachment ID when Bricks needs image sizes and `srcset` metadata. Bricks' existing nested-image-tag handling still runs after the callback.

## Example usage

This text-only example reads the current post's `project_label` custom field. It does not implement arguments or modifiers. Add it to your own plugin or child theme, and register `acme_project_label` in the Builder picker as described in [Create Your Own Dynamic Data Tag](/developer/dynamic-data/create-your-own-dynamic-data-tag/).

```php
add_filter( 'bricks/dynamic_data/render_tag/acme_project_label', function( $tag, $post, $context ) {
    if ( $context !== 'text' || ! ( $post instanceof WP_Post ) ) {
        return '';
    }

    $value = get_post_meta( $post->ID, 'project_label', true );

    return is_scalar( $value ) ? esc_html( (string) $value ) : '';
}, 10, 3 );
```

Keep separate inline-content handling if this custom tag must also work inside a sentence or other mixed text content.

## Delegating to the broad filter

If your callback cannot handle a tag's requested form, it can explicitly call the broad filter:

```php
return apply_filters( 'bricks/dynamic_data/render_tag', $tag, $post, $context );
```

This runs the normal broad callback chain, including provider resolution, and gives up the reduction in unrelated callbacks for that request. Calling `Providers::render_tag()` again with the same tag would re-enter your specific callback; use the broad filter for delegation instead.
