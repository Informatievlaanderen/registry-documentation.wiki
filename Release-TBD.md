# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Feature: `VolledigAdres` in address list is now optional.
* Docs: status pagina remove unused cache status.
* Docs: change `agentschap Informatie Vlaanderen` to `Digitaal Vlaanderen`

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
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.22.20](https://github.com/Informatievlaanderen/base-registries/compare/v1.22.16...v1.22.20) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.16.4](https://github.com/Informatievlaanderen/public-api/compare/v4.15.4...v4.16.4) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.15.2](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.14.1...v3.15.2) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.18.1](https://github.com/Informatievlaanderen/postal-registry/compare/v2.17.1...v2.18.1) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.21.0](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.19.0...v2.21.0) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.31.3](https://github.com/Informatievlaanderen/address-registry/compare/v2.29.0...v2.31.3) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.29.0](https://github.com/Informatievlaanderen/building-registry/compare/v2.28.3...v2.29.0) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.24.0](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.21.0...v3.24.0) |
