# Release 1.6.1 (TBD)

These release notes document all functionality from a technical point of view.

## Changes

* Feature: Allow all CORS origins to use the API.
* Fix: Correctly redirect urls for `/api` with querystring parameters.
* Fix: Redirect `OPTIONS` verb as well.
* Fix: Correctly redirect uppercase urls to `https://`.
* Fix: Adresmatch on municipality name according to primary language of the municipality.
* Chore: Upgrade to .NET Core 3.1.4

## [Site](https://github.com/Informatievlaanderen/base-registries) - [1.16.1](https://github.com/Informatievlaanderen/base-registries/releases/tag/v1.16.1)

> https://basisregisters.vlaanderen.be/

Provides the entry point to the wonderful world of the Flanders Base Registries.

## [Public Api](https://github.com/Informatievlaanderen/public-api) - [3.5.1](https://github.com/Informatievlaanderen/public-api/releases/tag/v3.5.1)

> https://docs.basisregisters.vlaanderen.be/<br/>
> https://api.basisregisters.vlaanderen.be/

Provides a common API accross all registries.

## [Address](https://github.com/Informatievlaanderen/address-registry) - [2.12.12](https://github.com/Informatievlaanderen/address-registry/releases/tag/v2.12.12)

### [Legacy](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Api.Legacy)

Provides a list of all addresses, detail info of each address, a BOSA integration point for addresses, a way to match addresses to an address identifier, a list of all crab sub-addresses and a list of all crab house numbers.
