# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Feat: Building WFS is now available at [wfs.basisregisters.vlaanderen.be/gebouwen?request=GetCapabilities&service=wfs&version=2.0.0](https://wfs.basisregisters.vlaanderen.be/gebouwen?request=GetCapabilities&service=wfs&version=2.0.0)
* Feat: API Keys are now active, an explanation has been added to [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/docs/api-documentation.html#section/Technische-Info/Toegang-tot-de-API)
* Feat: The status of the synchronization process between CRAB and Base Registries is now available at [/v1/status/import](https://api.basisregisters.vlaanderen.be/v1/status/import)
* Chore: All endpoints are monitored in preparation for a status page

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.3.1](https://github.com/Informatievlaanderen/public-api/compare/v4.2.1...v4.3.1) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.10.0](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.9.0...v3.10.0) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.10.1](https://github.com/Informatievlaanderen/postal-registry/compare/v2.9.8...v2.10.1) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.12.1](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.11.0...v2.12.1) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.19.2](https://github.com/Informatievlaanderen/address-registry/compare/v2.19.0...v2.19.2) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.20.0](https://github.com/Informatievlaanderen/building-registry/compare/v2.19.0...v2.20.0) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.12.1](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.12.0...v3.12.1) |
