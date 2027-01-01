# Fork pipeline and maintenance

## Scope

This public fork tracks [Swiftfender](https://github.com/SwiftOnSecurity/Swiftfender). At the inspected default branch `main`, the tracked tree is an announcement README only. It describes intended Windows PowerShell diagnostic tooling, not an implemented or released tool in this checkout.

Preserve upstream attribution and its original README. No repository license file was present at inspection; this runbook does not create a license grant or authorize redistribution of future material.

## Architecture and build

There is no tracked application implementation, script, package manifest, build definition, test suite or dependency lockfile in the inspected tree. The intended source and tool paths mentioned by the upstream announcement do not exist in this checkout. As a result, no build, installation, execution or output can be reproduced from the current repository. Do not invent commands or fetch an executable from an unofficial source to fill this gap.

## CI, releases and credentials

No GitHub Actions workflows or release build automation were present. No workflow-defined credential names exist to document. Do not assume account credentials are absent from that observation. There is no artifact to sign, package or publish.

The fork uses non-destructive default-branch protection (no force push or deletion) and version-tag protections. No required CI context is defined because the checkout has no configured CI. Absent tests are not passing tests.

## Maintenance and security

Follow the upstream project for actual source and licensing. Before introducing executable material, verify its provenance, scope, license and system requirements. Review privilege boundaries and use isolated disposable test fixtures with no real credentials or production systems. Document actual dependencies and build/test commands only after source exists and has been reviewed. Do not add unsupported behavior or claim tool readiness from an announcement.

For documentation changes, inspect the exact diff and use a fork-local pull request. Preserve the upstream README, do not publish or tag a release based on this placeholder, and keep any future secret configuration out of version control.
