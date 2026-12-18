# 4.5.1 - 2026-12-18

## Summary

This release updates the ITDE to version 6.6.1 which by default forwards ports only inside ITDE's Docker network.

CLI command `exaslct run-db-test` and the underlying API have therefore been enhanced to support a new parameter `port-bind-address` and the affected test cases have been updated.

The release also switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| filelock | CVE-2026-144333 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144334 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144335 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144336 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144338 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144339 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144340 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144342 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144349 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144350 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144351 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144352 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144353 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144381 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144382 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144383 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144384 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144385 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144386 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144387 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144388 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144389 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144391 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144392 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144393 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144394 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144395 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144403 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144404 | 4.2.6 | 4.3.0 |
| filelock | CVE-2026-144405 | 4.2.6 | 4.2.12 |
| soupsieve | CVE-2026-126190 | 3.0.4 | 4.0.0 |
| tornado | CVE-2026-126347 | 6.6 | 6.6.1 |

## Refactorings

* Updated exasol-toolbox to 14.0.1
* #432: Switched to Trusted Publishing

## Dependency Updates

### `main`

* Updated dependency `click:8.5.0` to `8.5.1`
* Updated dependency `exasol-bucketfs:2.3.1` to `2.4.1`
* Updated dependency `exasol-integration-test-docker-environment:6.5.1` to `6.6.1`
* Updated dependency `exasol-script-languages-package-management:2.0.0` to `2.1.0`
* Updated dependency `pydantic:2.14.2` to `2.14.4`

### `dev`

* Updated dependency `exasol-toolbox:10.5.0` to `14.0.1`
* Updated dependency `tqdm:4.70.1` to `4.70.2`
