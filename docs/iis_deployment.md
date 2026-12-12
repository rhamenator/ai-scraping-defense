# IIS Deployment Note

This repository is the Python-first stack and does not carry the primary, continuously updated IIS deployment path anymore.

The retired .NET Framework 4.7.2 `System.Web` module, its quick-start helpers,
solution, and manual build workflow are preserved only under
`archive/legacy-iis/`. They are not supported deployment artifacts and are
excluded from source release bundles. CVE-2026-142748 (NemesIIS) is fixed by
updating affected .NET Framework installations on Windows hosts, not by a
Python package update. Check every existing IIS host that runs classic ASP.NET,
including hosts using old versions of this module, and install the applicable
December 2026 security update before serving traffic.

## Use the Dedicated IIS/.NET Repository

For production IIS deployment guidance, use the `.NET` stack documentation in `ai-scraping-defense-iis`:

- `README.md`
- `docs/iis_deployment_guide.md`
- `docs/api_references.md`
- `docs/operator_runbook.md`

## Why This Change

Keeping full IIS runbooks in two repositories caused drift and contradictory instructions. IIS guidance is now maintained in one place to keep operations docs current and auditable.

## Scope Boundary

- This repository remains the canonical Python stack documentation source.
- IIS-first deployment and operator workflows are documented and versioned in the `.NET` stack.
