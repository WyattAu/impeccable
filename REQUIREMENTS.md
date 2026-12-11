# Requirements: impeccable

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2). One row per workspace member.

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| impeccable-foundation | T2 | shared helper layer of the detector engine | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-common | T2 | IO plumbing and exit-code convention | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-core | T2 | detector rule logic | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-detect | T2 | detect orchestration and non-DOM engines | MS-7 (no distributed binary) |
| impeccable-html | T2 | static HTML engine (DOM model, CSS cascade) | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-browser | T2 | URL and browser engine | MS-7 (no distributed binary) |
| impeccable-live | T2 | live mode session model and verbs | MS-7 (no distributed binary) |
| impeccable-context | T2 | context and utility verbs | MS-7 (no distributed binary) |
| impeccable-hook | T2 | design hook verbs | MS-7 (no distributed binary) |
| impeccable-comp | T2 | pure comp-fidelity foundation | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-comp-verbs | T2 | comp-fidelity verb orchestrators | MS-7 (no distributed binary) |
| impeccable-bundle | T2 | page JS bundler | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable-skills | T2 | skills install/link verbs | MS-7 (no distributed binary) |
| impeccable-wasm | T2 | in-page wasm rule core | MS-7 (no distributed binary), MS-12 (no telemetry) |
| impeccable | T2 | CLI front-end | MS-12 (no telemetry) |
| xtask | T1 | build tooling | MS-6 (no service), MS-7 (not distributed), MS-12 (no telemetry) |
