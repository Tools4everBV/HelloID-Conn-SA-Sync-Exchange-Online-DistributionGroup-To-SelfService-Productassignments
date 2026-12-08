# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-08

### Added
- Test run (`$testRun`, `$testRunProducts`, `$testRunMaxProducts`) to limit the run to a few products and log every planned change.
- Safety thresholds (`$grantThreshold`, `$revokeThreshold`): the run is blocked when the number of planned grants or revokes reaches the threshold.
- `$onlyEnabledProducts` and `$checkProductActions` settings.

### Changed
- Restructured to the standard task layout: a single try/catch with an action message, `Write-StatusMessage` and `Write-SummaryMessage` logging, and one result message (Success, Warning or Failed).
- Performance: users and productassignments are indexed in hashtables for fast lookups, and the members are only queried for the Distribution Groups that are linked to a product in scope.
- `$dryRun` now defaults to `$true`. Set it to `$false` to actually grant and revoke productassignments.
- Only enabled products are in scope by default (`$onlyEnabledProducts = $true`). Set it to `$false` to include disabled products.
- A product with an invalid Distribution Group Guid in its SKU is skipped instead of stopping the whole run.

### Fixed
- Products whose Distribution Group is not found or whose members could not be queried are skipped, so productassignments are never revoked because of this.
- Soft-deleted HelloID users and productassignments that have already been returned are ignored.
- Errors while granting or revoking productassignments are always logged (not only with verbose logging).
- Duplicate dry-run status message for revokes (the second message is now the summary).
- Users without a HelloID user were not skipped correctly when verbose logging was disabled.

## [1.1.2] - 23-11-2026

### Added
- README: added best practice synchronization frequency warning. Run once; if scheduled, maximum once per month.

## [1.1.1] - 23-07-2026

### Changed
- Exchange Online distribution group filtering is now optional; leave `$exchangeGroupsFilter` as `$null` to query all groups

## [1.1.0] - 28-05-2026

### Changed
- Secret authentication to certificate authentication

## [1.0.1] - 28-05-2025

### Fixed
- Corrected verbose logging -eq true to write-verbose (#2)

## [1.0.0] - 10-02-2025
Initial commit with base functionality

