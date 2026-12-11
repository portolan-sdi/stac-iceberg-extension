# STAC Iceberg Extension

> **Work in Progress** — This extension is under active development. Field names, schema, and the extension URL may change before the first stable release.

- **Title:** Iceberg
- **Identifier:** <https://schemas.portolan-sdi.org/incubating/iceberg/v1.1.0/schema.json>
- **Field Name Prefix:** iceberg
- **Scope:** Collection
- **[Extension Maturity Classification](https://github.com/radiantearth/stac-spec/tree/master/extensions#extension-maturity):** Proposal
- **Owner**: @cayetanobv @nlebovits

This extension adds [Apache Iceberg](https://iceberg.apache.org/) table metadata to STAC Collections, enabling clients to discover and connect to Iceberg tables for querying geospatial data via PyIceberg, DuckDB, Spark, or BigQuery.

- Examples:
  - [Collection example](examples/collection.json): Shows a static Iceberg catalog on object storage in a STAC Collection
  - [Portolan Collection example](examples/portolan-collection.json): Shows a Portolan Collection with a GeoParquet file and a static Iceberg table over the same file
- [JSON Schema](json-schema/schema.json)
- [Changelog](./CHANGELOG.md)

## Fields

The fields in the table below can be used in these parts of STAC documents:

- [ ] Catalogs
- [x] Collections
- [ ] Item Properties (incl. Summaries in Collections)
- [ ] Assets (for both Collections and Items, incl. Item Asset Definitions in Collections and Asset Templates)
- [ ] Links (incl. Link Templates)
- [ ] Bands

| Field Name | Type | Description |
|------------|------|-------------|
| iceberg:catalog_type | string | Iceberg catalog backend type (`sql`, `rest`, `glue`, `hive`, `dynamodb`, `static`). Use `static` for a serverless catalog on object storage |
| iceberg:catalog_uri | string | Connection URI for the Iceberg catalog. For a static REST surface, the base URL the REST endpoints are served under |
| iceberg:rest_prefix | string | REST catalog prefix (the `v1/config` `prefix` override) needed to ATTACH a prefixed catalog, e.g. `sdi` |
| iceberg:authorization_type | string | Authorization mode a client should use (`none`, `oauth2`, `sigv4`). A publicly readable static catalog uses `none` |
| iceberg:table_id | string | Fully qualified table identifier (e.g., `portolan.boston_open_space`). On a static REST surface it also addresses the table document under `v1/{prefix}/namespaces/{namespace}/tables/{table}` |
| iceberg:metadata_location | string | URL of the table's current `metadata.json`, usable directly with `iceberg_scan()` or PyIceberg `StaticTable`. Required when `iceberg:catalog_type` is `static`. May be relative to the Collection |
| iceberg:format_version | integer | Iceberg format version (`1`, `2`, or `3`). Version 3 is the first with native geometry/geography types and CRS, so geospatial tables are v3 or later. Engine support for the v3 geometry type still varies, see the note below |
| iceberg:current_snapshot_id | string | The snapshot the Collection describes. It is the published snapshot, and it can differ from the head of `main`. A string, because Iceberg IDs are 64-bit and lose precision as a JSON number |
| iceberg:ref | string | The name of a tag in the table `refs` that points at `iceberg:current_snapshot_id`. The publisher chooses the name. Requires `iceberg:current_snapshot_id`. Omit it when the published snapshot has no tag. See [Name the published snapshot with a tag](#name-the-published-snapshot-with-a-tag) |
| iceberg:partition_spec | \[object\] | Partition fields mirroring the table's partition spec. Each entry has `name` and `transform` (required) plus optional `source-id` and `field-id`, e.g. `[{"name": "geohash_3", "transform": "identity", "source-id": 5, "field-id": 1000}]`. The `transform` uses Iceberg names, including the parameterized `bucket[N]` and `truncate[W]`. Omit for unpartitioned tables |

### Connecting to the table

How a consumer reaches the table depends on `iceberg:catalog_type`, and the asset (if any) follows from that. The extension does not re-declare the underlying data files, those belong to the base Collection and the [Table Extension](https://github.com/stac-extensions/table), they are not repeated here.

**Static catalog** (`iceberg:catalog_type: "static"`). The `metadata.json` is a real, fetchable document, so include an Iceberg asset pointing at it with media type `application/vnd.apache.iceberg+json`. A reader can pass that URL straight to DuckDB `iceberg_scan()` or PyIceberg `StaticTable` with no catalog server.

```json
{
  "assets": {
    "iceberg": {
      "href": "https://storage.googleapis.com/example-bucket/finland/data/v3/kunta_2025/metadata/v1.metadata.json",
      "type": "application/vnd.apache.iceberg+json",
      "roles": ["data", "metadata"],
      "description": "Apache Iceberg v3 table metadata. Read directly with DuckDB iceberg_scan() or PyIceberg StaticTable, or ATTACH the static REST surface at iceberg:catalog_uri."
    }
  }
}
```

Use `"roles": ["metadata"]` when the Collection also publishes the GeoParquet files as a `data` asset. The Iceberg metadata document then describes bytes the Collection already declares, and stores none of its own. Use `"roles": ["data", "metadata"]` only when the Iceberg table is the only distribution, so the asset is the reader's one handle on the data. The `examples/portolan-collection.json` file shows the first case and `examples/collection.json` shows the second.

The schema requires `iceberg:metadata_location` on a static catalog. No server resolves the current metadata, so the location is the whole connection. A relative path is allowed when the Collection is served next to its table, as `examples/portolan-collection.json` does. A reader resolves it against the Collection's absolute `self` link, the same way it resolves an asset `href`. When the `self` link is missing or relative, a reader resolves it against the URL that served the Collection.

**Managed catalog** (`iceberg:catalog_type` of `rest`, `glue`, `hive`, `sql`, `dynamodb`). The catalog server resolves the current metadata, so a client loads the table from the connection fields and needs no asset. Add one only when the current `metadata.json` is a real document a reader can fetch, which a warehouse on object storage does publish. Give it the `metadata` role and set `iceberg:metadata_location` to the same URL. The connection is carried by the fields `iceberg:catalog_uri`, `iceberg:table_id`, and where relevant `iceberg:rest_prefix` and `iceberg:authorization_type`. A client uses those to load the table, for example DuckDB `ATTACH '<warehouse>' AS cat (TYPE iceberg, ENDPOINT '<catalog_uri>', ...)`. DuckDB sends the warehouse name to the catalog's `v1/config` endpoint, which answers with the prefix that `iceberg:rest_prefix` records.

`iceberg:metadata_location` is the single field that connects the most consumers. DuckDB `iceberg_scan('<metadata.json>')`, PyIceberg `StaticTable.from_metadata(...)`, and BigQuery external tables (`uris = ['<metadata.json>']`) all read it directly. The other fields support the ATTACH path against a managed or static REST surface. Note that Spark and Trino do not have a metadata-file entry point, they need a managed catalog (REST, Hive, Glue, JDBC), and Trino in particular rejects the sequential `vN.metadata.json` naming a filesystem-style table uses. So the `static` pattern is consumable by DuckDB, PyIceberg, and BigQuery, not by Spark or Trino without a catalog server.

A consumer note on URI scheme. `iceberg:metadata_location` and the asset `href` use the `https://` form, which DuckDB httpfs reads directly. PyIceberg and BigQuery expect the object-store scheme (`gs://`, `s3://`), so a client may need to rewrite the host to the bucket form.

There is no IANA-registered media type for Iceberg. `application/vnd.apache.iceberg+json` is an unregistered vendor media type we use for the metadata document, it is more correct than the `application/x-iceberg` earlier drafts used (RFC 6838 discourages the `x-` tree). Query engines do not dispatch on it, they key off the `iceberg_scan` / `StaticTable` call or a `format = 'ICEBERG'` option, so the media type is a hint for STAC clients only.

#### Read the published snapshot

`iceberg:current_snapshot_id` names the snapshot the Collection describes. Pass it to the engine on every read. Without it, the engine reads the head of `main`, and that differs from the published version once the table takes a new commit.

The pinned file can also disappear. A managed catalog writes a new `metadata.json` on every commit and deletes old ones after its retention, set by `write.metadata.previous-versions-max`. The pinned snapshot usually survives in the newer files, so a 404 on `iceberg:metadata_location` does not mean the data is gone. These steps apply to a managed catalog that publishes `iceberg:metadata_location`. A `static` catalog keeps its metadata files.

Resolve a relative `iceberg:metadata_location` against the Collection's `self` link first, the same way as for a static catalog. Then create a secret for the object store. The metadata file stores `s3://` or `gs://` paths for the manifest list, the manifests, and the data files, even when `iceberg:metadata_location` is an `https://` URL. Without a secret, DuckDB sends the first manifest list read to the AWS host and gets a 404. Take the host and the region from `storage:schemes` when the Collection has one, and from the host of `iceberg:metadata_location` otherwise.

```sql
CREATE SECRET (TYPE s3, ENDPOINT '<storage host>', URL_STYLE 'path', REGION '<region>');
```

Use `TYPE gcs` when the paths start with `gs://`.

1. Open the pinned file and select the pinned snapshot.

   ```sql
   SELECT * FROM iceberg_scan('<iceberg:metadata_location>', snapshot_from_id = <iceberg:current_snapshot_id>);
   ```

2. If the pinned file answers 404 and you have credentials for the catalog, load the table through the catalog and select the same snapshot.

   ```sql
   ATTACH '<warehouse>' AS cat (TYPE iceberg, ENDPOINT '<iceberg:catalog_uri>', AUTHORIZATION_TYPE '<iceberg:authorization_type>');
   SELECT * FROM cat.<iceberg:table_id> AT (VERSION => <iceberg:current_snapshot_id>);
   ```

   With `oauth2`, also pass `CLIENT_ID` and `CLIENT_SECRET`, or `SECRET` with the name of a DuckDB secret of `TYPE iceberg` that holds them.

3. If you cannot use the catalog, open the table root. Remove `/metadata/<file>` from `iceberg:metadata_location` to get it.

   ```sql
   SELECT * FROM iceberg_scan('<table root>', snapshot_from_id = <iceberg:current_snapshot_id>);
   ```

4. If no step finds the snapshot, report the Collection as stale. Do not read the current snapshot in its place, because that is a different version of the data.

Step 3 works only when the catalog writes `metadata/version-hint.text` and the table follows the standard layout, with `metadata/` under the table location. DuckDB resolves the root through that file. Many REST, Glue, and Hive catalogs do not write it, and DuckDB then fails with `No version was provided and no version-hint could be found`. Right after a commit, the hint can still point at the previous file for some minutes. Step 1 covers that window because the pinned file still exists.

When you automate these steps, fall back only on a 404 for `iceberg:metadata_location` itself. DuckDB raises the same `duckdb.HTTPException` with a 404 when the secret is missing, and no fallback fixes that.

#### Name the published snapshot with a tag

Snapshot expiry removes old snapshots, and nothing in the table marks the pinned one as published. An Iceberg tag does. A tag is a named reference to one snapshot, stored in the `refs` map of the table metadata. Snapshot expiry keeps every snapshot that a tag or a branch names. A tag stays on its snapshot until someone removes it, while a branch moves on every commit to that branch.

```json
"refs": {
  "main":    {"type": "branch", "snapshot-id": 1791482447080},
  "staging": {"type": "branch", "snapshot-id": 2098188110657111080},
  "v1.2.0":  {"type": "tag",    "snapshot-id": 1791482447080}
}
```

The publisher tags the snapshot it publishes, and the Collection names that tag in `iceberg:ref`:

```json
"iceberg:current_snapshot_id": "1791482447080",
"iceberg:ref": "v1.2.0"
```

The publisher chooses the tag name. One fixed tag such as `published` protects the latest version. One tag for each version, named after the version, protects every published version. Snapshot expiry keeps snapshot 1791482447080 for as long as the tag exists. The `staging` branch can move ahead, and `main` can move with it.

`iceberg:ref` names a tag, never a branch. At publish time `main` also sits on the published snapshot, but the next commit moves it. The ref and the pinned id then disagree, and expiry protects only the new branch head.

`iceberg:ref` is optional. A publisher whose client cannot write a tag omits it. A reader always selects the snapshot by `iceberg:current_snapshot_id`, as the steps above show, and never has to resolve the tag. The tag protects the snapshot, but it does not protect the pinned metadata file. A managed catalog still deletes old `metadata.json` files, so the fallback steps above still apply.

A reader can check that the tag still points at the pinned snapshot. DuckDB 2.0 lists the refs with `iceberg_refs()`. `iceberg_scan` takes no subquery, so the check takes two statements.

```sql
SELECT snapshot_id FROM iceberg_refs('<iceberg:metadata_location>') WHERE name = '<iceberg:ref>' AND type = 'TAG';
SELECT * FROM iceberg_scan('<iceberg:metadata_location>', snapshot_from_id = <iceberg:current_snapshot_id>);
```

When the first statement returns a different id, or no row, the Collection and the table disagree. Report it, and read by `iceberg:current_snapshot_id` as before.

##### Client support for refs

Measured with pyiceberg 0.12.0 and DuckDB 1.5.6 on 2026-10-09, and with DuckDB 2.0.0 on 2026-11-04.

| Operation | pyiceberg 0.12.0 | DuckDB 1.5.6 | DuckDB 2.0.0 |
|---|---|---|---|
| Read a snapshot by id | yes | yes, `AT (VERSION => id)` and `iceberg_scan(..., snapshot_from_id = id)` | yes, as in 1.5.6 |
| List refs | yes, `metadata.refs` | no, `iceberg_snapshots()` has no ref column | yes, `iceberg_refs()` |
| Read a snapshot by ref name | yes, `scan().use_ref(name)` | no, `AT (VERSION => 'name')` fails with `Could not convert string 'name' to INT64` | no, see duckdb/duckdb-iceberg#1252 |
| Create or remove a tag or branch | yes, `manage_snapshots()` | no | no |
| Write to a branch | yes, `append(df, branch=name)` | no, every write goes to `main` | no |
| Fast-forward `main` to a branch | yes, `set_current_snapshot(ref_name=name)` | no | no |

pyiceberg 0.12.0 fails to open a format version 3 table with a geometry column. It reports `Could not parse geometry(ogc:crs84) into a GeometryType`. For such a table, a writer sets the tag with a REST `set-snapshot-ref` commit, which every REST catalog accepts.


### v3 geometry support today

The v3 geometry type is young in the consuming engines. Measured in September 2026: DuckDB 1.5.6 reads the Iceberg `geometry` type and prunes on its bounds, but answers "Geography support: not implemented" for `geography`. PyIceberg 0.12 opens a v3 table and plans its files, but cannot write v3. BigQuery rejects both types at `CREATE EXTERNAL TABLE`, so its metadata-file entry point above works for a v3 table only when no column uses them. Spark gained geometry read and write in Iceberg 1.12.0. Treat `iceberg:format_version: 3` as a capability flag, not a guarantee that any given engine can read the geometry column yet.

A geometry column is reported in `table:columns` with `"type": "geometry"`, which is the logical type. Physically it is a Parquet `BYTE_ARRAY` (binary) holding ISO WKB, the same payload Iceberg v3, Parquet 2.11+, and GeoParquet all use. We list the logical type, not the `binary` storage primitive, for the same reason a decimal column is not listed as `fixed_len_byte_array`. CRS travels separately, in `proj:code` and in the Iceberg type parameter `geometry(C)`, defaulting to `OGC:CRS84`.

`table:columns` reports the logical type `geometry`, with no parameter. The Iceberg table schema reports the parameterized form instead, written unquoted as `geometry(EPSG:4326)` by the Iceberg spec, the Java implementation and DuckDB. Keep each string in its own field.

PyIceberg 0.12 diverges here. It writes `geometry('EPSG:4326')` with quotes and parses only the quoted form, so a table written by DuckDB or Java fails to load in PyIceberg. DuckDB reads the PyIceberg quotes as part of the CRS.

## Relation to other extensions

This extension is designed to complement the [STAC Table Extension](https://github.com/stac-extensions/table), which provides schema-level metadata (`table:columns`, `table:row_count`, `table:primary_geometry`). The Iceberg Extension adds catalog connectivity and versioning information on top.

### Why not reuse `table:storage_options`, `storage:schemes`, or `table:tables`

A fair question is whether the connection fields belong in existing extensions. The Table extension has `table:storage_options` (an fsspec-style keyword bag) and `table:tables` (named tables on a Collection), and the [Storage Extension](https://github.com/stac-extensions/storage) has `storage:schemes` for where asset files physically live. We defer schema and file-location metadata to those, and we do not re-declare the underlying data files. But none of them can express the Iceberg-specific facts a client needs to open a table, the catalog type, the REST prefix, the format version, the current snapshot id, and the partition spec. Keeping these in a single `iceberg:` block gives one coherent connect-block rather than scattering Iceberg semantics across a generic storage bag.

### Publication

portolan-spec publishes this schema. It pins each released version in `stac/portolan-extensions.json` and serves it at <https://schemas.portolan-sdi.org/incubating/iceberg/v1.1.0/schema.json>, next to the Portolan profile and the other portolan-sdi extensions. This repository stores the source and deploys no site of its own.

Version 1.0.0 was published under the retired host `portolan-sdi.github.io/stac-iceberg-extension`. That URL still serves the 2026-04-07 schema, which this repository keeps at its `v1.0.0` git tag. Use the `schemas.portolan-sdi.org` URI for new work.

## Building and Testing

This repository uses [stac-node-validator](https://github.com/stac-utils/stac-node-validator) to validate examples against the schema:

```bash
npm install
npm test
```

## Reference Implementation

The [Portolan CLI](https://github.com/portolan-sdi/portolan-cli) writes static Iceberg v3 tables over published GeoParquet with PyIceberg, and emits STAC Collections carrying these fields. The convention it follows is recorded in the [Portolan specification](https://github.com/portolan-sdi/portolan-spec) under `specs/incubating/iceberg.md`.

Both example files use placeholder identifiers. `examples/portolan-collection.json` shows the Portolan convention, a GeoParquet `data` asset with the Iceberg table beside it. `examples/collection.json` shows an Iceberg-only distribution reached through absolute URLs.

## Contributing

This extension is maintained by the [Portolan SDI](https://github.com/portolan-sdi) project. Issues and pull requests are welcome.

## License

Apache-2.0

<!-- ops-sync:begin — synced from portolan-sdi/portolan-ops. Edit there. -->
[![CI by RunsOn](https://img.shields.io/badge/CI%20by-RunsOn-blue)](https://runs-on.com/)
<!-- ops-sync:end -->
