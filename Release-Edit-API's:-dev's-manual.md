# The Day Before
- Put all services to count 0 in new environment.
- Disable all scheduled tasks in new environment.
- Clear kafka topics + ksql + connectors + schemas.
- Clear Cache from new environment.
- Clear s3 buckets (GRB, extract).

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
- Start producer so it already can fill up the messages, but only start `StreetNameRegistry.Producer.ProducerMigrateProjections` (curl).
  - Stop producer service
  - Set Position to start migration `StreetNameRegistryProducer.ProjectionStates` (see projectionstates of legacy projections in SQL).
  - Start producer service
- Consumer needs to run first, which create the new aggregates.
  - Start consumer to create migrations
  - Stop consumer service
  - Set position to start migration (see projectionstates of legacy projections) (in StreetNameRegistryConsumer.ProjectionStates).
  - Start consumer service
- Start BackOffice API, check load balancer healthy status.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Check if consumer is done (confluent municipality topic) & consumer projections are up to date (596 records in tabel StreetNameRegistryConsumer.MunicipalityConsumer)
- Migrate the existing streetnames to their new aggregate.

### After migration
- Enable read api.
- Start projections
- ((Scale up) and start projections (All) + produce snapshot (All) (start up via curl)) + backoffice projections (start service)
- Stop projections
- Set position of `StreetNameDetailProjectionsV2`, `StreetNameListProjectionsV2`, `StreetNameNameProjectionsV2`, `StreetNameExtractProjectionsV2`, `ProducerSnapshotOslo`, `wfs & wms`
- Start projections
- Setup KSQL.

# Address

- Producer needs a clean existing Kafka topic `address`, `address.migration`, `address.snapshot.oslo` to put messages on.
- Disable projection service
- Only start producer, not snapshot producer.
- Start producer so it already can fill up the messages, but only start `AddressRegistry.Producer.ProducerMigrateProjections` (curl).
  - Stop producer service
  - Set Position to start migration in `AddressRegistryProducer.ProjectionStates` (see projectionstates of legacy projections in SQL).
  - Start producer service
- Consumer (address-registry-consumer, not the read!) needs to run first, which creates the new aggregates.
  - Start consumer to create migrations
  - Stop consumer service
  - Set position to start migration (see projectionstates of legacy projections) (in AddressConsumer.ProjectionStates).
  - Start consumer service
- Start BackOffice API, check load balancer healthy status.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Check if streetname has done producing (migration topic) AND consumer is done (confluent streetname topic) AND projectionstate of `AddressRegistryConsumer.ProjectionStates` equals max position in store.
- Start migrate
- If migrator stops check logs for errors and `[AddressRegistryMigration].[RetryProcessedIds]` to see if all are completed.

### After migration
- Start Read consumers (streetname, municipality)
- Start projections service
- Only start the `detailsv2` projection. (curl)
- Stop projections Service
- Set position `AddressDetailV2`
- Start projections service again

### After `detailsv2 projections` is caught up
- Start read api
- First start ALL the projections and snapshot (curl), then shutdown the services (task count = 0 & wait task = `stopped`), set Projection states to last legacy projection position.
  `snapshot producer`, `v2 in legacy`, `v2 in extract`, `wfs & wms`
- Start services again
- Start projections-backoffice (create tables)
  - Stop projections-backoffice (wait till stopped)
  - Set position in projection state
  - Start Service again
- Scale up projections temporarily.
- Change WFS views. ([PR](https://github.com/Informatievlaanderen/address-registry/pull/1105) - merge + deploy)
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
- Start consumers
- Start projections
  - Projections (legacy-syndication) have a big `ALTER COLUMN` statement. May want to execute it separately.
  - Truncate table `[Redis].[LastChangedList]` (there was no caching before)
- Start projections-backoffice (create tables)
  - Stop projections-backoffice (wait till stopped)
  - Set position in projection state
  - Start Service again
- Wait till consumers are caught up. (be sure address & parcel have produced all events)
- Enable read api.
- Start snapshot producers.
- Setup KSQL.

# Parcel

- Create clean Kafka topics `parcel`, `parcel.migration` and `parcel.snapshot.oslo`.
- Start the BackOffice API and check the load balancer health status.
- Start the Producer so it can already produce messages, but only start `ParcelRegistry.Producer.ProducerMigrateProjections`. Do this by performing the CURL requests found in the Doorlooptijd Confluence page.
  - Enable the Producer service.
  - Perform the CURL request. This should cause an error in the Producer service.
  - After performing the CURL requests and seeing the error in the logs, stop the producer.
  - Set the Position to start migration (see ProjectionStates of the legacy projections, should be the position of an event before migration).
  - Start the producer again.
  - **Monitor the producer every now and then**. During the general repetition it had to be restarted a couple of times after database time-outs.
- Export/Import all CRAB parcel-adres relations. First export all relations via a CSV export through SSMS > database > Tasks > Export Data. Use the query mentioned in the Doorlooptijd Confluence page. Then import the CSV data in the `parcel-registry-events` database to a new table `[ParcelRegistryMigration].[CrabAddresses]`. The columns should be `[terreinObjectId] int NOT NULL, [CaPaKey] [nvarchar](50) NOT NULL, [huisNummerId] [int] NOT NULL, [subAdresId] [int] NULL`. The import and table creation can be done through the Import flat file wizard. The `[ParcelRegistryMigration]` schema should be created in advance.
- Download GRB ADP
  - https://download.vlaanderen.be/product/1-grbgis > GRB Adp (administratief  perceel) > geen versnijding > GML > recenste versie
  - Rename the .gml file in the GML folder to parcelsfulldownload.xml
  - Upload GML in S3 > basisregisters-prd-building-grb-uploads > parcelmigration > parcelsfulldownload.xml
- **Before starting migration**, the address `detailsv2` projection (address registry) needs to be up to date.
- Run migration.
- Insert a record in `GrbImporter.RunHistory` and set the `ToDate` to the date of the downloaded GRB ADP file. This way the importer will know where to start next run from (one of the last steps). The from date can be any date in the past (e.g. 01-01-1970). During the last migration exercise, the parcel-importer-grb was run manually (schedule to 1 minute) to let EF migrations create the previously mentioned DB table. The process will immediately crash. After the EF migrations have run, disable the scheduled task again.
- Start the (Address) Consumer.
- Start the Projections. This can be done in parallel with the consumer. Follow the same process as starting the Producer (see above). Set the position (before, but close) to the start of the migration events, see ProjectionStates of the legacy projections. The position should be set for:   
  - `[parcel-registry].[ParcelRegistryLegacy].[ProjectionStates]`:
    - `ParcelRegistry.Projections.Legacy.ParcelDetailV2.ParcelDetailV2Projections`
  - `[parcel-registry].[ParcelRegistryExtract].[ProjectionStates]`
    - `ParcelRegistry.Projections.Extract.ParcelExtract.ParcelExtractV2Projections`
    - `ParcelRegistry.Projections.Extract.ParcelLinkExtract.ParcelLinkExtractProjections`
  - `[parcel-registry].[Redis].[ProjectionStates]`: 
    - `ParcelRegistry.Projections.LastChangedList.LastChangedListProjections`
  - Truncate table `Redis.LastChangedList`
- Once the projections are finished, compare the parcel v1 and v2 details tables, see query in Doorlooptijd Confluence page. The list of not migrated parcel CapaKey's should be passed to business.
- Wait till consumers are caught up. (be sure address has produced all events)
- Enable the Read API.
- Enable cache **after the producer has finished**.
- Start producer snapshot oslo. Follow the same process as starting the Producer (see above).
- Start projections-backoffice (create tables)
  - Stop projections-backoffice (wait till stopped)
  - Set position in projection state
  - Start Service again
- Enable the GRB Importer once the Consumer is caught up.
- Setup KSQL.

# Road
- ✅ Ensure all required changes are in the application-definitions branch `rr-migration-acc-to-prd`
   - ✅ Kafka topic group affixes should be the same as in prd
- ✅ Merge branch `rr-migration-acc-to-prd` to main 
- Wait for all services in PRD to be stopped
- Wait for components to finish migration: Database, Ticketing, S3
- Start services

# Public Api

- Deploy new version if needed.

# Testbestand / Downloadbestand
- Configure scheduled task to use new url's for `adreskoppelingen`.
- Configure scheduled task to use new filename `[DATE]-Downloadbestand-Gebouwen-Adressenregister`.
- Setup KSQL + connectors.

# Right Before Go Live

## Scaling
- Scale down Consumer, Projections, BackOfficeProjections, ...

## Ticketing service
- Clear the acc ticketing data.

## Migrate uncompleted tickets, check with WR
- Stop the servie `basisregisters-microservices-ticketing` in prd old and prd new
- Connect to the ticketing db in prd old
- Expand till you see the ticket table
- Right click and export to csv
- connect to the ticketing db in prd new
- Create table ticket if needed 
  - Create a create table script from the old prd ticket table and execute on the new prd db
- Right click import on the table
- Import the csv
- Start the ticketing service

## Config
- change url's to production url's

## Testbestand / Downloadbestand
- Enable

## Maintenance
- Enable maintenance
- Consider [rebuilding indexes](https://github.com/Informatievlaanderen/automatic-maintenance/blob/main/src/sql-server/rebuild-indexes/rebuild.sql) after all data is up to date (migration + projections)

## Site
- Enable producers/consumers on the website (`-content` repo)

## Scaling
- All API's should be (auto) scaled including public API and should have a minimum of 2 instances running.