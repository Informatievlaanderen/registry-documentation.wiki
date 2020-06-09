# Release 1.6.2 (TBD)

These release notes document all functionality from a technical point of view.

## Changes

* Feature: Allow all CORS origins to use the API.
* Feature: Support [https://wms.basisregisters.vlaanderen.be/gebouwen](https://wms.basisregisters.vlaanderen.be/gebouwen?request=getcapabilities&service=wms&version=1.3.0) as shorthand URL.
* Fix: Addressmatch on municipality name according to primary language of the municipality.
* Fix: Addressmatch on municipalty with diacritics returns correct result.
* Fix: Addressmatch on postalcode without niscode now returns empty result.
* Fix: API documentation properly displays version.
* Fix: Querystring parameters with prefixes show a clear error to prevent users into thinking their parameters are applied.
* Fix: Correctly redirect urls for `/api` with querystring parameters.
* Fix: Correctly redirect uppercase urls for `/api` to `https://`.
* Fix: Redirect `OPTIONS` verb for `/api` .
* Chore: Upgrade to .NET Core 3.1.4

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.17.4](https://github.com/Informatievlaanderen/base-registries/compare/v1.15.4...v1.17.4) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [3.7.5](https://github.com/Informatievlaanderen/public-api/compare/v3.4.1...v3.7.5) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.6.23](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.6.17...v3.6.23) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.7.7](https://github.com/Informatievlaanderen/postal-registry/compare/v2.7.3...v2.7.7) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.8.11](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.8.7...v2.8.11) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.15.0](https://github.com/Informatievlaanderen/address-registry/compare/v2.12.11...v2.15.0) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.14.2](https://github.com/Informatievlaanderen/building-registry/compare/v2.14.2...v2.14.2) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.10.10](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.10.5...v3.10.10) |
