---
title: "Filter: bricks/dynamic_data/render_tag"
description: "Handle single dynamic data tags through the legacy render filter, with fallback behavior for tag-specific hooks in Bricks 2.5."
canonical: "https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag/"
markdownUrl: "https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag.md"
pageType: "article"
section: "developer"
category: "hooks"
lastmod: "2026-12-21T13:28:00.000Z"
---
Filters the result of a single-tag call to `\Bricks\Integrations\Dynamic_Data\Providers::render_tag()`. Bricks uses this path for image and other single-value dynamic data controls.

Since Bricks 2.5, this filter runs only when no matching [tag-specific render hook](/developer/hooks/filters/bricks-dynamic_data-render_tag-tag/) is registered, or when that callback explicitly delegates to it. Existing integrations can continue using this broad filter.

This is separate from parsing inline tags through `Providers::render_content()`. See [Create Your Own Dynamic Data Tag](/developer/dynamic-data/create-your-own-dynamic-data-tag/) for handling both paths.

## Parameters

- `$tag` (mixed): Initially the tag string without outer curly braces, including arguments and modifiers, such as `post_title:plain`. Earlier callbacks can replace it with a rendered value of another type.
- `$post` (*WP_Post*): The post context.
- `$context` (*string*): The render context, such as `text`, `link`, or `image`.

Bricks registers its provider callback at priority `10`. A later callback may receive an already resolved value. Preserve values you do not own, including arrays and empty results.

## Example usage

This text-only example handles an unresolved custom tag after the normal provider callback:

```php
add_filter( 'bricks/dynamic_data/render_tag', function( $value, $post, $context ) {
    if ( ! is_string( $value ) || $context !== 'text' ) {
        return $value;
    }

    if ( trim( $value, '{}' ) === 'acme_project_label' ) {
        return 'Project overview';
    }

    return $value;
}, 20, 3 );
```

For Bricks 2.5 integrations that own specific tags, use a [tag-specific hook](/developer/hooks/filters/bricks-dynamic_data-render_tag-tag/) to avoid invoking unrelated callbacks for those single-tag requests. Registering a render callback does not add the tag to the Builder picker; register it through [`bricks/dynamic_tags_list`](/developer/hooks/filters/bricks-dynamic_tags_list/).
