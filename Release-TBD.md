# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Feature: The first v2 endpoints of our API have been released. These contain the OSLO endpoints for `municipality`, `postinfo`, `streetname`, `address`, `building`, `buildingunit` and `parcel.
* Docs: various clean up of documentation + added v2 endpoints.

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
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.30.4](https://github.com/Informatievlaanderen/public-api/compare/v4.21.13...v4.30.4) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.19.5](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.16.9...v3.19.5) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.21.7](https://github.com/Informatievlaanderen/postal-registry/compare/v2.19.11...v2.21.7) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.32.12](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.28.2...v2.32.12) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.34.6](https://github.com/Informatievlaanderen/address-registry/compare/v2.32.20...v2.34.6) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.33.3](https://github.com/Informatievlaanderen/building-registry/compare/v2.30.14...v2.33.3) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.28.4](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.26.2...v3.28.4) |
