# Wastewater Tank Monitoring UI

Feature-based React + TypeScript frontend for monitoring foam coverage, foreign objects, and overflow during wastewater-tank cleaning. It uses the backend proxy for the `aiot-stream-cv` API and includes local-only event/sensor record validation. Uploaded files are processed in the browser and are not sent to a server.

## Run locally

The app requires the FastAPI authentication backend. From the shared workspace, configure `.env`
using `.env.example`, then start the services:

```bash
docker compose up -d --build
```

Open http://localhost:3000 and sign in with `ADMIN_EMAIL` / `ADMIN_PASSWORD` from the workspace `.env`.
The admin can create accounts from **Accounts**. Operators can view monitoring/history and use local
data validation; account management is admin-only. Public signup is not enabled.

For frontend development, leave backend, PostgreSQL and CV running, then in this folder:

```bash
npm ci
npm run dev
```

Vite proxies `/api` to http://127.0.0.1:8000. The default API base URL is `/api`, also used by the Docker
Nginx gateway. If changing `VITE_API_BASE_URL`, point it at the authentication backend, not directly at
CV, and keep cookie origins consistent. Restart Vite after environment changes.

Sessions use HttpOnly JWT cookies and automatic refresh. Tokens are not stored in localStorage.
The **Sample data** toggle is available after login. Uploaded validation files stay in the browser.
See the [workspace README](../../README.md) and [backend/README.md](../backend/README.md) for environment and API setup.

## Monitoring states (P0)

- A camera with no inference result is `waiting`, not zero detections. The client also accepts
  `null` from older CV API versions. Camera connectivity comes from `/health`; AI failures are
  shown separately on the camera card.
- API status is connected when all four monitoring endpoints have fresh successful responses,
  partial when only some do, and unavailable when none do. Camera outages do not imply API failure.
- Requests run as one batch, then wait five seconds before the next batch. Manual refresh cannot
  overlap an active batch. Switching demo/live or unmounting cancels outstanding requests and
  ignores late results; returning to live clears all demo data.
- Last successful receipt times are tracked separately per endpoint. Failed endpoints retain
  their last good data with a stale notice. Data also becomes stale after 15 seconds without
  a successful update. Old AI `measured_at` timestamps independently invalidate object counts,
  even when the API itself is reachable. Demo timestamps are exempt from this age check.
  Keep the browser and CV host clocks synchronized when running on separate machines.

Manual checks with the sample configuration:

1. Start the CV API and UI. `cam01` should show detections; `cam02_offline` should show a camera
   connection problem without making the observations endpoint fail.
2. Stop the API. The UI should mark retained data as stale and withhold current camera/object totals.
3. Restart the API. Polling should recover without reloading the page.
4. Toggle demo on/off while requests are pending. No demo values should remain in live mode.

## Camera inspection (P1)

Select a camera card to open its larger annotated snapshot and per-source details: input/processing
FPS, inference time, frame latency, received/dropped frames, reconnect count and latency p95.
Foam coverage is read only from `observation.analyzers.foam_coverage`. A percentage is shown only
for an `ok` measurement with a value in the 0–100 range; missing or invalid values are not shown
as `0%`. Calibration and analyzer errors are shown with their status, error text, and available
update time. Overflow status and changed-area ratio are read from
`observation.analyzers.overflow`. Currently, the `foreign_object` and `overflow` event types have
Vietnamese labels and are included in the alert filter; the legacy `zone_intrusion` event remains
available as “Xâm nhập vùng”.

The read-only `GET /zones` endpoint supplies configured monitoring polygons in original-frame pixel
coordinates, class filters and dwell/leave timers, including sources with no zones. Missing/stale
zone data is marked explicitly and does not prevent the four core monitoring endpoints from working.
Configuration changes still require editing the CV YAML file and restarting CV.

Snapshots display loading/error states, time out after four seconds, and retry on the next poll.
The larger preview also has a manual retry button. Image errors are independent of camera health.
This view uses periodically refreshed JPEG snapshots; continuous video playback is not included.
Demo mode includes sample track IDs and zone configuration without making snapshot requests.

Manual checks: select each camera, verify foam percentage and update time follow the analyzer
measurement, confirm missing values never appear as `0%`, inspect calibration/error states, and
check that overflow/foreign-object events use the correct labels and alert filters. Also inspect
zone coordinates/timers, disconnect a source, and interrupt snapshot requests to verify errors
and retry independently of the JSON API.

### Testing without a webcam

The CV service can use its recorded sample video instead of a USB camera. In the
[CV repository](../../aiot-stream-cv), download the sample assets and select regions from the video:

```bash
python scripts/download_assets.py
python scripts/pick_roi.py --source data/vtest.avi --clean calib/clean.jpg
```

Run the CV service with a source configured to use `data/vtest.avi` to exercise the stream and
authenticated API path. This video shows a generic outdoor scene, not a wastewater tank, so its
foam percentage is not meaningful and overflow alerts are unlikely. Use the frontend's **Dữ liệu
mẫu** toggle to verify the Vietnamese event labels, filters, and example foam/error states without
relying on CV detections.

### Frontend analyzer contract

The frontend observation DTO places analyzer measurements under `analyzers`; `foam_coverage` is
read only from there and is not part of the frontend's top-level observation shape. The frontend
mock follows the same shape:

```json
{
  "status": "ok",
  "source_id": "cam01",
  "analyzers": {
    "foam_coverage": {
      "status": "ok",
      "foam_coverage_pct": 94.3,
      "updated_at": "2026-11-30T10:00:00+07:00"
    }
  }
}
```

Manual checks: verify a real nested foam measurement through the
authenticated backend; verify calibration, analyzer error, and missing-measurement displays; confirm
the update timestamp refreshes; and filter for both `foreign_object` and `overflow`.

The CV contract documents one foam-coverage measurement and one overflow measurement per source.
These remain scalar measurements; multiple event zones are represented by `/zones` and event
`zone_id` values. If a camera must report independent analyzer readings for multiple tanks, agree
on a keyed per-zone payload with CV first rather than converting the current fields to arrays in the
frontend alone.

## Event history and evidence (P2)

Open **Event history** to browse earlier sessions. Filter by camera (including historical cameras),
event type and local date/time; filters are sent as timezone-aware ISO instants. Apply filters to reset
pagination. Pages retain an API snapshot until **Get latest data** is selected, so incoming events
do not shift rows between pages. CSV/JSON export includes all matching events in that snapshot, not
only the current page. Demo history/export is local and explicitly labelled.

Event details show zone, track ID and dwell time. The dialog refreshes pending clip status until it
becomes ready, failed or interrupted, and cancels requests on close. Images have loading/error/retry
states. Ready browser-compatible clips play inline; unsupported codecs/player errors offer a download
fallback. Expired or missing evidence is described without showing a broken media element.

This feature requires the P2 CV API. Evidence expiry is disabled by default; configure it in the CV YAML
if desired. Keep `output/events.jsonl`, `output/evidence/` and `output/evidence-metadata/` together when
persisting/migrating data. History/export currently scans JSONL and is intended for the prototype scale.

Checks: create events, restart CV, browse old events; filter/page while new events arrive; export and
compare the full filtered count; open a pending clip; simulate an image/player failure; enable retention
in a disposable output directory and confirm history remains after evidence expires.

## Features

- **Monitoring**: source health, current observations, session metrics, recent events and event evidence.
- **Data validation**: client-side JSON, JSONL/NDJSON, and CSV checks for the current event contract or the project brief's common sensor-record shape; validation report can be downloaded.
- **Feature organization**: `src/features/monitoring`, `src/features/events`, and `src/features/data-validation`, with shared API types and client in `src/shared/api`.

Workflow editing, device control, event acknowledgement, and dataset upload are intentionally not presented as working controls: the current backend has no corresponding API. Validation is a local file check, not model-accuracy evaluation or image/video annotation review.

The current API fields and storage behavior are documented in `aiot-stream-cv/docs/data-contract.md` in the sibling CV repository.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) so commit history is consistent and easier to scan:

```text
<type>[optional scope]: <short description>
```

Use the imperative where practical, keep the summary concise and do not end it with a period.
Common types:

| Type | Use |
|---|---|
| `feat` | Add or change user-facing functionality |
| `fix` | Correct a bug |
| `docs` | Documentation-only changes |
| `style` | Formatting or styling without behavior changes |
| `refactor` | Restructure code without changing behavior |
| `test` | Add or update tests |
| `build` | Build system or dependency changes |
| `ci` | CI configuration changes |
| `chore` | Other maintenance |
| `perf` | Performance improvement |

Examples:

```text
feat(monitoring): add source health summary
fix(validation): reject duplicate CSV headers
docs(readme): explain local API setup
refactor(api): centralize response parsing
test(validation): cover malformed JSONL rows
```

For an incompatible change, add `!` after the type/scope or include a `BREAKING CHANGE:` footer, as described in the Conventional Commits specification:

```text
feat(api)!: rename event source field
```

## Changelog

Development milestones are summarized in [CHANGELOG.md](CHANGELOG.md). They are dated notes from the current work session, not published release tags; use Git history as the source for exact commit-level dates.

## Build

```powershell
npm run build
```
