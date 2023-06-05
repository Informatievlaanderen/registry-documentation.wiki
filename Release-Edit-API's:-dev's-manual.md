# The Day Before
- Put all services to count 0 in new environment.
- Disable all scheduled tasks in new environment.
- Clear kafka topics
- Clear Cache from new environment.

Assuming CRAB has been disabled we can take the following steps in order.

# Database
- Set in Read only mode.
- Take snapshot/backup of current state.
- Copy to new environment.
- Restore and link user.

# Copy API keys
- Copy the keys from old prd to new, make sure to adjust plan id's.

# Config (taskdef)
- change environment to prd/production.
- remove consumer suffixes for testruns.

# Logging
- Consider setting log level to information for the migrators/consumers during the migration period.

# Parcel part 1
- Can we do this before freeze?
- Once CRAB is frozen (read-only), active addresses linked to Parcel should all get a bump in CRAB and importers should first process these changes before continueing.
- Producer needs a clean existing Kafka topics `parcel`, `parcel.migration` and `parcel.snapshot.oslo` to put messages on.
- Before migration GRAR-3581 needs to be fixed. 
  - Run the importer with `until` timestamp from last import with the selected keys (FileBased).
  - The generated files should be processed by the `FixGrar3581` console.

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

- Producer needs a clean existing Kafka topic `streetname`, `streetname.snapshot.oslo` to put messages on.
- Set Consumer, Projections, BackOfficeProjections to higher cpu/memory.
- Only start producer, not snapshot producer.
- Start producer so it already can fill up the messages, but only start `StreetNameRegistry.Producer.ProducerMigrateProjections`.
  - Set Position to start migration (see projectionstates of legacy projections).
- Start BackOffice API, check load balancer healthy status.
- Consumer needs to run first, which create the new aggregates.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Migrate the existing streetnames to their new aggregate.
- Scale up projections temporarily.
- Disable consumer.
- Setup KSQL.

# Address

- Producer needs a clean existing Kafka topic `address`, `address.migration`, `address.snapshot.oslo` to put messages on.
- Only start producer, not snapshot producer.
- Start producer so it already can fill up the messages, but only start `AddressRegistry.Producer.ProducerMigrateProjections`.
  - Set Position to start migration (see projectionstates of legacy projections).
- Consumer needs to run first, which creates the new aggregates.
- Start BackOffice API, check load balancer healthy status.
- Turn off projections (enabling after aggregates are migrated increases performance).

After producer is caught up
- First start the projections, then shutdown service (task count = 0 & wait task = `stopped`), set Projection states to last legacy projection position.
  `snapshot producer`, `v2 in legacy`, `v2 in extract`, `wfs & wms`
- Scale up projections temporarily.
- Change WFS/WMS views to use latest projections.
- Setup KSQL.

# Building

- Producer needs a clean existing Kafka topic `building-buildingunit`, `building-buildingunit.migration`, `building.snapshot.oslo`, `buildingunit.snapshot.oslo` to put messages on.
- Start producer so it already can fill up the messages, but only start `AddressRegistry.Producer.ProducerMigrateProjections`.
  - Set Position to start migration (see projectionstates of legacy projections).
- Start BackOffice API, check load balancer healthy status.
- The address Kafka consumer needs to be completely up to date with all the produced addresses.
- Start migration.
- Monitor resources during migration in ddog (infrastructure -> containers -> migrator)
- Projections (legacy-syndication) have a big `ALTER COLUMN` statement. May want to execute it separately.
- Change WMS/WFS views to use latest projections.
- Setup KSQL.

# Parcel part 2

- Toggle off the commandhandling in `Consumer.Address`.
- Start producer so it already can fill up the messages, but only start `AddressRegistry.Producer.ProducerMigrateProjections`.
  - Set Position to start migration (see projectionstates of legacy projections).
- The address consumer needs to run before migration.
- Start BackOffice API, check load balancer healthy status.
- Run migration.
- After migration complete toggle on the commandhandling in `Consumer.Address`.

# Public Api

- Enable edit toggles.

# Testbestand / Downloadbestand
- Configure scheduled task to use new url's for `adreskoppelingen`.
- Configure scheduled task to use new filename `[DATE]-Downloadbestand-Gebouwen-Adressenregister`.
- Setup KSQL.

# Right Before Go Live

# Scaling
- Scale down Consumer, Projections, BackOfficeProjections, ...

# Ticketing service
- Clear the acc ticketing data.
- Migrate uncompleted tickets, check with WR

# Config
- change url's to production url's

# Testbestand / Downloadbestand
- Enable

# Maintenance
- Enable maintenance