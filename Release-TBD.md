# Release TBD

These release notes document all functionality from a technical point of view.

## Changes

* Feat: Provide generated C# API client at https://docs.basisregisters.vlaanderen.be/clients/csharp/v1
* Fix: Fixed OpenAPI definition for List responses.
* Chore: Redirect https://docs.beta.basisregisters.vlaanderen.be in preparation of phasing out.
* Chore: Upgrade to .NET Core 3.1.8

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.1.2](https://github.com/Informatievlaanderen/public-api/compare/v4.1.0...v4.1.2) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.8.6](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.8.1...v3.8.6) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.9.7](https://github.com/Informatievlaanderen/postal-registry/compare/v2.9.2...v2.9.7) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.10.6](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.10.1...v2.10.6) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.18.5](https://github.com/Informatievlaanderen/address-registry/compare/v2.17.1...v2.18.5) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.18.10](https://github.com/Informatievlaanderen/building-registry/compare/v2.18.1...v2.18.10) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.11.7](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.11.1...v3.11.7) |
| [Organisation](https://github.com/Informatievlaanderen/organisation-registry) | [1.55.0](https://github.com/Informatievlaanderen/organisation-registry/compare/v1.44.4...v1.55.0) |
