# Release 2024-01-??

These release notes document all functionality from a technical point of view.

## Changes

* Feature(address): loosen the regex for boxnumbers.
* Feature(address): add abbreviations to addressmatch.
* Feature(streetname): add rename streetname.
* Fix(address): preparing data for fixing the HouseNumber underscore label in WMS.
* Perf(address): small performance improvements for addressmatch.
* Perf: all endpoints where `offset` can be used will be limited to 1000000 offset.

## Advice

* Anonymous requests are now limited. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to not share anonymous usage.
* `/v1/` endpoints will be removed in march 2024.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [2.14.3](https://github.com/Informatievlaanderen/base-registries/compare/v2.14.3...v2.14.3) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [5.93.1](https://github.com/Informatievlaanderen/public-api/compare/v5.92.1...v5.93.1) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [4.5.6](https://github.com/Informatievlaanderen/municipality-registry/compare/v4.5.6...v4.5.6) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [3.10.2](https://github.com/Informatievlaanderen/postal-registry/compare/v3.10.2...v3.10.2) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [3.36.1](https://github.com/Informatievlaanderen/streetname-registry/compare/v3.34.0...v3.36.1) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [3.106.2](https://github.com/Informatievlaanderen/address-registry/compare/v3.104.0...v3.106.2) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [3.97.1](https://github.com/Informatievlaanderen/building-registry/compare/v3.97.0...v3.97.1) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [4.33.1](https://github.com/Informatievlaanderen/parcel-registry/compare/v4.32.4...v4.33.1) |
