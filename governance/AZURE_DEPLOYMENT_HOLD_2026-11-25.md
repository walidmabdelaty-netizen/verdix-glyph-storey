# Verdix Glyph Storey — Azure Deployment Hold

**Review date:** 2026-11-25 (Africa/Cairo)

## Findings

The default branch contained a generic Azure Web Apps template with:
- `AZURE_WEBAPP_NAME: your-app-name`, a placeholder.
- No `package.json`, `package-lock.json`, `npm-shrinkwrap.json`, or `yarn.lock` in the repository tree.
- A Node setup step with npm caching, followed by npm build/test steps and an Azure deploy job using `AZURE_WEBAPP_PUBLISH_PROFILE`.

## Historical run evidence

- Run #1 (ID `39078882031`, 2026-10-17) checked out the repository successfully but failed during `Set up Node.js` because the npm dependency lock file was missing.
- The `npm install, build, and test` step and artifact upload were skipped; the separate `deploy` job was skipped.
- New runs #5–#8 on 2026-11-20–21 ended in `startup_failure`. The latest inspected run #8 (ID `44890116084`) returned an empty Jobs list.
- The available Actions history therefore does not evidence an Azure deployment. The deployments/environments API could not be read through the connected GitHub integration, so Azure-side resource state remains unverified.

## Change in this branch

The active deploy workflow is replaced by a manually triggered notice-only hold:
- No automatic `push` deployment trigger.
- No Node setup, npm install, build, artifact packaging, or Azure deployment action.
- No publish-profile secret access.
- Repository permission is `contents: read`.

## Re-entry requirements

A future deployment workflow must not be restored until the owner confirms the actual app source/package, target Azure Web App, environment protections, and authorized deployment credentials. A repository template or placeholder is not proof that an Azure application or deployment exists.
