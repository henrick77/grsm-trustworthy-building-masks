# Adapters

The project already has internal read-only discovery and pairing adapters for
the GRSM unified workspace. Public correction-aware adapters will be copied or
packaged here only after the release schema is frozen.

Required public views are `native`, `corrected_native`, and
`harmonized_derived`. Missing views must return an explicit unavailable state;
they must never silently fall back to another annotation target.
