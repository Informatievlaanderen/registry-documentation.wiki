Assuming CRAB has been disabled we can take the following steps.

# Municipality

- Producer needs an existing Kafka topic `prd.municipality` to put messages on.

# StreetName

- Consumer needs to run first, which create the new aggregates.
- Migrate the existing streetnames to their new aggregate.
- Scale up projections temporarily.
- Set toggle to use V2 after projections are done.

# Public Api

- Enable edit toggles.