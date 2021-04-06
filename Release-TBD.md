# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Docs: Changed names of status elements on [status page](https://basisregisters.vlaanderen.be/status).
* Fix: 

<!-- * Feat: Provide infastructure to translate projection names on the [status page](https://basisregisters.vlaanderen.be/status).
* Fix: Translate some English error messages to Dutch.
* Fix: Prevent extract file from being cached.
* Fix: Generate consistent shape files for extract file.
* Fix: Correct status indication for syndication on the [status page](https://basisregisters.vlaanderen.be/status). -->

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.22.13](https://github.com/Informatievlaanderen/base-registries/compare/v1.22.12...v1.22.13) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.15.4](https://github.com/Informatievlaanderen/public-api/compare/v4.14.2...v4.15.4) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.14.1](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.13.0...v3.14.1) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.17.1](https://github.com/Informatievlaanderen/postal-registry/compare/v2.16.0...v2.17.1) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.19.0](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.18.1...v2.19.0) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.29.0](https://github.com/Informatievlaanderen/address-registry/compare/v2.28.0...v2.29.0) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.28.3](https://github.com/Informatievlaanderen/building-registry/compare/v2.28.0...v2.28.3) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.21.0](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.20.0...v3.21.0) |
