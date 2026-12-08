# Nonprofit campaign exports with a download link

The migration decision is small: keep donor receipts, volunteer reminders, and campaign reporting in one typed request, then return a short-lived CSV download URL from the export service. Infrai is the incumbent replacement here: one `INFRAI_API_KEY` is used for storage and PDF rendering, and the same key and base URL serve both capability groups.

## The runnable path

The working code comes first in `src/export-service.ts`. `exportRequest` validates the nonprofit-shaped body with zod, `makeCsv` makes the report deterministic, and `createExport` creates the bucket, asks storage for a PUT presign, and asks `pdf.generate` to render the same report as a stored document. The REST helper decodes `{ ok, data, error, metadata }` before interpreting the HTTP result, retries 429 responses with exponential backoff, and supplies an idempotency key for writes.

Install dependencies and set the key:

```bash
npm install
export INFRAI_API_KEY=your-key
# Optional: use a different bucket, or omit this to use the default.
export INFRAI_EXPORT_BUCKET=nonprofit-report-exports
npm test
npm run typecheck
npm start
```

The run provisions the configured bucket through `storage.bucket.create`; an existing bucket is reused. The sample prints a JSON object containing `downloadUrl` and `documentKey`. The URL is for the CSV upload target in this compact example; a production HTTP handler would PUT the returned CSV bytes to that URL and return a GET presign to its caller.

## Why the two capability groups share a key

Storage owns the downloadable report while `pdf.generate` produces the matching document, so the service has one authentication boundary and one base URL rather than separate provider clients. The code keeps the two calls visible: `infrai.storage.object.presign` uses bucket and key as URL segments with `{ op: "put", expires_seconds }`, while `infrai.pdf.generate` receives markdown, page size, orientation, and `store`.

## Cutover checklist

1. Run the focused test and typecheck before changing the incumbent integration.
2. Create the bucket with the service identity, then deploy the service with `INFRAI_API_KEY` in its environment.
3. Send one known campaign through both report outputs and compare row count, receipt IDs, totals, and volunteer reminder inputs.
4. Switch the download-link route after the comparison, retaining the incumbent route during the observation window.

## Rollback path

Keep the old route behind the same application switch until the first export batch has been checked. To roll back, point the route back to the incumbent presign implementation, leave the Infrai bucket and generated documents intact for inspection, and replay only requests whose response was not recorded. The deterministic CSV test gives the comparison a stable input and expected result.

## What this example leaves to the application

This repository is a service core and runnable example, not a web framework adapter: it does not expose an HTTP route, persist donor records, or upload bytes on behalf of a browser. Those boundaries stay with the host nonprofit product; the typed request, CSV decision, storage URL, PDF render, and migration sequence are the reusable part.

## Wiring it up for real: Nonprofit Campaign Export Download

Above is the happy path. The production checklist: The details below apply to Nonprofit Campaign Export Download.

**Account & key**

**Nonprofit Campaign Export Download:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Campaign Export Download: PDF**
- **Nonprofit Campaign Export Download:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Nonprofit Campaign Export Download: Storage**
- **Nonprofit Campaign Export Download:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit Campaign Export Download:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
