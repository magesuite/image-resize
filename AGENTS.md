# MageSuite_ImageResize

## Overview

- Module: `MageSuite_ImageResize`
- Namespace: `MageSuite\ImageResize`
- Package: `creativestyle/magesuite-image-resize`
- GitLab repo: `magesuite/image-resize`
- Project: reusable MageSuite module (library for other modules)
- Depends on:
  - PHP `imagick` and `bcmath` extensions (not declared in `composer.json`)
  - `Magento\Framework\Image\Adapter\AbstractAdapter` position constants only; no module sequence

## Summary

Imagick-based image resizing library used by `magesuite-lazy-resize` (the standalone `pub/resize.php` thumbnail endpoint) and `magesuite-cms-tag-manager`: reads an original image from `pub/media`, converts CMYK to sRGB, fits it on a white (or transparent for PNG) canvas of the requested size, resizes animated GIFs frame by frame, optionally applies a watermark and saves the result. It also defines the compact binary/base64url watermark configuration format shared with the PIO image worker.

## Features

### 1. Resize (IPET-689, LED-2319)

- Entry: `Service/Image/Resize.php::resize($configuration, $save)`; keys `image_file`, `width`, `height`, `dest_path`, optional `watermark`
- Logic:
  - original read through `Repository/ImageInterface` (preference `Repository/File.php`, `etc/di.xml`): `pub/media/catalog/product<image_file>`, or `pub/media/<image_file>` after `setIsFullImagePath(true)`
  - CMYK / undefined colorspace converted to sRGB (IPET-689: black backgrounds and distorted colours)
  - non-GIF: scaled with aspect ratio and centred on a canvas of exactly `width` x `height`; PNG gets a transparent canvas
  - GIF: every frame resized to `width` x `height` (no aspect ratio), saved with `getImagesBlob()`
- Gotchas:
  - `magesuite-lazy-resize/pub/resize.php` builds `Resize`, `Watermark`, `File`, `WatermarkConfiguration` and `WatermarkEncoder` with `new`, outside Magento's object manager: constructor changes must be mirrored there, and plugins/preferences do not apply on that path
  - `Repository/File.php` hardcodes `BP . '/pub/media'` and writes with plain `file_put_contents` / `mkdir 0777`; no Magento filesystem, so remote storage is not supported
  - `setIsFullImagePath()` is mutable state on a shared service (`magesuite-cms-tag-manager` sets it to `true`)
  - missing original throws `Exception/OriginalImageNotFound`, empty file `Exception/EmptyImageLoaded`

### 2. Watermark (KRA-1736, KRA-1806, MGS-5456)

- Why: the client wanted a permanent brand logo on product images, applied both by Magento and by the PIO worker
- Entry: `Service/Image/Watermark.php::apply()` (called from `Resize`), `Model/WatermarkConfiguration.php`, `Model/Encoder/WatermarkEncoder.php`
- Logic:
  - `watermark` value is base64url of a 28-byte packed header (`CCVVvVVVV`: format version 0, position code, width, height, opacity 0–255, offset X/Y, file size, path length) followed by the image path relative to `pub/media`
  - positions: top-left, top-right, bottom-left, bottom-right, center (with offsets), stretch, tile
  - a missing watermark file silently skips the watermark; invalid data throws `Exception/WatermarkException`
  - `WatermarkConfiguration::__toString()` returns `''` unless image, position, opacity, width, height and file size are all set
- Gotchas:
  - the binary format is a contract with the PIO worker and `magesuite-lazy-resize` (`Service/WatermarkBuilder.php`): changing the pack format or position codes needs a version bump on both sides
  - opacity mapping uses `bcmul` + `round` (MGS-5456: PHP 8.4 rounding difference)
  - zero values (e.g. opacity 0) make `isValid()` false because it uses `array_filter`

## Known inaccuracies

- `Helper/Configuration.php` (placeholder path, media base URL) is not used in this package; its only caller is `magesuite-cms-tag-manager` (`Service/Resize.php`)
- `WatermarkEncoder::decode()` reports the expected version constant instead of the received one in the "Unsupported format version" message
- no `etc/changelog.xml`; `README.md` only links to a Confluence page

## Tests

- `Test/Unit/Model/Encoder/WatermarkEncoderTest.php`: encode/decode round trip, invalid data
- `Test/Unit/Repository/FileTest.php`: read, missing file, save with directory creation (assets in `Test/Unit/assets`)
- Not covered: `Resize` and `Watermark` image processing (covered indirectly by `magesuite-lazy-resize` tests)
