---
title: "Media Browser"
description: "Search, upload, optimize, organize, inspect, repair, and select WordPress media from the Bricks Builder Browser."
canonical: "https://academy.bricksbuilder.io/builder/features/media-browser/"
markdownUrl: "https://academy.bricksbuilder.io/builder/features/media-browser.md"
pageType: "article"
section: "builder"
category: "features"
lastmod: "2026-12-21T13:28:00.000Z"
---
The **Media Browser**, introduced in Bricks 2.4, adds media selection and management to the [Builder Browser](/builder/features/builder-browser/). It works with attachments in the WordPress Media Library, so files uploaded or edited in either interface remain available in both.

Use the Media Browser to:

- Select files for Image, Image Gallery, Video, Audio, SVG, and File controls.
- Search and filter attachments by their metadata and file properties.
- Upload local files or import public files from URLs, with optional image optimization.
- Edit attachment details without leaving the builder.
- Select multiple attachments for metadata, download, folder, image-size, and deletion actions.
- Find and resolve common accessibility and file problems with Media Health.

![](imgs/media-browser-main-view-6af3d1248f.webp)

## Open the Media Browser

Open the Builder Browser from the folder icon in the builder toolbar, then select **Media**.

The Media Browser can also open as a picker when you choose or change a file in a supported builder control. The picker limits results to the type accepted by the control. For example, an Audio control shows audio files, while an SVG control only shows SVG files.

Image Gallery opens in multi-select mode. Image, Video, Audio, SVG, and File controls select one attachment at a time. Existing control values are preselected when you reopen the picker.

To confirm a selection in the Bricks picker, click **Insert** or press the default `CMD / CTRL + ENTER`. In Bricks 2.5, you can change this combination under **Manage → Keyboard shortcuts**. It applies to picker selection, not standalone media management. See [Keyboard Shortcuts](/builder/interface/keyboard-shortcuts/).

### Choose the media picker

Go to **Bricks > Settings > Builder > Media > Media picker** and choose:

- **Bricks: Media browser (Default)**: Opens the Bricks interface in supported media controls.
- **WordPress: Media library**: Opens the standard WordPress media picker.

This setting changes the interface, not where the files are stored. Both options use the WordPress Media Library.

## Browse, search, and filter media

Use the sidebar to switch between all media, images, video, audio, Trash, and Media Health. If a compatible media-folder integration is active, folders also appear in the sidebar.

The layout control provides grid, masonry, and list views. Media defaults to 50 results per page. Open the settings popover to change the number of results from 1 to 100 and choose whether attachment details open beside the results or in an overlay.

### Adjust thumbnails and visible details

Open the **More** menu above the results to adjust the Media view. **Thumbnail size** and **Thumbnail fit** are available since Bricks 2.4.6:

- **Thumbnail size**: Choose **Small**, **Medium**, or **Large** in grid view. The default is **Medium**.
- **Thumbnail fit**: Choose **Cropped** to fill each grid thumbnail or **Fitted** to see the whole image without cropping. The default is **Cropped**. This changes the Browser preview, not the attachment or its frontend display.
- **Image dimensions** (since Bricks 2.5): Show each image's width and height in the result metadata. This is off by default and is available across grid, masonry, and list views.

These preferences are remembered in your browser for the current user. Thumbnail size and fit apply only to grid view.

![Media Browser grid showing complete portrait and landscape images, with Thumbnail size set to Medium, Thumbnail fit set to Fitted, and Image dimensions enabled in More.](imgs/media-thumbnail-settings-a32f048c4a.webp)

<div className="screenshot screenshot--control-panel">

![More menu with Medium thumbnail size, Fitted thumbnail fit, and Image dimensions enabled.](imgs/media-thumbnail-menu-detail-922a041844.webp)

</div>

### Search and filter results

Search checks the attachment ID, file name, title, caption, description, and alternative text.

The filter panel includes:

- Media type and MIME subtype.
- Uploader.
- Attached or unattached status. Featured images count as attached.
- Upload date range.
- Minimum and maximum width, height, and file size.
- Images with missing alternative text.
- Media Health status.

Width and height filters appear for compatible image and video types. The missing-alt filter only applies to images. The filter button shows the number of active filters, and **Clear all** removes them.

![](imgs/media-browser-filters-009e1afb46.webp)

## Upload media

Click the upload icon in the Media Browser to open the upload workspace.

### Drop images directly onto a control

Since Bricks 2.5, you can drop a local image onto an **Image** selector or its preview to upload and select it without opening the Media Browser. Dropping onto an existing image replaces that control's selection; it does not replace the original Media Library attachment.

This requires WordPress upload permission and a control that is not using dynamic data. WordPress file-type and upload-size restrictions still apply.

### Upload local files

Drop files into the workspace or click **Browse files**. You can stage and upload multiple files in one batch.

Before a local file is uploaded, you can change its file name without changing the extension. Bricks checks the current WordPress upload directory for conflicts. If the name already exists, rename the file or accept the unique name suggested by WordPress.

Existing attachments cannot be renamed from this workflow. Changing an existing file name could break stored URLs and references.

### Drop images onto an Image Gallery

Since Bricks 2.5, for an **Image Gallery** control, drop one or more images to append them to the selected gallery. Hold **Shift** while dropping to replace the entire selection. A replacement is applied only when every file in the batch uploads successfully. If one fails, the current gallery selection stays unchanged; retry the failed uploads from the error message.

This requires WordPress upload permission and a control that is not using dynamic data. WordPress file-type and upload-size restrictions still apply.

<div className="screenshot screenshot--control-panel">

![Image Gallery control during a file drag, showing Add images and Hold Shift to replace.](imgs/gallery-drop-panel-37c4e6ebca.webp)

</div>

### Import files from URLs

Select **From URL**, then enter one public HTTP or HTTPS file URL per line. Bricks downloads the files into the WordPress Media Library. WordPress upload permissions, allowed file types, and upload-size limits still apply.

### Upload destinations

Open the destination folder before adding files or URLs to the upload queue. Each queued file keeps the folder selected when it was added, even if you browse to another folder before uploading or retry a failed upload.

From Bricks 2.4.4, both local uploads and URL imports support folders from custom media-folder providers as well as HappyFiles.

For custom providers, **No folder assignment** means Bricks has not requested a destination folder. The provider's default upload behavior applies, so the file may still be assigned to a folder. HappyFiles shows **Uncategorized** when no folder is selected.

A provider can also exclude an individual folder from automatic upload assignment, for example a virtual grouping called Collections. Uploads queued there show **No folder assignment** and follow the provider's defaults. This does not prevent uploads into its child folders.

### Optimize images before upload

In Bricks 2.5, select an image in the upload queue and turn on **Optimize before upload**. This works with local files and URL imports for static JPEG, PNG, WebP, and AVIF images.

Choose a preset. Bricks uses WebP when the server supports it and otherwise keeps the source format.

| Preset | Quality | Dimensions |
| --- | ---: | --- |
| Smallest | 65 | Limits width to 1920 pixels |
| Balanced (default) | 82 | Keeps original dimensions |
| High quality | 92 | Keeps original dimensions |

Open **Custom settings** to choose an output format or set a maximum width or height. Bricks preserves the aspect ratio and only resizes images that exceed a limit. The quality slider is available for JPEG, WebP, and AVIF output. For a logo with a transparent background, choose PNG, WebP, or AVIF to preserve transparency.

The preview updates as you change the settings. Drag the divider or focus it and use the arrow keys to compare the original on the left with the optimized image on the right. Choose **Actual size (100%)** to inspect fine details or **Fit to preview** to see the whole image.

Check the file sizes below the preview. If the optimized file is at least 1% smaller, click **Upload optimized**. If the preview shows **No size change** or a larger file, **Upload** uses the original.

<div className="screenshot screenshot--control-panel">

![Upload queue controls showing a WebP filename, Optimize before upload switched on, and the Upload optimized button.](imgs/media-browser-optimize-upload-84f8db853a.webp)

</div>

For a batch, choose **Apply to all images** to copy the settings to the other eligible files. Once an image has a preview, its queue row shows the format and savings (for example, **WEBP −19%**) or **Original**. Click **Upload all** to process optimized uploads one at a time. If you started in a media folder, the uploads go into that folder.

### Edit uploaded files

After an upload completes, you can edit its title, alternative text, caption, and description. Changes to an individual attachment save after you leave the edited field. Select several completed uploads to apply metadata changes in bulk.

For a completed upload, choose **View in library** to find the attachment even if the current folder or filters would hide it. **Remove from list** only clears the upload workspace entry; the attachment stays in the Media Library.

When an intended folder assignment cannot be confirmed, use **Retry folder assignment** on that upload. This retries the assignment on the existing attachment without uploading another copy. From Bricks 2.4.4, this also works with custom media-folder providers.

Completed uploads also offer **Move** when a compatible folder integration is available, plus **Trash** or **Delete permanently** according to the site's Media Trash setting. These actions change the Media Library attachment and require the relevant attachment permissions. A successful Trash or Delete action removes the entry from the upload list.

When Media Health is enabled, images can also be marked **Decorative** during upload. This clears their alternative text and excludes them from the missing-alt check.

If you started the upload from a media control, compatible files can be inserted directly into that control. An uploaded file that does not match the control remains in the Media Library but cannot be inserted into that control.

![](imgs/media-browser-upload-screen-33a1c496dd.webp)

## Inspect and edit an attachment

In the standalone Media Browser, click an attachment to open **Attachment details**. Depending on the Browser setting and available space, the inspector opens beside the results or in an overlay.

The inspector provides:

- A preview for supported images, video, audio, and PDF files.
- File name, dimensions, file size, upload date, author, and generated image sizes.
- Editable title, alternative text, caption, and description.
- A **Decorative** toggle for images.
- Copy URL and download actions.
- Previous and next navigation through the current results, including other result pages.
- Available Trash, restore, and permanent-delete actions.

Metadata changes save when you leave a changed field. Bricks waits for pending saves before closing the inspector or moving to another attachment.

:::note
The **Decorative** flag classifies an attachment for Media Health and clears its stored alternative text. It does not add `aria-hidden`, change an Image or SVG element's frontend markup, or override an element's custom alternative text. Decide whether an image is decorative in the context where it is used.
:::

### Optimize an existing image

In Bricks 2.5, open **Attachment details** for a static JPEG, PNG, WebP, or AVIF image and click the **Optimize image** wand in the toolbar. Choose how to save the result before comparing the preview.

- **Copy** creates a separate attachment. For example, to use a WebP version of a JPEG on one page, choose **Copy**, select WebP under **Custom settings**, then click **Create optimized copy**. Select the new attachment on that page. Other pages keep using the JPEG.
- **Replace** updates the image everywhere the attachment is used. It keeps the attachment ID, file URL, format, and editorial metadata. Review the preview, check the confirmation box, then click **Replace original**.

Both modes require upload permission and permission to edit the attachment. If the preview saves less than 1%, try a lower quality or smaller dimensions before saving.

<div className="screenshot screenshot--control-panel">

![Attachment optimizer with Copy selected and a before-and-after preview showing a 19% size reduction with the Balanced preset.](imgs/media-browser-optimize-existing-95dbcaef64.webp)

</div>

## Select and manage multiple attachments

In the standalone Media Browser, use the selection controls on attachment cards to start a bulk selection. You can select the current page, then use **Select all matching items** to include every result from the current search and filters. Individual items can still be excluded.

Available bulk actions depend on your WordPress permissions and the selected attachments:

- **Edit metadata**: Change selected metadata fields and mark images as decorative.
- **Download**: Prepare the selected files as an archive.
- **Move**: Assign the files to a folder when a compatible folder integration is active.
- **Optimize image** (Bricks 2.5): Create optimized copies or replace the selected images in place.
- **Regenerate image sizes**: Rebuild registered image sizes for selected images.
- **Trash** or **Delete permanently**: Remove attachments after a usage review.

Bulk work is processed in batches. If part of an action fails or is interrupted, the results identify completed, skipped, and failed items and offer a retry when the action can continue.

![](imgs/media-browser-bulk-edit-74f1667ef2.webp)

### Optimize several images

Select attachments in the Media Browser and choose **Optimize image** in the bulk toolbar. Choose **Copy** or **Replace**, pick a preset, and clear the checkbox beside any image you want to exclude. Review the estimated savings before starting. **Replace** requires confirmation because it updates every use of the selected attachments.

![Bulk optimizer with three images selected for copying and an estimated 30% size reduction using the Balanced preset.](imgs/media-browser-optimize-bulk-3b95d00369.webp)

Bricks skips files that save less than 1% and reports unsupported files, including SVGs, GIFs, and animated images. The results show the total size reduction for the processed images. In **Copy** mode, the original files also remain in the library. If processing stops or an image fails, use the retry option to finish the remaining items.

## Trash and permanent deletion

When WordPress Media Trash is enabled, attachments must first be moved to **Trash**. Open Trash from the Media sidebar to restore a file or delete it permanently. If Media Trash is disabled, the Media Browser offers permanent deletion directly.

WordPress disables Media Trash by default. To enable it, edit the `wp-config.php` file in the root of your WordPress installation and add this line before `/* That's all, stop editing! Happy publishing. */`:

```php
define( 'MEDIA_TRASH', true );
```

Media Trash also requires `EMPTY_TRASH_DAYS` to be greater than `0`. See the [WordPress Core attachment deletion documentation](https://developer.wordpress.org/reference/functions/wp_delete_attachment/) for how WordPress handles Trash and permanent deletion.

Before moving attachments to Trash or deleting them permanently, Bricks checks for detected uses and lists affected locations. You must review and acknowledge detected references before continuing with files that are in use.

The usage check covers attachment IDs stored in:

- Saved Bricks elements and page settings.
- Featured images.
- Global classes and theme styles.
- Components.

It does not detect every possible reference. URL-only references, Custom CSS, Code elements, Gutenberg or Classic Editor content, custom fields, unsaved changes, other sites, and external systems are outside the check. Review important files manually before permanent deletion.

:::caution
Deleting an attachment permanently removes its files. Any reference the usage check did not find may become a broken image or download.
:::

## Organize media with folders

Media folders require a compatible integration. Bricks 2.4 includes support for <a href="https://happyfiles.io/" target="_blank" rel="noopener noreferrer">HappyFiles</a>.

To connect your own folder plugin, see [Register a media folder provider](/developer/guides/media-folder-providers/#register-a-provider).

When the integration and your permissions allow it, you can:

- Browse all media, uncategorized media, and nested folders.
- Create, rename, move, and delete folders.
- Drag attachments or a selection into a folder.
- Move selected attachments with the bulk action.
- Upload files directly into the active folder.

Open a subfolder from the folder sidebar or from the child folders shown above the media results. Attachment file names are available when you hover over an item or focus it with the keyboard.

Deleting a folder does not delete its attachments. Their relationship to that folder is removed. Files without another folder become uncategorized, and child folders move to the deleted folder's parent.

![](imgs/media-browser-folders-via-happyfiles-integration-99625db974.webp)

## Check media with Media Health

Media Health audits attachments in the background and groups them by issue. Open **Health** in the Media sidebar to see the scan status, issue counts, decorative images, and attachments that passed all enabled checks.

The available checks are:

- **Missing alt text**: Images with empty alternative text that are not marked decorative.
- **Broken files**: Local original files that are missing, unreadable, or empty.
- **Missing image sizes**: Eligible registered sizes missing from attachment metadata or local storage.
- **Oversized files**: Original files above the configured threshold for their media type.
- **Obsolete formats**: Files whose extensions match the configured list.

If an offload service removes local originals, its integration can use the [`bricks/media_browser/health/file_status` filter](/developer/hooks/filters/bricks-media-browser-health-file-status/) to classify file availability. This changes the health status check; it does not download remote files or make local repair actions available.

Select an issue to inspect the attachment and use the available resolution:

- Add alternative text, mark the image decorative, or ignore the missing-alt finding.
- Generate missing image sizes or regenerate every registered size.
- Optimize an oversized image or replace another oversized file.
- Convert an obsolete image or replace another obsolete file type.
- Replace or relink a broken file, then recheck it.
- Ignore a finding and restore it later if no change is required.

File replacement preserves the attachment ID and editorial metadata, such as title, caption, and alternative text. Replacing, relinking, or optimizing an attachment can affect every location that uses it, so Bricks shows detected usage before applying the change.

### Preserve file URLs during repairs

An in-place repair must preserve the attachment's current upload path and file URL. Choose a replacement in the same compatible format as the original. For example, replacing a JPEG with another JPEG can preserve its URL; replacing it with a WebP file would require a different extension and is blocked.

The same restriction applies to relinking, optimization, and conversion. Bricks rejects an in-place action that changes the upload path, even if the usage check finds no references. Stored URLs in content or external systems may be outside that check.

For a format conversion, use a copy action when offered to create a separate attachment, then select that attachment in the locations that should use it. Otherwise, upload the new file as a separate attachment. Creating a copy does not update existing references to the original.

![](imgs/media-browser-media-health-43c3499d77.webp)

### Configure Media Health

Go to **Bricks > Settings > Builder > Media**. Media Health and all five checks are enabled by default.

The default oversized-file thresholds are:

| Media type | Default threshold |
| ---------- | ----------------: |
| Images     |              1 MB |
| Fonts      |            0.5 MB |
| Documents  |              5 MB |
| Audio      |             10 MB |
| Video      |             50 MB |

Set a threshold to `0` to disable oversized-file warnings for that media type.

The default obsolete extension list is `bmp,tif,tiff`. Enter extensions without leading dots, separated by commas. An empty list disables obsolete-format findings while leaving the other health checks active.

Changing the enabled checks, thresholds, or obsolete extensions updates the Media Health policy. Attachments are checked again against the current policy.

## Permissions

The Media Browser follows WordPress attachment capabilities:

- Upload actions require permission to upload files.
- Metadata, download, regeneration, move, and repair actions require permission to edit the affected attachments.
- Trash, restore, and permanent deletion require permission to delete the affected attachments.
- Site-wide Media Health auditing requires permission to edit attachments uploaded by other users.

Users can inspect attachments they are allowed to see even when they cannot edit or delete them. The bulk optimizer checks which files in a mixed selection are eligible.
