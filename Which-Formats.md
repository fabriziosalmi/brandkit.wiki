# Which formats you actually need

Thirty-two are available. A launch needs about eight of them. Generating everything is free, so the question is not what to generate but **what to actually wire up**, since every asset you deploy is one you have to keep current.

## The shape of the catalogue

| Aspect | How many | Examples |
| --- | --- | --- |
| **Wide** | 17 | `website` 1200x630, `presentation_slide` 1920x1080, `twitter` 1500x500, `linkedin` 1200x627, `email_header` 600x200, `document_header` 1200x200 |
| **Square** | 10 | `webapp` 512x512, `social` 1080x1080, `thumbnail_large` 300x300, `square_logo_large` 100x100, `social_icon_large` 48x48, `social_icon_small` 32x32 |
| **Tall** | 5 | `ebook_cover` 1600x2560, `mobile` 1080x1920, `instagram` 1080x1350, `background_mobile` 360x640 |

Grouped into seven categories: Web Application, Website, Social Media, Mobile, General Purpose, Business Documents, Publishing. Output as PNG, JPG, WEBP or ICO.

## By what you are launching

### A website

- `website` 1200x630 for the **Open Graph image**, the one that appears when someone shares a link. The most visible asset you will produce
- `social_icon_small` 32x32 as **ICO** for the favicon
- `webapp` 512x512 for the manifest and for Apple touch icons
- `thumbnail_large` 300x300 for cards and listings

Four assets covers a site. Note that the OG image at 1200x630 is also what Facebook and LinkedIn use, so those formats are near-duplicates you probably do not need separately.

### A web or mobile app

- `webapp` 512x512, the source for every generated icon size
- `social_icon_small` 32x32 and `social_icon_large` 48x48
- `mobile` 1080x1920 if you need a splash or store screenshot background

Export the icons as **PNG**, not JPG: an app icon needs the alpha channel and JPG does not have one.

### Social presence

- `twitter` 1500x500 for the header
- `social` 1080x1080 for posts
- `instagram` 1080x1350, since the tall crop is what the feed actually shows
- `linkedin` 1200x627

The presets in the UI (Social Media Pack, Website Essentials, Mobile App Pack, Complete Branding) are exactly these groupings, so use the preset and prune rather than picking from 32.

### Documents and publishing

- `document_header` 1200x200 and `email_header` 600x200, both very wide: only a horizontal lockup survives at 200px tall
- `presentation_slide` 1920x1080
- `ebook_cover` 1600x2560, the only strongly portrait format and the one most likely to need a different composition entirely

## Choosing the output type

| Type | Use for | Not for |
| --- | --- | --- |
| **PNG** | Anything needing transparency: icons, logos over unknown backgrounds | Large photographic banners, where the file is heavy |
| **WEBP** | Web delivery, when you control the markup. Smaller at the same quality | Anywhere a consumer might not support it, such as some email clients |
| **JPG** | Photographic backgrounds, OG images with a filled background | Anything with a transparent area or hard edges and text |
| **ICO** | The favicon, and only that | Everything else |

A common mistake worth avoiding: exporting the favicon as PNG only. Browsers handle it, but `favicon.ico` at the site root is still the most reliable path and ICO is one of the four output types for exactly that reason.

## Two things to check in the output

**The small square icons.** They are where a detailed logo fails, and they are also the assets seen most often. If the 32x32 is unreadable, that is the signal to use a simplified mark, see [Preparing your source image](Source-Image).

**The very wide formats.** 1200x200 and 600x200 give you a 6:1 strip. A square logo centred in that leaves two thirds of the image empty, which usually means those two formats want a horizontal lockup rather than the mark.
