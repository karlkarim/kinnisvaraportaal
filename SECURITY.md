# Security maintenance

On 2026-12-10, unused dependencies were removed and the npm lockfile was refreshed within the existing declared version ranges. `npm ci --ignore-scripts`, `npm run build`, and `npm audit` were checked; the resulting audit reported no known vulnerabilities in the installed dependency graph.

Dependabot alerts and automated security fixes are enabled. The Dependabot configuration groups security updates and disables routine version-update pull requests. Recheck builds when merging future dependency updates.

This dependency audit is not a full application penetration test. The API database connections currently set `ssl.rejectUnauthorized: false`; configure the database provider's trusted CA and certificate verification before treating the connection as fully verified. This setting was not changed during dependency remediation because the production database certificate configuration was unavailable.

The existing lint check reports 21 errors and 3 warnings in unchanged application source. The production build passes. No production database access or live deployment verification was performed as part of this dependency update.
