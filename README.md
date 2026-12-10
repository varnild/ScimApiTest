# ScimApiTest

A fake SCIM 2.0 REST API server for integration testing. Built with Spring Boot, it serves configurable groups and users from JSON data files and can be switched to different data/structure fixtures at runtime without restarting.

## Building

```bash
mvn clean package -DskipTests
```

The executable JAR is produced at `target/scimApiTest-2.0-SNAPSHOT-exec.jar`.

## Running

The server expects `rawData.json` and `structure.json` to be present in the same directory as the JAR, or under `src/main/resources/scimApiTest/` relative to the working directory (development mode).

```bash
java -jar target/scimApiTest-2.0-SNAPSHOT-exec.jar
```

Server starts on **http://localhost:8088**.

## SCIM Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/scim/Groups?filter=<expr>&startIndex=<n>&count=<n>` | List groups with pagination |
| `GET` | `/scim/Groups/` | List all groups (no filter required) |
| `GET` | `/scim/Groups/{id}` | Get a single group by id |
| `GET` | `/scim/Users/` | List all users |
| `GET` | `/scim/Users/{id}` | Get a single user by id |

### Pagination

The `startIndex` (1-based) and `count` parameters are fully supported per [RFC 7644 §3.4.2.4](https://www.rfc-editor.org/rfc/rfc7644#section-3.4.2.4).
The response includes `totalResults`, `itemsPerPage`, and `startIndex` fields.

`filter` is accepted but not evaluated server-side — all groups are always returned (filtered by pagination).

## Service Endpoints (test control)

These endpoints allow tests to hot-swap data and structure without restarting the server.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/service/updateStore?fileName=<name>` | Switch to a different data file (`<name>.json`) |
| `GET` | `/service/updateStructure?fileName=<name>` | Switch to a different structure file (`<name>.json`) |
| `GET` | `/service/updateStoreStructure?dFileName=<data>&sFileName=<structure>` | Switch both at once |

File names are resolved without the `.json` extension. Files must exist alongside the JAR or under `src/main/resources/scimApiTest/`.

## Data Files

| File | Description |
|------|-------------|
| `rawData.json` | Default dataset — 3 groups (Queen, Nirvana, Guitarist), 7 users |
| `rawDataEdited.json` | Edited dataset for sync tests — groups and member counts changed |
| `rawData27.json` | Reduced dataset — Nirvana with 2 members, used in users-sync tests |

## Structure Files

Structure files define the JSON shape of group and user responses using `{placeholder}` syntax.

| File | Description |
|------|-------------|
| `structure.json` | Standard SCIM — members include `value`, `display`, `$ref`, `type` |
| `structureEdited.json` | Members include only `value` (no `$ref`, no `type`) — tests unknown-member probe path |
| `structureNoRef.json` | Members include `value`, `display`, `type` but **no `$ref`** — tests RFC 7643 `type` fallback |

## Adding New Fixtures

1. Add a `rawData<Name>.json` data file and/or a `structure<Name>.json` structure file alongside the existing ones.
2. Trigger the switch at test runtime via the `/service/update*` endpoints.
3. The server reloads from disk on every SCIM request — no restart needed.
