# TurboWarp-KVS

<img src="assets/block-icon.svg" alt="" width="48" height="48">

English | [日本語](README.ja.md)

Portable namespace/key storage for TurboWarp projects and server compilation. Text values use IndexedDB in the browser. The package also exports the IndexedDB/OPFS `BinaryObjectStore` contract extracted from TurboWarp Asset Manager; binary bytes never pass through Scratch string values or the extension manifest.

## Runnable sample

[**Open the demo in TurboWarp Editor**](https://turbowarp.org/editor?project_url=https%3A%2F%2Fkubohiroya.github.io%2Fturbowarp-kvs%2Fsamples%2Fsave-and-read-score.sb3) · [Download the SB3](https://kubohiroya.github.io/turbowarp-kvs/samples/save-and-read-score.sb3)

Select **Run without sandbox**, then **Allow**, and click the green flag.
Read score 42; key exists before deletion and is absent after.

Editable sources and expected results: [`samples/README.md`](samples/README.md).
Run `pnpm run samples:build` after source/bundle changes and `pnpm run samples:check` before committing.

## What it does

- Stores text values by explicit namespace and key.
- Provides deterministic `get`, `set`, `has`, `delete`, and sorted `list` operations.
- Publishes a format 2 manifest with explicit server-safe KVS operations.
- Exports tested IndexedDB and OPFS binary object stores for Composition consumers.

## Requirements and safety

Load `dist/kvs.js` as an unsandboxed extension because browser persistence requires IndexedDB and OPFS. Namespaces are lowercase identifiers. Keys are NFC-normalized and reject NUL and traversal segments. KVS uses its own `tw-kvs-*` storage and never migrates or deletes Asset Manager databases.

## Installation

```sh
pnpm add --save-exact @kubohiroya/turbowarp-kvs@0.7.1
```

## Block reference

<!-- BEGIN GENERATED BLOCKS -->

### `set [KEY] in [NAMESPACE] to [VALUE]`

Stores a text value under a namespace and key.

| Property | Value |
|---|---|
| Type | Command |
| Opcode | `setValue` |
| `NAMESPACE` | String, default: `app` |
| `KEY` | String, default: `message` |
| `VALUE` | String, default: `hello` |

### `value of [KEY] in [NAMESPACE]`

Returns a stored text value, or an empty string when absent.

| Property | Value |
|---|---|
| Type | Reporter |
| Opcode | `getValue` |
| `NAMESPACE` | String, default: `app` |
| `KEY` | String, default: `message` |

### `[KEY] exists in [NAMESPACE]`

Reports whether a key exists.

| Property | Value |
|---|---|
| Type | Boolean |
| Opcode | `hasKey` |
| `NAMESPACE` | String, default: `app` |
| `KEY` | String, default: `message` |

### `delete [KEY] from [NAMESPACE]`

Deletes a key if it exists.

| Property | Value |
|---|---|
| Type | Command |
| Opcode | `deleteKey` |
| `NAMESPACE` | String, default: `app` |
| `KEY` | String, default: `message` |

### `keys in [NAMESPACE] as JSON`

Returns a sorted JSON array of keys.

| Property | Value |
|---|---|
| Type | Reporter |
| Opcode | `listKeys` |
| `NAMESPACE` | String, default: `app` |

<!-- END GENERATED BLOCKS -->

## Binary Composition API

Import `@kubohiroya/turbowarp-kvs/binary-object-store`. Callers provide size and SHA-256 integrity descriptors; implementations validate bytes and expose no base64 shortcut. Browser and server adapters share logical contracts, not physical bucket or filesystem paths.

### Text store API

Import `@kubohiroya/turbowarp-kvs/kvs-store` to use the same text store the extension blocks use, without Scratch. It exports the `KvsStore` interface (`set`, `get`, `has`, `delete`, `list`, `release`), the IndexedDB-backed `IndexedDbKvsStore` (database `tw-kvs-values-v1`; the constructor accepts an `IDBFactory`, a database name and a clock for tests), `KvsError` (with a `code` such as `KVS_NAMESPACE_INVALID`, `KVS_KEY_INVALID` or `KVS_STORAGE_FAILURE`), and the validators `normalizeNamespace` and `normalizeKey`. Namespaces match `^[a-z][a-z0-9.-]{0,63}$`; keys are 1-512 characters after NFC normalization.

### OPFS binary bundle store

Import `@kubohiroya/turbowarp-kvs/opfs-binary-bundle-store` for `createOpfsBinaryBundleStore(options)`, a `BinaryBundleStore` backed by a `BinaryObjectStore` (OPFS) plus an IndexedDB index. `databaseName` and `objectStore` are required; `await store.establish()` before use. Optional limits: `maxFilesPerBundle` (256), `maxBundleBytes` (256 MiB), `maxStoredBundles` (1024), `maxStoreBytes` (256 MiB), `ttlMs` (30 days) and `recoveryBatchSize`. The bundle contract itself is in `@kubohiroya/turbowarp-kvs/binary-bundle-store`.

### Migrating from TurboWarp Asset Manager

`@kubohiroya/turbowarp-asset-manager` is deprecated. Replace its binary Composition exports with
the matching KVS subpath:

| Deprecated Asset Manager export | KVS import |
|---|---|
| `createIndexedDBBinaryObjectStore`, `createOpfsBinaryObjectStore` | `@kubohiroya/turbowarp-kvs/binary-object-store` |
| `createBinaryBundleStore` | `@kubohiroya/turbowarp-kvs/binary-bundle-store` |
| `createSessionBinaryBacking` | `@kubohiroya/turbowarp-kvs/session-binary-backing` |

KVS uses `KVS_BINARY_*` and `KVS_SESSION_BINARY_*` error codes and its own `tw-kvs-*` IndexedDB
and OPFS names. It never deletes or silently imports Asset Manager databases. Cache-like data may be
recreated lazily; applications that treat stored bytes as durable records must provide an explicit,
verified migration before removing the old database.

## Development

```sh
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm check
```

## License

MPL-2.0.
