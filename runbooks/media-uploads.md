# Runbook — Owner-local media uploads

There is no shared media library. Each owner exposes request-upload/confirm/
update/remove endpoints and keeps its own metadata.

| Owner | Metadata | Endpoint prefix | Permission |
|---|---|---|---|
| Product | `commerce.product_media` | `/admin/products/{id}/media` | `catalog:write` |
| Service | `content.services.image_*` | `/admin/services/{id}/image` | `content:write` |
| Staff photo | `content.staff_profiles.photo_*` | `/admin/staff-profiles/{id}/photo` | `content:write` |
| CMS article | `publishing.article_images` | `/admin/articles/{id}/images` | `content:write` |

## Upload flow

1. `POST …/request-upload` with `{ fileName, mimeType, byteSize, altText?,
   decorative?, … }`. The server generates the object key, creates/updates a
   `pending` row, and returns a short-lived presigned PUT URL.
2. Upload the bytes directly to object storage.
3. `POST …/confirm` (or `/{mediaId}/confirm`). The API HEAD/GETs the object,
   checks magic bytes, `sharp` dimensions, byte/pixel limits, stores SHA-256 and
   best-effort WebP/thumbnail renditions, and marks the row `ready`.
4. `PATCH` alt text, caption, decorative flag, order, or primary.
5. `DELETE` soft-deletes the row and deletes the original plus renditions.

Confirm is mandatory: a presigned PUT cannot enforce size or content type.

## Alt text

Publishing a service, staff profile, product, or article blocks when any active
image is not `ready`, or is neither decorative nor carrying alt text:
`422 MEDIA_ALT_TEXT_REQUIRED` / `422 MEDIA_NOT_READY`. Existing live content is
not hidden retroactively.

## Cleanup

Stale `pending` rows older than 24h are removed by:

- `operations.commerce.product-media-cleanup`
- `operations.publishing.article-media-cleanup`
- `operations.content.service-media-cleanup`
- `operations.content.profile-media-cleanup`

Each job deletes the original and rendition objects. Jobs run only when
`JOBS_ENABLED=true`; their `cleanup()` methods are public for tests/scripts.
