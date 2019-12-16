# Release 1.6 (Date TBD)

## [Site](https://github.com/Informatievlaanderen/base-registries) - [1.14.2](https://github.com/Informatievlaanderen/base-registries/releases/tag/v1.14.2)

> https://basisregisters.vlaanderen.be/

Provides the entry point to the wonderful world of the Base Registries.

## [Public Api](https://github.com/Informatievlaanderen/public-api) - [2.41.0](https://github.com/Informatievlaanderen/public-api/releases/tag/v2.41.0)

> https://docs.basisregisters.vlaanderen.be/<br/>
> https://api.basisregisters.vlaanderen.be/

Provides a common API accross all registries.

### [Municipality](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Municipality)

> https://api.basisregisters.vlaanderen.be/v1/gemeenten/

* `GET api/v1/gemeenten`
* `GET api/v1/gemeenten.{format}` (either `.xml` or `.json`)
* `GET api/v1/gemeenten/{nisCode}`
* `GET api/v1/gemeenten/{nisCode}.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [PostalCode](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/PostalCode)

> https://api.basisregisters.vlaanderen.be/v1/postinfo/

* `GET api/v1/postinfo`
* `GET api/v1/postinfo.{format}` (either `.xml` or `.json`)
* `GET api/v1/postinfo/{postCode}`
* `GET api/v1/postinfo/{postCode}.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [StreetName](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/StreetName)

> https://api.basisregisters.vlaanderen.be/v1/straatnamen/

* `GET api/v1/straatnamen`
* `GET api/v1/straatnamen.{format}` (either `.xml` or `.json`)
* `GET api/v1/straatnamen/{straatnaamId}`
* `GET api/v1/straatnamen/{straatnaamId}.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [Address](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Address)

> https://api.basisregisters.vlaanderen.be/v1/adressen/

* `GET api/v1/adresmatch`
* `GET api/v1/adresmatch.{format}` (either `.xml` or `.json`)
* `GET api/v1/adressen`
* `GET api/v1/adressen.{format}` (either `.xml` or `.json`)
* `GET api/v1/adressen/{adresId}`
* `GET api/v1/adressen/{adresId}.{format}` (either `.xml` or `.json`)
* `GET api/v1/crabhuisnummers`
* `GET api/v1/crabhuisnummers.{format}` (either `.xml` or `.json`)
* `GET api/v1/crabsubadressen`
* `GET api/v1/crabsubadressen.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [Parcel](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Parcel)

* `GET api/v1/percelen`
* `GET api/v1/percelen.{format}` (either `.xml` or `.json`)
* `GET api/v1/percelen/{capaKey}`
* `GET api/v1/percelen/{capaKey}.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [PublicService](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/PublicService)

> https://api.basisregisters.vlaanderen.be/v1/dienstverleningen/

* `GET api/v1/dienstverleningen`
* `GET api/v1/dienstverleningen.{format}` (either `.xml` or `.json`)
* `GET api/v1/dienstverleningen/{dvrCode}`
* `GET api/v1/dienstverleningen/{dvrCode}.{format}` (either `.xml` or `.json`)

Detail XML and JSON requests are cached for faster retrieval.

### [Sync](https://github.com/Informatievlaanderen/public-api/tree/master/src/Public.Api/Feeds)

* `GET api/v1/feeds/gemeenten`
* `GET api/v1/feeds/gemeenten.{format}` (either `.atom` or `.xml`)
* `GET api/v1/feeds/postinfo`
* `GET api/v1/feeds/postinfo.{format}` (either `.atom` or `.xml`)
* `GET api/v1/feeds/straatnamen`
* `GET api/v1/feeds/straatnamen.{format}` (either `.atom` or `.xml`)
* `GET api/v1/feeds/adressen`
* `GET api/v1/feeds/adressen.{format}` (either `.atom` or `.xml`)
* `GET api/v1/feeds/percelen`
* `GET api/v1/feeds/percelen.{format}` (either `.atom` or `.xml`)

### To Be Included

* Combine all Extract functionality into one, stored on S3.

## [Municipality](https://github.com/Informatievlaanderen/municipality-registry) - [2.15.8](https://github.com/Informatievlaanderen/municipality-registry/releases/tag/v2.15.8)

### [Import](https://github.com/Informatievlaanderen/municipality-registry/tree/master/src/MunicipalityRegistry.Api.CrabImport)

Allows for importing CRAB items into MunicipalityRegistry.

* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/municipality-registry/tree/master/src/MunicipalityRegistry.Api.Extract)

Provides a `.zip` file containing an extract of all municipalities in `.dbf` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/municipality-registry/tree/master/src/MunicipalityRegistry.Api.Legacy)

Provides a list of all municipalities, detail info of each municipality, a way to keep synchronized with municipality changes and a BOSA integration point for municipalities.

* `GET legacy-api/v1/gemeenten`
* `GET legacy-api/v1/gemeenten/{nisCode}`
* `GET legacy-api/v1/gemeenten/sync`
* `GET legacy-api/v1/gemeenten/bosa`

### [Caching](https://github.com/Informatievlaanderen/municipality-registry/tree/master/src/MunicipalityRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each municipality to allow for faster detail retrieval.

## [PostalCode](https://github.com/Informatievlaanderen/postal-registry) - [1.14.8](https://github.com/Informatievlaanderen/postal-registry/releases/tag/v1.14.8)

### [Import](https://github.com/Informatievlaanderen/postal-registry/tree/master/src/PostalRegistry.Api.CrabImport)

Allows for importing bpost and CRAB items into PostalRegistry.

* `POST import-api/v1/bpostimport`
* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/postal-registry/tree/master/src/PostalRegistry.Api.Legacy)

Provides a `.zip` file containing an extract of all postal codes in `.dbf` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/postal-registry/tree/master/src/PostalRegistry.Api.Legacy)

Provides a list of all postal codes, detail info of each postal code and a way to keep synchronized with postal code changes.

* `GET legacy-api/v1/postcodes`
* `GET legacy-api/v1/postcodes/{postalCode}`
* `GET legacy-api/v1/postcodes/sync`

### [Caching](https://github.com/Informatievlaanderen/postal-registry/tree/master/src/PostalRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each postal code to allow for faster detail retrieval.

## [StreetName](https://github.com/Informatievlaanderen/streetname-registry) - [1.19.5](https://github.com/Informatievlaanderen/streetname-registry/releases/tag/v1.19.5)

### [Import](https://github.com/Informatievlaanderen/streetname-registry/tree/master/src/StreetNameRegistry.Api.CrabImport)

Allows for importing CRAB items into StreetNameRegistry.

* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/streetname-registry/tree/master/src/StreetNameRegistry.Api.Extract)

Provides a `.zip` file containing an extract of all street names in `.dbf` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/streetname-registry/tree/master/src/StreetNameRegistry.Api.Legacy)

Provides a list of all street names, detail info of each street name, a way to keep synchronized with street name changes and a BOSA integration point for street names.

* `GET legacy-api/v1/straatnamen`
* `GET legacy-api/v1/straatnamen/{persistentLocalId}`
* `GET legacy-api/v1/straatnamen/sync`
* `GET legacy-api/v1/straatnamen/bosa`

### [Caching](https://github.com/Informatievlaanderen/streetname-registry/tree/master/src/StreetNameRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each street name to allow for faster detail retrieval.

<<<<<<< HEAD
## [Address](https://github.com/Informatievlaanderen/address-registry) - [1.17.5](https://github.com/Informatievlaanderen/address-registry/releases/tag/v1.17.5)
=======
## [Address](https://github.com/Informatievlaanderen/address-registry) - [1.18.2](https://github.com/Informatievlaanderen/address-registry/releases/tag/v1.18.2)
>>>>>>> chore: update versions

### [Import](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Api.CrabImport)

Allows for importing CRAB items into AddressRegistry.

* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Api.Extract)

Provides a `.zip` file containing an extract of all addresses in `.dbf`, `.shp` and `.shx` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Api.Legacy)

Provides a list of all addresses, detail info of each address, a way to keep synchronized with address changes, a BOSA integration point for addresses, a way to match addresses to an address identifier, a list of all crab sub-addresses and a list of all crab house numbers.

* `GET legacy-api/v1/adresmatch`
* `GET legacy-api/v1/adressen`
* `GET legacy-api/v1/adressen/{persistentLocalId}`
* `GET legacy-api/v1/adressen/sync`
* `GET legacy-api/v1/adressen/bosa`
* `GET legacy-api/v1/adressen/bosa/adresvoorstellingen`
* `GET legacy-api/v1/crabsubadressen`
* `GET legacy-api/v1/crabhuisnummers`

### [Caching](https://github.com/Informatievlaanderen/address-registry/tree/master/src/AddressRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each address to allow for faster detail retrieval.

<<<<<<< HEAD
## [Building](https://github.com/Informatievlaanderen/building-registry) - [1.14.2](https://github.com/Informatievlaanderen/building-registry/releases/tag/v1.14.2)
=======
## [Building](https://github.com/Informatievlaanderen/building-registry) - [1.14.9](https://github.com/Informatievlaanderen/building-registry/releases/tag/v1.14.9)
>>>>>>> chore: update versions

### [Import](https://github.com/Informatievlaanderen/building-registry/tree/master/src/BuildingRegistry.Api.CrabImport)

Allows for importing CRAB items into BuildingRegistry.

* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/building-registry/tree/master/src/BuildingRegistry.Api.Extract)

Provides a `.zip` file containing an extract of all buildings and building units in `.dbf`, `.shp` and `.shx` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/building-registry/tree/master/src/BuildingRegistry.Api.Legacy)

Provides a list of all buildings, a list of all building units, detail info of each building, detail info of each building unit and a way to keep synchronized with building and building unit changes.

* `GET legacy-api/v1/gebouwen`
* `GET legacy-api/v1/gebouwen/{persistentLocalId}`
* `GET legacy-api/v1/gebouweenheden`
* `GET legacy-api/v1/gebouweenheden/{persistentLocalId}`
* `GET legacy-api/v1/gebouwen/sync`

### [Caching](https://github.com/Informatievlaanderen/building-registry/tree/master/src/BuildingRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each building and building unit to allow for faster detail retrieval.

<<<<<<< HEAD
## [Parcel](https://github.com/Informatievlaanderen/parcel-registry) - [2.3.1](https://github.com/Informatievlaanderen/parcel-registry/releases/tag/v2.3.1)
=======
## [Parcel](https://github.com/Informatievlaanderen/parcel-registry) - [2.3.3](https://github.com/Informatievlaanderen/parcel-registry/releases/tag/v2.3.3)
>>>>>>> chore: update versions

### [Import](https://github.com/Informatievlaanderen/parcel-registry/tree/master/src/ParcelRegistry.Api.CrabImport)

Allows for importing CRAB items into ParcelRegistry.

* `POST import-api/v1/crabimport`

### [Extract](https://github.com/Informatievlaanderen/parcel-registry/tree/master/src/ParcelRegistry.Api.Extract)

Provides a `.zip` file containing an extract of all parcels in `.dbf` format.

* `GET extract-api/v1/extract`

### [Legacy](https://github.com/Informatievlaanderen/parcel-registry/tree/master/src/ParcelRegistry.Api.Legacy)

Provides a list of all parcels, detail info of each parcel and a way to keep synchronized with parcel changes.

* `GET legacy-api/v1/percelen`
* `GET legacy-api/v1/percelen/{capaKey}`
* `GET legacy-api/v1/percelen/sync`

### [Caching](https://github.com/Informatievlaanderen/parcel-registry/tree/master/src/ParcelRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each parcel to allow for faster detail retrieval.

## [PublicService](https://github.com/Informatievlaanderen/publicservice-registry) - [1.12.2](https://github.com/Informatievlaanderen/publicservice-registry/releases/tag/v1.12.2)

### [Backoffice Api](https://github.com/Informatievlaanderen/publicservice-registry/tree/master/src/PublicServiceRegistry.Api.Backoffice)

Provides various services related to the administration of public services.

* `GET api/v1/ipdc/{changedSince}`
* `GET api/v1/ipdc/product/{id}`
* `PUT api/v1/dienstverleningen/{id}/ipdccode`

* `GET api/v1/alternatievebenamingstypes`
* `GET api/v1/dienstverleningen/{id}/alternatievebenamingen`
* `PATCH api/v1/dienstverleningen/{id}/alternatievebenamingen`

* `PUT api/v1/dienstverleningen/{id}/wetgevenddocument`

* `GET api/v1/levensloopfasetypes`
* `GET api/v1/dienstverleningen/{id}/levensloop/fases`
* `GET api/v1/dienstverleningen/{id}/levensloop/fases/{faseId}`
* `POST api/v1/dienstverleningen/{id}/levensloop/fases`
* `PUT api/v1/dienstverleningen/{id}/levensloop/fases/{faseId}`
* `DELETE api/v1/dienstverleningen/{id}/levensloop/fases/{faseId}`

* `GET api/v1/dienstverleningen`
* `POST api/v1/dienstverleningen`
* `GET api/v1/dienstverleningen/{id}`
* `PUT api/v1/dienstverleningen/{id}`
* `DELETE api/v1/dienstverleningen/{id}`

### [Orafin Upload](https://github.com/Informatievlaanderen/publicservice-registry/tree/master/src/PublicServiceRegistry.OrafinUpload)

Pushes a list of all public services to Orafin.

### [Caching](https://github.com/Informatievlaanderen/publicservice-registry/tree/master/src/PublicServiceRegistry.Projections.LastChangedList)

Populates a Redis cache with JSON and XML representations of each public service to allow for faster detail retrieval.

### [Backoffice UI](https://github.com/Informatievlaanderen/publicservice-registry/tree/master/src/PublicServiceRegistry.UI)

Provides a UI to talk to the Backoffice Api in order to facilitate administration of public services.

## [Organisation](https://github.com/Informatievlaanderen/organisation-registry) - [1.6.1](https://github.com/Informatievlaanderen/organisation-registry/releases/tag/v1.6.1)

### [Api](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.Api)

TODO: Add info

### [Delegations Projections](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.Projections.Delegations)

TODO: Add info

### [Reporting Projections](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.Projections.Reporting)

TODO: Add info

### [Elasticsearch Projections](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.ElasticSearch.Projections)

TODO: Add info

### [UI](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.UI)

TODO: Add info

### [Agentschap Zorg en Gezondheid FTP Dump](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.AgentschapZorgEnGezondheid.FtpDump)

TODO: Add info

### [Vlaanderen.be Notifier](https://github.com/Informatievlaanderen/organisation-registry/tree/master/src/OrganisationRegistry.VlaanderenBeNotifier)

TODO: Add info
