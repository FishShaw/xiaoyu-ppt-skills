# Security boundaries

- Public repository: only synthetic fixtures and generic skill sources. Do not upload user decks, prototypes or documents even as CI artifacts.
- PR workflows use read-only tokens and ephemeral GitHub-hosted runners. No deployment secrets or `pull_request_target` execution.
- Action references are pinned to commit SHAs; npm dependencies are installed from a committed lockfile with lifecycle scripts disabled.
- The distributed `.skill` package only includes its own Markdown, Python and YAML sources. Node and rendering dependencies are test-only, never shipped.
- Package parsing is bounded, rejects suspicious XML/ZIP layouts and refuses output overwrite. This does not replace sandboxing arbitrary Office documents.

## Dependency audit

`python scripts/audit_dependencies.py` runs the current npm advisory scan. Unrecognized high/critical findings block CI. An exception must match the exact advisory URL, package/version, development-only scope and approval/expiry dates. Exceptions last at most 31 days and expire closed. There are no active exceptions. Add one only after owner approval, in a PR with a documented mitigation.

Initial scan found [ICNS parser denial of service](https://github.com/advisories/GHSA-w3rx-r6r6-pgpr) and [JXL/HEIF parser denial of service](https://github.com/advisories/GHSA-5p2g-fcmc-qvqq) in `image-size`, inherited by the PptxGenJS test dependency. At initial setup no patched release was available. On 2026-12-30 npm audit reported both advisories affecting releases through 2.0.2; the fixture dependency was pinned to 2.4.0 and the transitive PptxGenJS dependency overridden to the same exact version. A clean npm install and current advisory scan report zero vulnerabilities. Do not run `npm audit fix --force` blindly: downgrading PptxGenJS is unnecessary.

The fixture generator still disables all non-PNG parsers and validates the dimensions of the generated PNG; integration runs with a timeout. The earlier two test-only exceptions for image-size 1.2.1 expired on 2026-10-14 and have been removed after confirming the patched version. New unapproved high or critical advisories and expired exceptions still fail. Release creation reruns the live audit.

## Administration

main protections apply to administrators but administrators retain the ability to change repository settings. Do not bypass protection to make CI green. Review sensitive workflow changes and inspect visual evidence in the PR.

Report suspected vulnerabilities to the repository owner without including private artifacts or credentials in a public issue.
