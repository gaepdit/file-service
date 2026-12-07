# Changelog

## [3.7.0] - 2026-12-07

- Added an overload to `AzureBlobStorage` to explicitly provide the `ClientId` and `ClientSecret` for authentication.

## [3.6.0] - 2026-12-07

- Added support for .NET 11.
- Removed support for .NET 8 & 9.
- (.NET 10 is still supported.)

## [3.5.0] - 2026-10-14

- Updated dependencies.
- **Breaking change:** Removed obsolete methods from v3.4.0.

## [3.4.0] - 2026-07-30

- Renamed `GetFilesAsync` to `ListFilesAsync`. (`GetFilesAsync` is still available as an alias, but it's marked
  "Obsolete" and will be removed in a future version.)

- Marked the `services.AddFileServices(configuration)` overload as "Obsolete". Use `builder.AddFileServices()` instead.

## [3.3.3] - 2026-07-21

- Updated NuGet packages.

## [3.3.2] - 2026-04-15

- Updated NuGet packages.

## [3.3.1] - 2026-01-12

- Enabled setting the Tenant ID when using Azure Blob Storage.

## [3.3.0] - 2026-01-06

- Added support for .NET 10.

## [3.2.1] - 2025-10-22

- Added a new simpler extension method for registering the file service: `builder.AddFileServices()`.

## [3.2.0] - 2025-01-23

- Target .NET 8 and 9.

## [3.1.1] - 2024-03-05

### Fixed

- Updated `GetFilesAsync` in the `FileSystem` implementation so that it doesn't throw an exception if the path doesn't
  exist, making it consistent with the other implementations.

## [3.1.0] - 2024-01-25

### Changed

- Added `ConfigureAwait(false)` call to awaited tasks.

## [3.0.0] - 2024-01-25

### Added

- Added a method to list files in a specified path.

### Changed

- **Breaking change** This release changes how paths are built when using Azure Blob Storage in order to avoid platform
  inconsistencies. It's possible this could result in `FileExistsAsync` and `GetFilesAsync` failing for existing files.
  Thorough testing is recommended when updating.

## [2.1.0] - 2024-01-16

### Added

- Added an extension method for registering and configuring file services.

## [2.0.0] - 2024-01-02

- Upgraded to .NET 8.0.

## [1.0.0] - 2023-10-25

_Initial release._

[1.0.0]: https://github.com/gaepdit/app-library/releases/tag/fs%2Fv1.0.0
[2.0.0]: https://github.com/gaepdit/app-library/releases/tag/fs%2Fv2.0.0
[2.1.0]: https://github.com/gaepdit/app-library/releases/tag/f%2Fv2.1.0
[3.0.0]: https://github.com/gaepdit/file-service/releases/tag/v3.0.0
[3.1.0]: https://github.com/gaepdit/file-service/releases/tag/v3.1.0
[3.1.1]: https://github.com/gaepdit/file-service/releases/tag/v3.1.1
[3.2.0]: https://github.com/gaepdit/file-service/releases/tag/v3.2.0
[3.2.1]: https://github.com/gaepdit/file-service/releases/tag/v3.2.1
[3.3.0]: https://github.com/gaepdit/file-service/releases/tag/v3.3.0
[3.3.1]: https://github.com/gaepdit/file-service/releases/tag/v3.3.1
[3.3.2]: https://github.com/gaepdit/file-service/releases/tag/v3.3.2
[3.3.3]: https://github.com/gaepdit/file-service/releases/tag/v3.3.3
[3.4.0]: https://github.com/gaepdit/file-service/releases/tag/v3.4.0
[3.5.0]: https://github.com/gaepdit/file-service/releases/tag/v3.5.0
[3.6.0]: https://github.com/gaepdit/file-service/releases/tag/v3.6.0
[3.7.0]: https://github.com/gaepdit/file-service/releases/tag/v3.7.0
