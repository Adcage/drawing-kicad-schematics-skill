# KiCad Schematic Format Reference

KiCad 10 schematics are S-expressions. Preserve KiCad's structure and indentation style when editing.

## Top-Level Shape

```scheme
(kicad_sch
  (version 20260306)
  (generator "eeschema")
  (generator_version "10.0")
  (uuid "...")
  (paper "A4")
  (lib_symbols ...)
  ; wires, labels, junctions, no_connect, symbols
  (sheet_instances
    (path "/" (page "1"))
  )
  (embedded_fonts no)
)
```

## Placed Symbol Checklist

A placed symbol needs:
- `(lib_id "Library:Symbol")`
- `(at x y rotation)` and optional mirror/body settings
- unique symbol `(uuid "...")`
- `Reference`, `Value`, `Footprint`, `Datasheet`, and `Description` properties as applicable
- `(pin "N" (uuid "..."))` entries for used symbol pins
- `(instances (project "name" (path "/root-uuid" (reference "R1") (unit 1))))`

## Connectivity Checklist

- Wire endpoints must land on symbol pin endpoints or other wire endpoints.
- Use labels/global labels for named nets such as `BTN_OUT`, `SCK`, `MISO`, `MOSI`, `RESET`.
- Add `junction` at branch nodes with three or more connected segments.
- Add `no_connect` markers for intentionally unused pins.
- Use power symbols for global rails and `PWR_FLAG` for rails without a driving source.

## Safe Reuse

It is acceptable to copy a symbol cache or component instance pattern from an existing KiCad-generated schematic when the symbol and component type match. Change references, values, coordinates, pin UUIDs, symbol UUIDs, and instances as needed. Never copy unrelated circuitry as a hidden dependency.
