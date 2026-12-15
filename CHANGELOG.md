# Changelog

## 2.2.2 - 2026-12-14

- Add `passthrough=1` only to SVG URLs when `transformSvgs` is false; other image URLs no longer carry the flag

## 2.2.1 - 2026-11-11

- Add an `excludedVolumes` setting to skip native transforms, thumbnails and asset previews for the listed volumes

## 2.2.0 - 2026-11-11

- Add a `volumes` source setting to select a source by asset volume

## 2.1.1 - 2026-11-11

- Crop transforms use the asset's focal point in place of `position`, unless the params set `crop` or `fp`

## 2.1.0 - 2026-10-27

- Serve control panel asset previews from Small Pics at up to 2560px

## 2.0.0 - 2026-10-16

> {warning} This update contains breaking changes. Read the [upgrade guide](https://github.com/SmallPics/craft-smallpics/blob/main/migrating-v1-v2.md) before updating.

- Remove origin settings and `OriginConfig`; use sources
- Default `transformAnimatedGifs` to `true`
- Set `passthrough=1` when `transformSvgs` is false
- Require `smallpics/smallpics-php:^2.0.0`
- Updated to use new Small Pics params
- Add `markfp` for watermark focal points.
- Add `trim` and companion parameters
- Add `markzoom` for watermark zoom.

## 1.3.0 - 2026-08-14

- `getMimeType()` returns `image/avif` when the params don't set `fm`
- Include `jxl` in the list of types in `TransformedImage::getMimeType()`
- Require at least `smallpics/smallpics-php` ^1.2.0

## 1.2.0 - 2026-08-12

- Rename origin syntax to sources; Deprecated origin syntax

## 1.1.0 - 2026-07-24

- Default `transformThumbnails` to `true` to be consistent with `transformNativeImages`
- Fix control panel error when installing without a config file present

## 1.0.0 - 2026-07-16

- Initial release
