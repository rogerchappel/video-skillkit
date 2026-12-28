# Platform aspect-ratio guidance

`video-skillkit` currently prepares and validates production briefs; it does not
select, enforce, or render a platform-specific aspect ratio. The V1 manifest
contains no platform or aspect-ratio fields, so any dimensions below are
planning suggestions only and must be confirmed against the destination's
current publishing requirements before production.

| Destination style | Suggested planning canvas | Notes |
| --- | --- | --- |
| YouTube-style landscape | 16:9 | Suitable for conventional widescreen product walkthroughs. |
| Short-form vertical feeds | 9:16 | Frame UI carefully; keep important content away from edge controls. |
| Square social feed | 1:1 | Useful when a square crop is explicitly required. |

For example, a 1920×1080 landscape canvas is 16:9. These suggestions are not
CLI output or a guarantee of platform acceptance. The generated JSON remains
platform-neutral; choose and validate delivery dimensions in the separate
rendering workflow after approval.
