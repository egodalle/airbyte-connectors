# Airbyte Custom Connectors

Repository of custom Airbyte connectors with enhanced features.

## destination-azure-blob-storage

Enhanced Airbyte Azure Blob Storage destination connector with **configurable output path formatting** and **file name patterns**.

### Features

- **Output Path Format** — Define the directory structure in your Azure Blob Storage container using dynamic variables:
  - `${NAMESPACE}` — Namespace of the stream
  - `${STREAM_NAME}` — Name of the stream
  - `${YEAR}`, `${MONTH}`, `${DAY}` — Date partitioning
  - `${HOUR}`, `${MINUTE}`, `${SECOND}`, `${MILLISECOND}` — Time partitioning
  - `${EPOCH}` — Milliseconds since epoch
  - `${UUID}` — Random UUID

- **File Name Pattern** — Customize output file names using:
  - `{date}`, `{date:yyyy_MM}` — Formatted date
  - `{timestamp}` — Unix timestamp
  - `{part_number}` — File part number
  - `{sync_id}` — Sync identifier
  - `{format_extension}` — File format extension (e.g. `.csv`, `.jsonl`)

### Example Configurations

| Setting | Example Value | Result |
|---------|--------------|--------|
| Output Path Format | `${STREAM_NAME}/${YEAR}/${MONTH}/${DAY}/` | `raw_orders/2026/02/26/` |
| Output Path Format | `${NAMESPACE}/${STREAM_NAME}/${YEAR}_${MONTH}_${DAY}/` | `public/raw_orders/2026_02_26/` |
| File Name Pattern | `{date}_{timestamp}_{part_number}{format_extension}` | `2026_02_26_1740556800000_0.csv` |

### Key Fixes (CDK Patches)

This project also includes patches to the Airbyte CDK (`cdk-patches/`) that fix:

1. **NPE in `DestinationStreamFactory.make()`** — Null-safe defaults for `generationId`, `minimumGenerationId`, and `syncId` when the orchestrator sends null values.
2. **Missing stream status completion** — Synthesizes `STREAM_STATUS COMPLETE` messages for streams that don't receive explicit terminal status from the source/orchestrator.
3. **`<no name>` folder in Azure paths** — Collapses consecutive slashes and removes leading slashes when namespace is null.

### Building

```bash
# From the airbyte monorepo root, with cdkVersion=local in gradle.properties:
./gradlew :airbyte-integrations:connectors:destination-azure-blob-storage:buildConnectorImage

# Load into Kind cluster:
kind load docker-image airbyte/destination-azure-blob-storage:dev --name airbyte-abctl
```

### Project Structure

```
├── destination-azure-blob-storage/   # Connector source code
│   ├── src/main/kotlin/              # Main source files
│   ├── src/test-integration/         # Integration tests
│   ├── build.gradle                  # Build configuration
│   ├── gradle.properties             # Version config (cdkVersion)
│   └── metadata.yaml                 # Connector metadata
├── cdk-patches/                      # CDK modifications
│   ├── cdk-fixes.patch              # Unified diff patch file
│   └── files/                        # Full modified CDK source files
│       ├── object-storage/           # ObjectStoragePathFactory.kt
│       └── legacy-task-loader/       # DestinationStream.kt, etc.
└── README.md
```

## License

These modifications are based on the [Airbyte](https://github.com/airbytehq/airbyte) open-source project.
