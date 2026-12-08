# Loki Configuration Documentation

Welcome to the documentation for Loki's configuration settings. Loki is a powerful log aggregation system that enables you to efficiently collect, store, and query log data. This guide will walk you through the various configuration options available in the Loki configuration file.

## Authentication Settings

Authentication settings control the security measures for accessing Loki.

- `auth_enabled`: Set to false to disable authentication.

## Server Settings

Server settings configure how Loki's server component handles requests.

- `http_listen_port`: The port for accessing Loki's web interface.
- `grpc_listen_port`: The port for communication between Loki components.

## Ingester Settings

Ingester settings manage the processing and storage of incoming log data.

- `lifecycler.address`: The IP address Loki's ingester uses.
- `lifecycler.ring.kvstore.store`: Temporary info storage mechanism (inmemory).
- `lifecycler.replication_factor`: Number of copies of data to keep.
- `chunk_idle_period`: Time to wait before saving unused data.
- `max_chunk_age`: Oldest data before forcing a save.
- `chunk_target_size`: Ideal size of data chunks.
- `chunk_retain_period`: How long to keep data chunks.
- `max_transfer_retries`: Number of retries for transferring data chunks.

## Storage Configuration

Storage configuration defines how Loki stores and manages log data.

- `boltdb_shipper.active_index_directory`: Location for active index data.
- `boltdb_shipper.cache_location`: Cache location for faster data access.
- `cache_ttl`: Duration cache data remains valid.
- `shared_store`: Where Loki stores data (filesystem).
- `filesystem.directory`: Location for storing data chunks.

## Compactor Settings

Compactor settings optimize data storage by compacting and removing unnecessary data.

- `working_directory`: Location where the compactor operates.
- `shared_store`: Where compacted data is stored (filesystem).
- `retention_enabled`: Enable data retention policies.
- `compaction_interval`: How often data compaction occurs.
- `retention_delete_delay`: Delay before removing old data.
- `retention_delete_worker_count`: Number of workers for data deletion.

## Limits Configuration

Limits configuration specifies rules for data ingestion and retention.

- `reject_old_samples`: Discard old data samples according to config.
- `reject_old_samples_max_age`: Maximum age of data before discarding.
- `ingestion_burst_size_mb`: Maximum data Loki can handle in bursts.
- `ingestion_rate_mb`: Rate at which data can be ingested.

## Chunk Store Configuration

Chunk store configuration controls settings related to data chunks.

- `max_look_back_period`: How far back in time Loki looks for chunks.

## Table Manager Settings

Table manager settings configure data table management.

- `retention_deletes_enabled`: Automatic data deletion (false).
- `retention_period`: No automatic deletion of data.

## Ruler Settings

Ruler settings manage alerting rules for Loki.

- `storage.type`: Type of storage for alerting rules (local).
- `storage.local.directory`: Directory for storing rules.
- `rule_path`: Temporary directory for rule updates.
- `alertmanager_url`: Address of Alertmanager.
- `ring.kvstore.store`: Storage for some operations (inmemory).

## Common Settings

Common settings are configurations shared by Loki components.

- `instance_addr`: Address used for common operations.
- `path_prefix`: Common path prefix for data storage.
- `storage.filesystem.chunks_directory`: Location for storing chunks.
- `storage.filesystem.rules_directory`: Location for alerting rules.
- `replication_factor`: Number of data copies to maintain.
- `ring.kvstore.store`: Storage for some operations (inmemory).

## Query Range Settings

Settings for query result caching.

- `results_cache.embedded_cache.enabled`: Enable embedded cache for query results.
- `results_cache.embedded_cache.max_size_mb`: Maximum cache size in megabytes.

## Schema Configuration

Configuration for organizing and managing log data schema.

- `configs.from`: Starting date for schema configurations.
- `configs.store`: Storage mechanism for schema info (boltdb-shipper).
- `configs.object_store`: Storage location for object data (filesystem).
- `configs.schema`: Schema version.
- `configs.index.prefix`: Prefix for index files.
- `configs.index.period`: How often indexes are created.

## Analytics Reporting Settings

Loki sends anonymous usage and configuration analytics to Grafana Labs by default. To disable reporting, uncomment the lines under 'analytics'.

Please refer to the official Loki documentation for more detailed explanations of each configuration setting. Remember to carefully review and adjust these settings according to your specific requirements and deployment environment.

For further assistance and support, you can refer to the Loki community forums or consult Grafana Labs' official resources.
