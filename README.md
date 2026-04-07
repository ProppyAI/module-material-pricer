# module-material-pricer

HARNESS module: Material pricing — distributor lookups, catalog management, cost calculations.

## Entity Contract

- **Produces:** line-item
- **Consumes:** estimate

## Tools

- `lookup-price` — Look up current price for a material from distributor
- `update-catalog` — Update the local material catalog with current pricing
- `calculate-materials` — Calculate materials needed for an estimate

## Validation

```bash
harness module validate .
```
