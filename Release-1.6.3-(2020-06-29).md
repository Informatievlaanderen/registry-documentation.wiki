# Release 1.6.3 (2020-06-29)

These release notes document all functionality from a technical point of view.

## Changes

* Feature: Add `/v1/gebouwen/{objectId}/referenties` endpoint.
* Feature: Add `/v1/crabgebouwen` endpoint.
* Fix: Optimise address list queries to increase performance.
* Fix: Errors now always contain an instance url for the specific error.
* Chore: Rename `master` branches to `main`.
* Chore: Upgrade to .NET Core 3.1.5

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [3.10.6](https://github.com/Informatievlaanderen/public-api/compare/v3.7.5...v3.10.6) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.6.26](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.6.23...v3.6.26) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.7.10](https://github.com/Informatievlaanderen/postal-registry/compare/v2.7.7...v2.7.10) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.8.14](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.8.11...v2.8.14) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.15.7](https://github.com/Informatievlaanderen/address-registry/compare/v2.15.2...v2.15.7) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.16.10](https://github.com/Informatievlaanderen/building-registry/compare/v2.14.4...v2.16.10) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.10.13](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.10.10...v3.10.13) |
