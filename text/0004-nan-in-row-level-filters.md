# NaN in Row-Level Filters

## Summary

Row level filters on float fields (`topic_filter_clusterize`,
`topic_filter_intersect` and the per row check of `query`) compare NaN by the
IEEE 754 *totalOrder*, so `x.gt(8.5)` matches +NaN and `x.lt(0.5)` matches
-NaN. This RFC proposes that no comparison ever matches a NaN sample.

## Motivation

The chunk statistics leave NaN out of `min` and `max`, so whether a NaN
sample matches depends on the other values in its chunk: with `> 8.5`, the
NaN in `[1, 9, NaN]` matches together with `9`, while the NaN in
`[1, 5, NaN]` is never read because the chunk is pruned. The same data gives
different answers depending on how it was chunked, and a user filtering on a
sensor value doesn't expect to get the samples where the sensor had no
reading.

## Design

A comparison on a float field never matches a NaN sample, whatever its sign.
This applies to every operator that compares a value (`eq`, `neq`, `lt`,
`leq`, `gt`, `geq`, `between`, `outside`, `in`), and to each item of a float
list. `ex` and `nex` are unchanged.

The pruning already ignores NaN, so only the row level check changes: in
`mosaicod-ext` and `mosaicod-query`, every comparison on a float column gets
an extra `NOT isnan(column)` condition. This matches the aggregators, which
already skip NaN. The SDK and the protocol don't change.

## Drawbacks

- Clients relying on `gt` / `lt` to find NaN samples lose that behaviour.
- Every float comparison carries an extra `isnan` check on each sample.