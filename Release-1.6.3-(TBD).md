# Release 1.6.3 (TBD)

These release notes document all functionality from a technical point of view.

## Changes

* Feature: Add `/v1/gebouwen/{objectId}/referenties` endpoint.
* Feature: Add `/v1/crabgebouwen` endpoint.
* Fix: Optimise address list queries to increase performance.
* Chore: Rename `master` branches to `main`.
* Chore: Upgrade to .NET Core 3.1.5

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [3.9.0](https://github.com/Informatievlaanderen/public-api/compare/v3.7.5...v3.9.0) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.15.3](https://github.com/Informatievlaanderen/address-registry/compare/v2.15.2...v2.15.3) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.16.1](https://github.com/Informatievlaanderen/building-registry/compare/v2.14.4...v2.16.1) |
