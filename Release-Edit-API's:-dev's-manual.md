# The Day Before
- put all services to count 0 in new environment
- disable all scheduled tasks in new environment

Assuming CRAB has been disabled we can take the following steps in order.

# Database
- Set in Read only mode
- Take snapshot/backup of current state
- Copy to new environment
- Restore and link user

# Copy API keys
- Copy the keys from old prd to new, make sure to adjust plan id's.

# Config (taskdef)
- change environment to prd/production

# Logging
- Consider setting log level to information for the migrators/consumers during the migration period.

# Testbestand / Downloadbestand
- Consider disabling making a new testbestand for the duration of the migration, testbestand takes up a considerable load and may cause other systems to timeout.
- Configure scheduled task to use new url's for `adreskoppelingen`.
- Configure scheduled task to use new filename `[DATE]-Downloadbestand-Gebouwen-Adressenregister`.

# Caching
- Clear Cache from ACC

# Maintenance
- Disable maintenance task to rebuild indexes and enable it once migrations & projections are done.

# Parcel part 1
- Mogelijks vroeger al doen voor de freeze?
- Once CRAB is frozen (read-only), active addresses linked to Parcel should all get a bump in CRAB and importers should first process these changes before continueing.
- Producer needs a clean existing Kafka topic `parcel`, `parcel.snapshot.oslo` to put messages on.
- Before migration GRAR-3581 needs to be fixed. 
  - Run the importer with `until` timestamp from last import with the selected keys (FileBased).
  - The generated files should be processed by the `FixGrar3581` console.

# Postal

- Producer needs an existing Kafka topic `postalinfo`, `postalinfo.snapshot.oslo` to put messages on.

# Municipality

- Producer needs an existing Kafka topic `municipality`, `municipality.snapshot.oslo` to put messages on.
- After deployment call projector to start the projections (Postman).

# StreetName

- Producer needs a clean existing Kafka topic `streetname`, `streetname.snapshot.oslo` to put messages on.
- Set Consumer, Projections, BackOfficeProjections to higher cpu/memory
- Start producer so it already can fill up the messages.
- Start BackOffice API, check load balancer healthy status
- Consumer needs to run first, which create the new aggregates.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Migrate the existing streetnames to their new aggregate.
- Scale up projections temporarily.
- Set toggle to use V2 on api and projector after projections are done.
- Disable consumer

# Address

- Producer needs a clean existing Kafka topic `address`, `address.migration`, `address.snapshot.oslo` to put messages on.
- Only start producer, not snapshot producer.
- Consumer needs to run first, which creates the new aggregates.
- Turn off projections (enabling after aggregates are migrated increases performance).
- Find an offset for the consumption of streetname, where migration hasn't started just yet to increase performance.
Set the offset in the task definition setting `StreetNameTopicOffset`.

After producer is caught up
- Scale up projections temporarily.
- Set toggle to use V2 on api and projector after projections are done.
- Change WFS/WMS views to use latest projections.

# Building

- Producer needs a clean existing Kafka topic `building`, `building.migration`, `building.snapshot.oslo`, `buildingunit.snapshot.oslo` to put messages on.
- Projections (legacy-syndication) have a big `ALTER COLUMN` statement. May want to execute it separately.
- The address consumer needs to run before migration.
- Change WMS/WFS views to use latest projections.

# Parcel part 2

- Toggle off the commandhandling in `Consumer.Address`.
- The address consumer needs to run before migration.
- Run migration.
- After migration complete toggle on the commandhandling in `Consumer.Address`.

# Public Api

- Enable edit toggles.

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