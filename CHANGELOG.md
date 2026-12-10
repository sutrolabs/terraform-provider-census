# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [2.0.1] - 2026-12-10

### Fixed
- **`census_sync` no longer requires a primary identifier**: Syncs with no `field_mapping` marked `is_primary_identifier`, such as Google Ads Enhanced Conversion syncs, can be planned and applied again. Fivetran Activations decides whether the destination object needs one.


## [2.0.0] - 2026-11-24

### Added
- **`census_activation` resource and data source**, for use in place of `census_destination`. An activation pairs a source (`group_id`) with a destination; creating one also creates its destination connection. Changing `group_id` or `type` replaces it. Import an activation by ID, or by `<group_id>:<destination_id>` for a destination previously managed with `census_destination`; the data source supports the same two lookups.
- **Source group ID**: Added `group_id` to `census_source`.
- **Source region, notification emails and bring your own bucket**: Added `region`, `notification_emails` and `storage_backend` to `census_source`.
- **Dataset group ID**: Added `group_id` to `census_dataset` (resource and data source), the group ID of the source connection the dataset's query runs against. On the resource it replaces `source_id` as the way to choose the source.

### Changed
- **`census_destination` and `census_workspace` are frozen** (resources and data sources): creating one now fails; read, update and delete make no API calls, so removing one no longer touches Fivetran Activations; the data sources return only their `id`, with a warning. Use `census_activation` in place of `census_destination`; workspaces are no longer needed.
- **`census_source` uses the v2 API**: Sources no longer need a workspace, and are imported by source ID alone (`terraform import census_source.warehouse 67890`).
- **`census_source` state is upgraded automatically**: once upgraded, it can't be used with v0.2.x of the provider.
- **`census_dataset` uses the v2 API**: Datasets no longer need a workspace, and are imported by dataset ID alone (`terraform import census_dataset.active_users 67890`).

### Removed
- **`workspace_id` on `census_source` and `census_dataset`** (resource and data source): sources and datasets no longer belong to a workspace. Remove the argument from your configuration, and any references to `census_source.<name>.workspace_id` or `census_dataset.<name>.workspace_id`; Terraform reports `Unsupported argument` until you do. Existing state needs no migration.
- **`source_id` on `census_dataset`** (resource and data source): replace `source_id = census_source.<name>.id` with `group_id = census_source.<name>.group_id`. Existing datasets are not replaced.

### Deprecated
- `census_destination` and `census_workspace` (resources and data sources).
- `sync_behavior_family` on `census_sync`: Fivetran Activations ignores it.


## [0.2.21] - 2026-10-26

### Added
- **User-Agent string**: Added Terraform version and provider version to the User-Agent string.


## [0.2.20] - 2026-10-26

### Security
- **Build with Go 1.26.10**: Raised the Go version from 1.25 to 1.26.10, which removes trust in the compromised eMudhra (emSign) intermediate CAs from the standard library's certificate verification (CVE-2026-111943). Go 1.25 gets no fix, so released provider binaries built with it still trust those certificates.

### Fixed
- **Empty API response handling**: `census_destination`, `census_source`, `census_dataset`, `census_sync`, and `census_workspace` now treat a successful (`200`) API response with no data as a hard error instead of silently proceeding with zero-value data. Previously, a read in this situation could leave Terraform state populated with incorrect blank values without any warning, and a create in this situation could report success while leaving the resource's ID unset, risking a duplicate resource being created on the next `apply`.
- **Removed unconditional debug output for `census_sync`**: Creating or updating a sync no longer writes request/response details to predictable files under `/tmp` (`/tmp/census_sync_debug.log`, `/tmp/census_sync_update_<id>_debug.log`) or prints them unconditionally to stdout. Debug details, including request bodies, are now only emitted through Terraform's structured logging when `TF_LOG=debug` (or more verbose) is set.

### Deprecated
- The following unsupported attributes are now deprecated and will be removed in a future version:
  - `census_source` and `census_destination` (resources and data sources): `status`, `test_status`, `last_tested`, and `updated_at`.
  - `census_sync` (resource and data source): `last_run_at`, `next_run_at`, and `last_run_id`.
  - `census_sync` data source: `field_mapping`.


## [0.2.19] - 2026-09-02

### Added
- **Support for Source Column Order Field Order**: Accept `"source_column_order"` as valid `field_order` value.


## [0.2.18] - 2026-09-01

### Changed
- **Remove region references in documentation**: As of August 2026, terraform users do not need to specify the region to use (us, eu, or the documented but never supported au). The provider still accepts region as input for now, but removing all documentation referencing region or needing to set it.

## [0.2.17] - 2026-07-29

### Added
- **Write-only source credentials**: Added a write-only `connection_config_wo` argument to `census_source` so secret payloads can be configured without persisting them in Terraform state or plan files. It takes a `jsonencode`-d object of secret credential key/value pairs (e.g. `password`, Snowflake `private_key_pkcs8` / `private_key_passphrase`, BigQuery `service_account_key`), and each key is merged into `connection_config` on create and update (taking precedence over the same key in `connection_config`). A companion `connection_config_wo_version` argument acts as the update trigger: because Terraform never stores write-only values it cannot detect when they change, so bumping this integer signals the provider to re-apply the current write-only values. Write-only arguments require Terraform 1.11+. The feature is fully backwards compatible—existing configurations that keep secrets in `connection_config` continue to work unchanged.

### Changed
- Upgraded `github.com/hashicorp/terraform-plugin-sdk/v2` to `v2.36.1` to gain write-only argument support.

## [0.2.16] - 2026-07-15

### Changed
- Test-only maintenance: updated the remaining acceptance test source names to use underscores so they match Fivetran's group-name coercion. No functional provider changes.

## [0.2.15] - 2026-07-15

### Fixed
- **Sync operation updates**: Fixed `census_sync` updates not sending the `operation` field to the Census API, so changes to a sync's `operation` on an existing resource were silently ignored. The update request now includes `operation`.
- Hardened acceptance tests against Fivetran source-name coercion (spaces coerced to underscores) by randomizing and normalizing test source names to avoid group-name collisions.

## [0.2.14] - 2026-05-04

### Added
- **Configurable Warehouse Writeback**: Added a `warehouse_writeback_retention_in_days` argument to `census_source`. Setting this enables Warehouse Writeback on the source and configures the sync log retention period in days. Supported on the advanced sync engine and on source types that support sync logs (Snowflake, BigQuery, Databricks, Redshift). The retention period can be updated in place; the Census API does not currently expose a way to disable Warehouse Writeback once enabled. The argument is `Optional + Computed` so existing sources with Warehouse Writeback enabled outside Terraform do not show drift when the argument is omitted from configuration.

## [0.2.13] - 2026-04-21

### Added
- **Configurable Source Sync Engine**: Added a `sync_engine` argument to `census_source`, allowing Terraform users to request either engine explicitly for supported source types such as Snowflake Warehouse Writeback. New sources default to `advanced` to match the Census UI. Existing managed sources preserve their current engine when `sync_engine` is omitted from configuration, so upgrading the provider does not plan source replacement.

### Fixed
- **Resource Read Error Handling**: Fixed `census_destination`, `census_source`, `census_dataset`, and `census_sync` read paths to preserve API read errors instead of silently clearing Terraform state. A shadowed `err` variable in the workspace-token lookup block caused `504` and timeout-style read failures to fall through to the `nil` resource branch, which could make Terraform treat an existing resource as missing and attempt to recreate it. The provider now correctly hard-fails on read errors while still clearing state for confirmed `404` responses.

## [0.2.11] - 2026-03-06

### Changed
- **Workspace Token Caching**: Workspace API keys are now cached in-memory for the duration of a Terraform run, eliminating redundant API calls to fetch the same workspace token before every resource operation. This significantly reduces API overhead when managing multiple resources in the same workspace.

## [0.2.10] - 2026-01-30

### Added
- **Dataset Metadata Refresh**: Added `wait_for_metadata_refresh` attribute to `census_dataset` resource. When set to `true`, the provider waits for column metadata to be fetched before returning. This is useful when sync creation timeouts due to long dataset query times. 

### Fixed
- **Compound Key Mapping Drift**: Fixed drift detection for syncs to destinations that use Census-managed compound keys (e.g., Google Ads Click Conversions). For certain destinations, Census automatically generates a `compound_key` type mapping for the primary identifier, which users cannot create or modify. The provider now:
  - Automatically filters out Census-managed `compound_key` mappings during sync reads
  - Prevents spurious drift warnings about unexpected mappings (e.g., `click_conversion._census_tracking_id`)
  - Users only need to define their own field mappings - Census-managed compound keys are handled transparently
  - Added comprehensive test coverage for compound key filtering logic
  - Added documentation example demonstrating Google Ads sync configuration with compound keys

## [0.2.9] - 2026-01-06

### Fixed
- **Alert Management**: Fixed alert lifecycle management to follow Terraform best practices. Previously, the provider would omit the `alert_attributes` field when no alerts were configured, causing the Census API to add default alerts on create and preserve existing alerts on update. The provider now always sends `alert_attributes` (as an empty array when no alerts are configured), ensuring:
  - Syncs created without alerts have no alerts (no default alerts added)
  - All alerts can be deleted from a sync by removing all `alert` blocks and applying
  - Terraform state matches user configuration with no unexpected drift
- **Field Mapping Order Drift**: Fixed spurious diffs in `field_mapping` blocks caused by non-deterministic ordering from the Census API. The Census API now exposes a `position` field that represents the canonical order of mappings (set based on the order they appear in API requests). The provider sorts mappings by position before comparing to Terraform state, ensuring:
  - Mappings are always returned in their canonical order
  - Works correctly regardless of `field_order` setting ("mapping_order" or "alphabetical_column_name")
  - Real changes to mapping order are properly detected
  - No spurious diffs when nothing has changed
  - Requires Census API v0.2.9+ for position field support

## [0.2.8] - 2025-12-30

### Fixed
- **Cron Schedule Drift**: Fixed redundant diffs for syncs using cron expressions. When a sync is created with `frequency = "expression"` and a `cron_expression`, Census API returns computed `day`, `hour`, and `minute` values which caused Terraform to detect configuration drift. The provider now ignores these redundant fields when a cron expression is present.

## [0.2.7] - 2025-12-16

### Added
- **429 Rate Limit Handling**: Automatic retry with exponential backoff for HTTP 429 (Too Many Requests) responses. The provider now intelligently handles rate limiting by:
  - Respecting `Retry-After` header when provided by the Census API (supports both delay-seconds and HTTP-date formats per RFC 7231)
  - Using exponential backoff with jitter when Retry-After is not present (1s → 2s → 4s → 8s → 16s → 32s → 64s → 90s max)
  - Continuing retries for up to 5 minutes (separate from the 1-minute per-request timeout)
  - Only retrying 429 errors (other errors like 5xx, network failures are not retried and fail immediately)
  - Providing debug and warning logs for retry attempts via Terraform's structured logging
  - Gracefully handling context cancellation and deadline exhaustion
### Removed
- **BREAKING**: Removed `type = "hash"` as a valid field mapping type. This option was never implemented in the Census API and had no functional effect (it was treated identically to `type = "direct"`). Any configurations using `type = "hash"` should be changed to `type = "direct"` or simply omit the type field (direct is the default).

### Fixed
- **Documentation**: Fixed extensive drift in resource documentation where examples didn't match actual provider implementation:
  - **sync resource**: Fixed all examples to use correct block syntax instead of `jsonencode()`, changed `name` to `label`, fixed `destination_object` to `destination_attributes` block, fixed `field_mapping` and `alert` from array syntax to multiple blocks
  - **destination resource**: Fixed field references from `credentials` to `connection_config`, updated exported attributes from `connection_status` to `status` and `test_status`
  - **source resource**: Fixed field references from `credentials` to `connection_config`, updated exported attributes from `connection_status` to `status` and `test_status`
  - Added Google Sheets sync example demonstrating mirror operation with auto-mapping

## [0.2.6] - 2025-12-16

### Fixed
- **Sync Schedule Type Mismatch**: Fixed critical bug where `schedule_day` field type mismatch caused "Provider produced inconsistent result after apply" errors when creating syncs with cron-based schedules. The Census API returns `schedule_day` as a string (e.g., "Monday"), but the provider struct expected `*int`, causing JSON unmarshaling to silently fail. Changed `schedule_day` to `*string` to match the API contract.

## [0.2.5] - 2025-12-12

### Changed
- Increased HTTP client timeout from 30 seconds to 8 minutes to better handle high-latency scenarios, particularly for creating syncs, which can take a few minutes. This prevents premature client-side timeouts while Census API operations are still processing, reducing state drift and improving reliability when creating large numbers of resources.

## [0.2.4] - 2025-12-03

### Fixed
- **Sync Update API Format**: Fixed sync updates to use OpenAPI-compliant `mappings` field ([]MappingAttributes) instead of `field_mappings` ([]FieldMapping). This ensures sync updates are properly formatted for the Census API.
- **Liquid Template Mapping Format**: Fixed liquid_template mappings to send the template string directly to the API (`"{{ template }}"`) instead of incorrectly wrapping it in a hash (`{"liquid_template": "{{ template }}"}`). This resolves errors when creating or updating syncs with liquid template mappings.
- **Alert ID Preservation**: Fixed alert updates to preserve existing alert IDs, preventing API errors during sync updates.

### Added
- Comprehensive unit tests for mapping format conversions (9 new test cases)
- Debug logging to help diagnose sync update issues
- Export conversion functions (ConvertFieldMappingsToMappingAttributes, ConvertMappingAttributesToFieldMappings) for testability

## [0.2.3] - 2025-12-02

### Fixed
- Fix ghost alert entries appearing when removing alerts from syncs. This was caused by a Terraform SDK bug with TypeSet that creates zero-value entries during removal operations (N→N-1 or N→0). The fix migrates alert storage from TypeSet to TypeList, addressing the root cause. State is automatically compatible between versions - no manual migration needed.

## [0.2.2] - 2025-12-01

### Fixed
- Fix Snowflake source validation to support keypair authentication. The provider now correctly handles `show.unless` conditions in field metadata, allowing sources to be created with `use_keypair=true` without requiring a password field.

## [0.2.1] - 2025-11-25

### Fixed
- Remove client-side validation for primary identifiers in sync resources. The Census API now handles this validation, fixing issues with certain destination types like Google Sheets that don't require explicit primary identifier mappings. ([#1](https://github.com/sutrolabs/terraform-provider-census/issues/1))
- Fix sync `paused` attribute not updating correctly when changing from `true` to `false`. Removed `omitempty` JSON tag from boolean field to ensure the value is always sent to the API.

## [0.2.0] - 2025-10-23 - Initial Public Release

This is the first official release of the Census Terraform Provider on the [Terraform Registry](https://registry.terraform.io/providers/sutrolabs/census/latest).

### Provider Features

Complete Census data pipeline management from sources to syncs with infrastructure-as-code.

#### Resources

- **`census_workspace`** - Manage Census workspaces
  - Notification emails configuration
  - API key retrieval on creation
  - Full CRUD operations with import support

- **`census_source`** - Data warehouse connections
  - Support for all Census-supported databases (Snowflake, BigQuery, Postgres, Redshift, etc.)
  - Connection credential management with validation
  - Auto table refresh functionality

- **`census_destination`** - Business tool integrations
  - Support for all Census-supported destinations (Salesforce, HubSpot, etc.)
  - Dynamic connector type validation via Census API
  - Connection testing and credential management

- **`census_dataset`** - SQL datasets for data transformation
  - Multi-line SQL query support with heredoc syntax
  - Column schema discovery (computed fields)
  - Source connection reference and validation

- **`census_sync`** - Data syncs between sources and destinations
  - Field mapping configuration (direct, hash, constant operations)
  - Sync scheduling (hourly, daily, weekly, manual modes)
  - Sync mode support (upsert, append, mirror)
  - Support for all source types (table, dataset, model, topic, segment, cohort)

#### Data Sources

All resources have corresponding data sources for read-only operations: `census_workspace`, `census_source`, `census_destination`, `census_dataset`, `census_sync`

#### Authentication & Configuration

- **PAT-only authentication** with dynamic workspace token retrieval
- **Multi-region support**: US, EU, and AU regions with automatic endpoint configuration
- **Environment variable support**: `CENSUS_PERSONAL_ACCESS_TOKEN`, `CENSUS_REGION`, `CENSUS_BASE_URL`
- **Staging environment support**: Custom base URL configuration for testing

#### Import Support

- All resources support Terraform import
- Composite import format for workspace-scoped resources: `workspace_id:resource_id`
- Example: `terraform import census_source.example 69962:828`

### Getting Started

Install the provider from the Terraform Registry:

```hcl
terraform {
  required_providers {
    census = {
      source  = "sutrolabs/census"
      version = "~> 0.2.0"
    }
  }
}

provider "census" {
  personal_access_token = var.census_personal_token
  region                = "us"  # or "eu", "au"
}
```

For detailed documentation and examples, visit the [Terraform Registry](https://registry.terraform.io/providers/sutrolabs/census/latest/docs).
