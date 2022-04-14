# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Feature: all registries have been upgraded to .NET 6.
* Feature: Address now has an WMS/WFS.
* Fix: resolved an issue in the OpenApi specification for the examples of the `v2` endpoints.

* Docs: 

<!--
* Feature: Add /v1/{object}?status={status} endpoints for all objects except `postinfo`.
* Feature: Add "snapshotting" to parcel.
* Docs: rename cache status endpoints on [status page](https://basisregisters.vlaanderen.be/status).
-->

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.22.21](https://github.com/Informatievlaanderen/base-registries/compare/v1.22.21...v1.22.21) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [5.1.2](https://github.com/Informatievlaanderen/public-api/compare/v4.30.4...v5.1.2) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [4.0.1](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.19.5...v4.0.1) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [3.0.1](https://github.com/Informatievlaanderen/postal-registry/compare/v2.21.7...v3.0.1) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [3.0.3](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.32.12...v3.0.3) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [3.2.2](https://github.com/Informatievlaanderen/address-registry/compare/v2.34.6...v3.2.2) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [3.0.1](https://github.com/Informatievlaanderen/building-registry/compare/v2.33.3...v3.0.1) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [4.0.2](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.28.4...v4.0.2) |
