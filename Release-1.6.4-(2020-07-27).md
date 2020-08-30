# Release 1.6.4 (2020-07-27)

These release notes document all functionality from a technical point of view.

## Changes

* Feat: Add listing of GitHub repositories on the website.
* Fix: Clarify some API documentation.
* Fix: `Volgende` link now applies all querystring parameters.
* Fix: AddressMatch will now correctly return results for housenumbers ending in `E`.
* Fix: AddressMatch will now correctly interpret housenumber ranges. (e.g.: `10-20` will also match numbers in between)
* Fix: AddressMatch will now also match `10` when you search for `10A`, with a lower score.
* Fix: AddressMatch will now also match `10A` when you search for `10`, with a lower score.
* Fix: AddressMatch will now also match addresses without a boxnumber when there is no exact match, with a lower score.
* Fix: AddressMatch will now give a validation error when you try to match a NisCode longer than 5.
* Fix: AddressMatch will now give a validation error when you try to match a PostalCode longer than 4.
* Fix: AddressMatch will now give a validation error when you try to match a BoxNumber longer than 40.
* Fix: AddressMatch will not give a warning anymore for merged municipalties. (e.g.: `Aalter` and NisCode `44084`)
* Fix: AddressMatch will now match on all variations of municipality names in municipalities with language facilities.
* Fix: AddressMatch will now match on all variations of street names in municipalities with language facilities.
* Fix: AddressMatch will now sort scores from best to worst.
* Fix: AddressMatch will now sort on the full address when there are equal scores.
* Fix: AddressMatch will now use natural sorting on numbers when possible.
* Fix: AddressMatch will now score matches with bisnumbers more accurately.
* Chore: Upgrade to .NET Core 3.1.6

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Site](https://github.com/Informatievlaanderen/base-registries) | [1.18.0](https://github.com/Informatievlaanderen/base-registries/compare/v1.17.4...v1.18.0) |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.1.0](https://github.com/Informatievlaanderen/public-api/compare/v3.10.6...v4.1.0) |
| [Municipality](https://github.com/Informatievlaanderen/municipality-registry) | [3.8.1](https://github.com/Informatievlaanderen/municipality-registry/compare/v3.6.26...v3.8.1) |
| [PostalCode](https://github.com/Informatievlaanderen/postal-registry) | [2.9.2](https://github.com/Informatievlaanderen/postal-registry/compare/v2.7.10...v2.9.2) |
| [StreetName](https://github.com/Informatievlaanderen/streetname-registry) | [2.10.1](https://github.com/Informatievlaanderen/streetname-registry/compare/v2.8.14...v2.10.1) |
| [Address](https://github.com/Informatievlaanderen/address-registry) | [2.17.1](https://github.com/Informatievlaanderen/address-registry/compare/v2.15.7...v2.17.1) |
| [Building](https://github.com/Informatievlaanderen/building-registry) | [2.18.1](https://github.com/Informatievlaanderen/building-registry/compare/v2.16.10...v2.18.1) |
| [Parcel](https://github.com/Informatievlaanderen/parcel-registry) | [3.11.1](https://github.com/Informatievlaanderen/parcel-registry/compare/v3.10.13...v3.11.1) |
