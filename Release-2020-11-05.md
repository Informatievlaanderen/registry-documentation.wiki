# Release 2020-11-05

These release notes document all functionality from a technical point of view.

## Changes

* Feature: Add `postInfoStatus` to `/v1/postinfo`.
* Feature: Add `straatnaamStatus` to `/v1/straatnamen`.
* Feature: Add `adresStatus` to `/v1/adressen`.
* Feature: Add `perceelStatus` to `/v1/percelen`.
* Fix: All buildings in [wfs.basisregisters.vlaanderen.be/gebouwen?request=GetCapabilities&service=wfs&version=2.0.0](https://wfs.basisregisters.vlaanderen.be/gebouwen?request=GetCapabilities&service=wfs&version=2.0.0) now have a valid geometry.
* Fix: Statuspage at [/v1/status/import](https://api.basisregisters.vlaanderen.be/v1/status/import) does not cache results anymore.

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.5.0](https://github.com/Informatievlaanderen/public-api/compare/v4.3.1...v4.5.0) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.11.0](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.10.0...v3.11.0) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.13.0](https://github.com/Informatievlaanderen/postal-registry/compare/v2.10.1...v2.13.0) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.15.0](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.12.1...v2.15.0) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.23.0](https://github.com/Informatievlaanderen/address-registry/compare/v2.19.2...v2.23.0) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.23.0](https://github.com/Informatievlaanderen/building-registry/compare/v2.20.0...v2.23.0) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.16.0](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.12.1...v3.16.0) |
| [Organisation](https://github.com/Informatievlaanderen/organisation-registry) | [1.57.2](https://github.com/Informatievlaanderen/organisation-registry/compare/v1.56.0...v1.57.2) |
