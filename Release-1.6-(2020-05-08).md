# Release 1.6 (2020-05-08)

These release notes document all functionality from a technical point of view.

Business release information can be found at [the 'Gebouwen- en Adressenregister' product page](https://overheid.vlaanderen.be/producten-diensten/gebouwen-adressenregister).

## [Site](https://github.com/Informatievlaanderen/base-registries) - [1.15.4](https://github.com/Informatievlaanderen/base-registries/releases/tag/v1.15.4)

> https://basisregisters.vlaanderen.be/

Provides the entry point to the wonderful world of the Flanders Base Registries.

## [Public Api](https://github.com/Informatievlaanderen/public-api) - [3.4.1](https://github.com/Informatievlaanderen/public-api/releases/tag/v3.4.1)

> https://docs.basisregisters.vlaanderen.be/<br/>
> https://api.basisregisters.vlaanderen.be/

Provides a common API accross all registries.

### [Municipality](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Municipality)

> https://api.basisregisters.vlaanderen.be/v1/gemeenten/

* `GET <api endpoint>/v1/gemeenten`
* `GET <api endpoint>/v1/gemeenten/{nisCode}`

Detail requests are cached for faster retrieval.

### [PostalCode](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/PostalCode)

> https://api.basisregisters.vlaanderen.be/v1/postinfo/

* `GET <api endpoint>/v1/postinfo`
* `GET <api endpoint>/v1/postinfo/{postCode}`

Detail requests are cached for faster retrieval.

### [StreetName](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/StreetName)

> https://api.basisregisters.vlaanderen.be/v1/straatnamen/

* `GET <api endpoint>/v1/straatnamen`
* `GET <api endpoint>/v1/straatnamen/{straatnaamId}`

Detail requests are cached for faster retrieval.

### [Address](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Address)

> https://api.basisregisters.vlaanderen.be/v1/adressen/

* `GET <api endpoint>/v1/adresmatch`
* `GET <api endpoint>/v1/adressen`
* `GET <api endpoint>/v1/adressen/{adresId}`

Detail requests are cached for faster retrieval.

### [Building](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Building)

> https://api.basisregisters.vlaanderen.be/v1/gebouwen/

* `GET <api endpoint>/v1/gebouwen`
* `GET <api endpoint>/v1/gebouwen/{gebouwId}`

Detail requests are cached for faster retrieval.

### [BuildingUnit](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/BuildingUnit)

> https://api.basisregisters.vlaanderen.be/v1/gebouweenheden/

* `GET <api endpoint>/v1/gebouweenheden`
* `GET <api endpoint>/v1/gebouweenheden/{gebouwEenheidId}`

Detail requests are cached for faster retrieval.

### [Parcel](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Parcel)

> https://api.basisregisters.vlaanderen.be/v1/percelen/

* `GET <api endpoint>/v1/percelen`
* `GET <api endpoint>/v1/percelen/{capaKey}`

Detail requests are cached for faster retrieval.

### [CrabHouseNumber](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/CrabHouseNumber)

> https://api.basisregisters.vlaanderen.be/v1/crabhuisnummers

* `GET <api endpoint>/v1/crabhuisnummers`

Detail requests are cached for faster retrieval.

### [CrabSubaddress](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/CrabSubaddress)

> https://api.basisregisters.vlaanderen.be/v1/crabsubadressen/

* `GET <api endpoint>/v1/crabsubadressen`

Detail requests are cached for faster retrieval.

## [Municipality](https://github.com/Informatievlaanderen/municipality-registry) - [3.6.17](https://github.com/Informatievlaanderen/municipality-registry/releases/tag/v3.6.17)

### [Legacy](https://github.com/Informatievlaanderen/municipality-registry/tree/master/src/MunicipalityRegistry.Api.Legacy)

Provides a list of all municipalities, detail info of each municipality and a BOSA integration point for municipalities.

* `GET legacy-api/v1/gemeenten`
* `GET legacy-api/v1/gemeenten/{nisCode}`
* `GET legacy-api/v1/gemeenten/bosa`

## [PostalCode](https://github.com/Informatievlaanderen/postal-registry) - [2.7.3](https://github.com/Informatievlaanderen/postal-registry/releases/tag/v2.7.3)

### [Legacy](https://github.com/Informatievlaanderen/postal-registry/tree/master/src/PostalRegistry.Api.Legacy)

Provides a list of all postal codes and detail info of each postal code.

* `GET legacy-api/v1/postcodes`
* `GET legacy-api/v1/postcodes/{postalCode}`

## [StreetName](https://github.com/Informatievlaanderen/streetname-registry) - [2.8.7](https://github.com/Informatievlaanderen/streetname-registry/releases/tag/v2.8.7)

### [Legacy](https://github.com/Informatievlaanderen/streetname-registry/tree/master/src/StreetNameRegistry.Api.Legacy)

Provides a list of all street names, detail info of each street name and a BOSA integration point for street names.

* `GET legacy-api/v1/straatnamen`
* `GET legacy-api/v1/straatnamen/{persistentLocalId}`
* `GET legacy-api/v1/straatnamen/bosa`

## [Address](https://github.com/Informatievlaanderen/address-registry) - [2.12.11](https://github.com/Informatievlaanderen/address-registry/releases/tag/v2.12.11)

### [Legacy](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Api.Legacy)

Provides a list of all addresses, detail info of each address, a BOSA integration point for addresses, a way to match addresses to an address identifier, a list of all crab sub-addresses and a list of all crab house numbers.

* `GET legacy-api/v1/adresmatch`
* `GET legacy-api/v1/adressen`
* `GET legacy-api/v1/adressen/{persistentLocalId}`
* `GET legacy-api/v1/adressen/bosa`
* `GET legacy-api/v1/adressen/bosa/adresvoorstellingen`
* `GET legacy-api/v1/crabsubadressen`
* `GET legacy-api/v1/crabhuisnummers`

## [Building](https://github.com/Informatievlaanderen/building-registry) - [2.11.0](https://github.com/Informatievlaanderen/building-registry/releases/tag/v2.11.0)

### [Legacy](https://github.com/Informatievlaanderen/building-registry/tree/master/src/BuildingRegistry.Api.Legacy)

Provides a list of all buildings, a list of all building units, detail info of each building and detail info of each building unit.

* `GET legacy-api/v1/gebouwen`
* `GET legacy-api/v1/gebouwen/{persistentLocalId}`
* `GET legacy-api/v1/gebouweenheden`
* `GET legacy-api/v1/gebouweenheden/{persistentLocalId}`

## [Parcel](https://github.com/Informatievlaanderen/parcel-registry) - [3.10.5](https://github.com/Informatievlaanderen/parcel-registry/releases/tag/v3.10.5)

### [Legacy](https://github.com/Informatievlaanderen/parcel-registry/tree/master/src/ParcelRegistry.Api.Legacy)

Provides a list of all parcels and detail info of each parcel.

* `GET legacy-api/v1/percelen`
* `GET legacy-api/v1/percelen/{capaKey}`
