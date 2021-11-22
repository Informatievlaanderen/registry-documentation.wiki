# Release TBD

These release notes document all functionality from a technical point of view.
<!--
## Changes

* Feature: `VolledigAdres` in address list is now optional.
* Fix: Updated .NET CORE.
* Docs: status pagina remove unused cache status.
* Docs: change `agentschap Informatie Vlaanderen` to `Digitaal Vlaanderen`
-->
<!--
* Feature: Add /v1/{object}?status={status} endpoints for all objects except `postinfo`.
* Feature: Add "snapshotting" to parcel.
* Docs: rename cache status endpoints on [status page](https://basisregisters.vlaanderen.be/status).
-->

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.22.21](https://github.com/Informatievlaanderen/base-registries/compare/v1.22.20...v1.22.21) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.21.13](https://github.com/Informatievlaanderen/public-api/compare/v4.19.10...v4.21.13) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.16.9](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.16.6...v3.16.9) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.19.11](https://github.com/Informatievlaanderen/postal-registry/compare/v2.19.8...v2.19.11) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.28.2](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.22.9...v2.28.2) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.32.20](https://github.com/Informatievlaanderen/address-registry/compare/v2.32.14...v2.32.20) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.30.14](https://github.com/Informatievlaanderen/building-registry/compare/v2.30.9...v2.30.14) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.26.2](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.25.6...v3.26.2) |
