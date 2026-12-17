# Component review

Use this procedure when adding or changing material and before approving an in-scope release. The inventory describes what the recipient receives and the sources of those materials. It is not a copy of the dependency manifest.

## Build the inventory

1. Identify the exact commit, build inputs, delivery channels and final artifacts using the [scope decision](../SCOPE.md). Compare manifests, lockfiles, vendored files, runtime directories and installer downloads with the package itself.
2. For each component, record its name, version or commit, source, how it enters the release, and whether it is bundled, linked, modified, downloaded at installation or only used to build. Record an integrity value for artifacts obtained from outside the release where one is available and checked.
3. Verify the license text and notice at the actual upstream revision. Use SPDX identifiers or expressions when available; keep the underlying license text and identify any exceptions or choices. Do not treat a registry label as proof of the terms.

## Decide for the actual delivery

| If the component is… | Record… |
| --- | --- |
| Redistributed in source or binary form | The applicable rights, restrictions and obligations and how recipients obtain notices and any required source. |
| Modified or combined with other code | The upstream base, Ryovx changes, integration or linking method, and obligations that follow from that use. |
| Obtained from a channel that can change | Its exact fetched version and checked artifact digest for the qualified distribution. If historical evidence is absent, record the gap. Pin inputs for repeatable delivery instead of assuming current upstream bytes were used before. |
| Unclear, incompatible or missing authority | The reason it cannot be approved, who reviews it and what removal, replacement, permission or integration change is required. |

The program owner approves or blocks each affected distribution based on the inventory, [distribution checks](distribution.md) and [artifact evidence](artifacts.md). For subsequent releases, compare the new inventory to the last one and recheck the new package. Archive the versioned inventory and the decision with that release. [Return to the repository guide](../README.md).
