# Retired IIS/.NET Framework prototype

This directory preserves the former Python repository's .NET Framework 4.7.2
`System.Web` module, IIS reverse-proxy helpers, solution, and manual GitHub
Actions workflow for historical reference. Nothing here is an active build or
supported deployment path. The directory is excluded from source release
bundles.

Do not deploy the archived module. CVE-2026-142748 (NemesIIS) affects classic
ASP.NET on unpatched .NET Framework installations. Existing Windows/IIS hosts
that run this module or other classic ASP.NET applications need the applicable
December 2026 .NET Framework security update and a restart. For a supported
IIS deployment of AI Scraping Defense, use the dedicated ASP.NET Core/.NET 10
repository and follow its IIS guide. That application runtime is outside this
CVE's affected .NET Framework component, but shared Windows hosts must still
be patched if they run classic ASP.NET applications.
