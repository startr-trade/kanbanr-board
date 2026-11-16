# Changelog: observability

## 1.2.0 (2026-11-16)

**Added**
- Area `dashboards`, option `audit-review`, with the check `audit-area-answered`.
- Checks `touching-items-tested` and `ci-passed-for-logging` on `observability-needs: general`.

**Changed**
- `dashboards: release-view` is recommended beside `service-health`.

**Removed**
- Nothing.

## 1.1.0 (2026-11-10)

**Added**
- Area `audit-trail`, option `tagged-in-general-logs`.

**Changed**
- `general-observability: otel-own-stack` detects `deploy/observability/`.

**Removed**
- Nothing.

## 1.0.0 (2026-11-01)

**Added**
- Areas `observability-needs`, `general-observability`, `audit-trail` (option `separate-append-only-sink`), `dashboards` (options `service-health`, `release-view`, `none-yet`).
