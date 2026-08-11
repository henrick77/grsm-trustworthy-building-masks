# GRSM Trustworthy Building Masks

Preview repository for the corrected and harmonized building-mask resource
described in the IEEE *Geoscience and Remote Sensing Magazine* article
*Toward Trustworthy Building Masks in Remote Sensing: From Dataset Quality to
Training-Free Geometry-Aware Generation*.

## Current status

This repository is a **release preview**, not the frozen corrected dataset.
The standardized quality audit is complete, while correction, target
conversion, human adjudication, license verification, and immutable release
packaging are still in progress. No third-party imagery is redistributed here.

The planned resource keeps three annotation views separate:

1. `native`: the released source annotation and its original semantics;
2. `corrected_native`: a reviewed repair relative to the native target;
3. `harmonized_derived`: a separate visible-building mask created through
   target conversion.

A valid native footprint is not called erroneous merely because it differs
from an image-visible roof or facade. DA3 is not used in label correction or
reference adjudication.

## Repository layout

```text
adapters/      interface notes and future public readers
audit/         frozen audit summaries and protocols
corrections/   future operation and review manifests
licenses/      per-source rights and release-form ledger
manifests/     schemas, dataset scope, and checksums
```

## Release policy

The paper will cite only a snapshot fixed by a version tag and immutable commit
or archive hash. Third-party data remain governed by their original licenses.
Depending on those terms, a source may be released as bundled data, labels
only, a reproducible build recipe, or metadata only.

## Planned citation

Citation metadata will be added when the manuscript author list, DOI, resource
name, and frozen release version are finalized.

## Contact

Project contact and takedown/correction instructions will be added before the
first public data release.
