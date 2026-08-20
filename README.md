# m365-connector-dist

Release artifacts for the Microsoft 365 MCP connector: npx-runnable npm
tarballs consumed by the Cursor plugin's `mcp.json`.

Each release carries one asset, `microsoft-connector-<version>.tgz`, packed
from the connector source with `npm pack`. The plugin runs it as:

```
npx --yes --package=<release asset URL> m365-mcp serve
```

The tarball contains compiled JavaScript only — no credentials, no tenant
configuration. Tenant and client IDs are supplied by the installing plugin's
environment.
