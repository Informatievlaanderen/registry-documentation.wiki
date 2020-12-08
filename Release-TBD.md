# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

<!-- * Fix: Reattached parcel addresses show up again.
* Fix: Support recovered parcels.
* Fix: Homonym addition in English and German is now correct in feeds.
* Fix: XML response examples are no longer double encoded.
* Fix: XML root element in feeds correctly matches the event name. -->

## Advice

* Anonymous requests will be limited in the future. [Request an API key](https://dynamicforms.crmiv.vlaanderen.be/DynamicForms/APIKey-aanvraag) to be future-proof.
* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.6.5](https://github.com/Informatievlaanderen/public-api/compare/v4.5.3...v4.6.5) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.11.5](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.11.4...v3.11.5) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.13.5](https://github.com/Informatievlaanderen/postal-registry/compare/v2.13.4...v2.13.5) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.23.10](https://github.com/Informatievlaanderen/address-registry/compare/v2.23.8...v2.23.10) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.23.7](https://github.com/Informatievlaanderen/building-registry/compare/v2.23.5...v2.23.7) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.17.3](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.17.1...v3.17.3) |
| [Organisation](https://github.com/Informatievlaanderen/organisation-registry) | [1.60.2](https://github.com/Informatievlaanderen/organisation-registry/compare/v1.57.2...v1.60.2) |

<!-- | [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.15.4](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.15.0...v2.15.4) | -->
