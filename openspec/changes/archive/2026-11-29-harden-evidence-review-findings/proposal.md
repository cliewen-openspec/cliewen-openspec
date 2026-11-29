## Why

A failed composition can leave earlier passing evidence available. Invalid report data can omit scope details from a check failure, and Markdown notes under the specs directory can introduce spurious capability names.

## What Changes

Invalidate old evidence for a composition with too few inputs, report the selected scope for invalid evidence, and identify capabilities by their specification files.

## Capabilities

### Modified Capabilities

- evidence-first-verification

## Impact

The CLI retains its exit codes. CI can identify an unavailable report and its scope even when the input is malformed.
