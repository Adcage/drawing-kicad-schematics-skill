# KiCad CLI Validation Reference

Use explicit output paths so validation artifacts do not appear in the wrong project directory.

## Find CLI

Prefer `kicad-cli` on `PATH`. On Windows, also check installed KiCad directories such as:

```powershell
Get-Command "kicad-cli" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Source
where.exe "kicad-cli"
```

## ERC

```powershell
kicad-cli sch erc --format json --severity-all --exit-code-violations --output "reports\design-erc.json" "design.kicad_sch"
```

Use `--exit-code-violations` when possible. A nonzero result means repair or report failure.

## Exports

```powershell
kicad-cli sch export pdf --output "exports\design.pdf" "design.kicad_sch"
kicad-cli sch export svg --output "exports" "design.kicad_sch"
kicad-cli sch export netlist --format kicadsexpr --output "exports\design.net" "design.kicad_sch"
kicad-cli sch export bom --output "exports\design.csv" "design.kicad_sch"
```

Inspect the netlist for requested references and named nets. Export success does not prove electrical intent; ERC and netlist checks complement each other.
