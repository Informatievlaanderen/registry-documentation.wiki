# The Day Before
- Put all services to count 0 in new environment.
- Disable all scheduled tasks in new environment.
- Clear kafka topics
- Clear Cache from new environment.

## Config (taskdef)
- Change environment to prd/production.
- Change url's without `.prd` (also in terraform). <!-- https://bitbucket.org/vlaamseoverheid/aws-vbr-environment/pull-requests/338 && https://bitbucket.org/vlaamseoverheid/aws-vbr-environment/pull-requests/371 -->
- Remove consumer suffixes for testruns.
- Point ACM/IDM to production.

Assuming CRAB has been disabled we can take the following steps in order.

# Database
- Shut down import services and wait till projections are up to date.
- Stop projections concerning v1.
- Shut down all services & tasks who execute edit operations in old production.
- Set in Read only mode.
- Take snapshot/backup of current state.
- Copy to new environment.
- Restore and link user.

# Copy API keys
- Copy the keys from old prd to new, make sure to adjust plan id's.
- In API key repo, enable new prd.

# Logging
- Consider setting log level to information for the migrators/consumers during the migration period.

# Postal

- Producer needs an existing Kafka topic `postalinfo`, `postalinfo.snapshot.oslo` to put messages on.
- Reset LastChangedList.
- Start producers.
- Setup KSQL.

# Municipality

- Producer needs an existing Kafka topic `municipality`, `municipality.snapshot.oslo` to put messages on.
- Reset LastChangedList.
- Start producers.
- Setup KSQL.

# StreetName

- Producer needs a clean existing Kafka topic `streetname`, `streetname.snapshot.oslo`, `streetname.migration` to put messages on.
- Set Consumer, Projections, BackOfficeProjections to higher cpu/memory.
- Disable projection service
- Only start producer, not snapshot producer.
- Start producer so it already can fill up the messages, but only start `StreetNameRegistry.Producer.ProducerMigrateProjections`.
  - Stop producer service
  - Set Position to start migration `StreetNameRegistryProducer.ProjectionStates` (see projectionstates of legacy projections) (in SQL).
  - Start producer service
- Start BackOffice API, check load balancer healthy status.
- Consumer needs to run first, which create the new aggregates.
  - Start consumer to create migrations
  - Stop consumer service
  - Set position to start migration (see projectionstates of legacy projections) (in StreetNameRegistryConsumer.ProjectionStates).
  - Start consumer service
- Turn off projections (enabling after aggregates are migrated increases performance).
- Check if consumer is done (conlfuent municipality topic) & consumer projections are up to date (596 records in tabel StreetNameRegistryConsumer.MunicipalityConsumer)
- Migrate the existing streetnames to their new aggregate.
- Enable read api.
- Start projections
- ((Scale up) and start projections (All) + produce snapshot (All) (start up via curl)) + backoffice projections (start service)
- Stop projections
- Set position of `StreetNameDetailProjectionsV2`, `StreetNameListProjectionsV2`, `StreetNameNameProjectionsV2`, `StreetNameExtractProjectionsV2`, `ProducerSnapshotOslo`
- Start projections
- Disable consumer.
- Setup KSQL.

# Address

- Producer needs a clean existing Kafka topic `address`, `address.migration`, `address.snapshot.oslo` to put messages on.
- Disable projection service
- Only start producer, not snapshot producer.
- Start producer so it already can fill up the messages, but only start `AddressRegistry.Producer.ProducerMigrateProjections`.
  - Stop producer
  - Set Position to start migration in `AddressRegistryProducer.ProjectionStates` (see projectionstates of legacy projections).
  - Start producer
- Consumer needs to run first, which creates the new aggregates.
  - Start consumer to create migrations
  - Stop consumer service
  - Set position to start migration (see projectionstates of legacy projections) (in AddressConsumer.ProjectionStates).
  - Start consumer service
- Start BackOffice API, check load balancer healthy status.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Start migrate

### After migration
- Start projections service
- Only start the `detailsv2` projection. (curl)
- Stop projections Service
- Set position `AddressDetailV2` in `[AddressRegistryLegacy].[ProjectionStates]`
- Start projections service again

### After `detailsv2 projections` is caught up
- Start read api
- First start ALL the projections and snapshot (curl), then shutdown the services (task count = 0 & wait task = `stopped`), set Projection states to last legacy projection position.
  `snapshot producer`, `v2 in legacy`, `v2 in extract`, `wfs & wms`
- Start services again
- Scale up projections temporarily.
- Change WFS/WMS views to use latest projections.
- Setup KSQL.

# Building

- Producer needs a clean existing Kafka topic `building-buildingunit`, `building-buildingunit.migration`, `building.snapshot.oslo`, `buildingunit.snapshot.oslo` to put messages on.
- Start migration producer so it already can fill up the messages, but only start `BuildingRegistry.Producer.ProducerMigrateProjections`.
  - Set Position to start migration (see projectionstates of legacy projections).
- Start BackOffice API, check load balancer healthy status.
- The address `detailsv2` projection needs to be up to date.
- Start migration.
- Monitor resources during migration in ddog (infrastructure -> containers -> migrator).
- After migration, the projection within the migrator needs to run, BUT stays running, so manual check if it's completed and stop task.
- Projections (legacy-syndication) have a big `ALTER COLUMN` statement. May want to execute it separately.
- Enable read api.
- Start consumers and snapshot producers.
- Change WMS/WFS views to use latest projections.
- Setup KSQL.

# Parcel

- Producer needs a clean existing Kafka topics `parcel`, `parcel.migration` and `parcel.snapshot.oslo` to put messages on.
- Start BackOffice API, check load balancer healthy status.
- Start producer so it already can fill up the messages, but only start `ParcelRegistry.Producer.ProducerMigrateProjections`. Do this by performing the CURL requests found in the Doorlooptijd Confluence page.
  - After performing the CURL requests, stop the producer.
  - Set Position to start migration (see projectionstates of legacy projections).
  - Start the producer again.
- Export/Import all CRAB parcel-adres relations. First export all relations via a CSV export through SSMS > database > Tasks > Export Data. Use the query mentioned in the Doorlooptijd Confluence page. Then import the CSV data in the `parcel-registry-events` database to a new table `[ParcelRegistryMigration].[CrabAddresses]`. The columns should be `[terreinObjectId] int NOT NULL, [CaPaKey] [nvarchar](50) NOT NULL, [huisNummerId] [int] NOT NULL, [subAdresId] [int] NULL`. The import and table creation can be done through the Import flat file wizard. The `[ParcelRegistryMigration]` schema should be created in advance.
- Download GRB ADP
  - https://download.vlaanderen.be/product/1-grbgis > GRB Adp (administratief  perceel) > geen versnijding > GML > recenste versie
  - Upload GML in S3 > basisregisters-prd-building-grb-uploads > parcelmigration > parcelsfulldownload.xml
- Before starting migration, the address `detailsv2` projection (address registry) needs to be up to date.
- Run migration.
- Insert record in Importer.Grb to set the date `TO`. So the importer knows where to start next run from.
- Start consumer.
- Start projections
  - Set Position to start migration (see projectionstates of legacy projections).
- Enable read api.
- Start producer snapshot oslo
  - Set Position to start migration (see projectionstates of legacy projections).
- Enable importer once consumer is caught up.

# Public Api

- Enable edit toggles.

# Testbestand / Downloadbestand
- Configure scheduled task to use new url's for `adreskoppelingen`.
- Configure scheduled task to use new filename `[DATE]-Downloadbestand-Gebouwen-Adressenregister`.
- Setup KSQL + connectors.

# Right Before Go Live

## Scaling
- Scale down Consumer, Projections, BackOfficeProjections, ...

## Ticketing service
- Clear the acc ticketing data.
- Migrate uncompleted tickets, check with WR

## Config
- change url's to production url's

## Testbestand / Downloadbestand
- Enable

## Maintenance
- Enable maintenance

## Site
- Enable producers/consumers on the website (`-content` repo)