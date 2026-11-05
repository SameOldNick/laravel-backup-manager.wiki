This guide walks you through building a React frontend for the `sameoldnick/laravel-backup-manager` package using Inertia.js. The package provides backend responders that render Inertia pages — you implement the React components that display them.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Package Routes](#package-routes)
3. [Responder Interfaces](#responder-interfaces)
4. [TypeScript Types](#typescript-types)
5. [React Component Structure](#react-component-structure)
6. [Main Page: Tabbed Layout](#main-page-tabbed-layout)
7. [Backups Tab](#backups-tab)
8. [Destinations Tab](#destinations-tab)
9. [Schedules Tab](#schedules-tab)
10. [Monitors Tab](#monitors-tab)
11. [Real-Time Features](#real-time-features)
12. [Adding Filtering & Pagination](#adding-filtering-pagination)
13. [Hooks](#hooks)
14. [Shared Components](#shared-components)

---

## Architecture Overview

The package follows a **responder pattern**. Each controller action delegates view rendering to a responder interface. You implement these interfaces as Inertia responders that call `Inertia::render()` with your page component and the data the package supplies.

```
┌──────────────────────────────────────────────────┐
│  Package (sameoldnick/laravel-backup-manager)     │
│  ┌─────────────┐    ┌──────────────────────────┐ │
│  │ Controllers │───▶│ Responder Interfaces      │ │
│  │             │    │ (Contracts)               │ │
│  └─────────────┘    └──────────┬───────────────┘ │
└────────────────────────────────┼──────────────────┘
                                 │ You implement
                                 ▼
┌──────────────────────────────────────────────────┐
│  Your App                                        │
│  ┌────────────────────┐  ┌────────────────────┐  │
│  │ Responder Impls    │  │ React Components   │  │
│  │ (Inertia::render)  │◀─│ (pages/admin/...)  │  │
│  └────────────────────┘  └────────────────────┘  │
└──────────────────────────────────────────────────┘
```

Each responder implementation receives a **View Data DTO** from the package. Your job is to map that DTO into Inertia props that your React component understands.

---

## Package Routes

The package registers these routes under a configurable prefix (default: `/backup`):

| Method   | URI                                       | Name                               | Purpose                           |
| -------- | ----------------------------------------- | ---------------------------------- | --------------------------------- |
| `GET`    | `/backups`                                | `backup.backups.index`             | List all backups                  |
| `GET`    | `/backups/{backup}/download`              | `backup.backups.download`          | Generate signed download link     |
| `POST`   | `/perform`                                | `backup.perform.initialize`        | Initialize a backup run           |
| `POST`   | `/perform/start`                          | `backup.perform.start`             | Start the backup (signed)         |
| `GET`    | `/perform/{type}/{uuid}`                  | `backup.perform.show`              | Show the backup terminal (signed) |
| `GET`    | `/destinations`                           | `backup.destinations.index`        | List all destinations             |
| `GET`    | `/destinations/create`                    | `backup.destinations.create`       | Create destination form           |
| `POST`   | `/destinations`                           | `backup.destinations.store`        | Store new destination             |
| `GET`    | `/destinations/{destination}`             | `backup.destinations.show`         | Show/edit destination             |
| `PUT`    | `/destinations/{destination}`             | `backup.destinations.update`       | Update destination                |
| `DELETE` | `/destinations/{destination}`             | `backup.destinations.destroy`      | Delete destination                |
| `POST`   | `/destinations/{destination}/test/initialize` | `backup.destinations.test.initialize` | Initialize a connection test |
| `GET`    | `/destinations/{destination}/test/{uuid}` | `backup.destinations.test.show`    | Show test result (signed)         |
| `POST`   | `/destinations/{destination}/test/start`  | `backup.destinations.test.start`   | Start the test job (signed)       |
| `GET`    | `/monitors`                               | `backup.monitors.index`            | List all backup monitors          |
| `GET`    | `/monitors/create`                        | `backup.monitors.create`           | Create monitor form               |
| `POST`   | `/monitors`                               | `backup.monitors.store`            | Store monitor                     |
| `GET`    | `/monitors/{monitor}/edit`                | `backup.monitors.edit`             | Edit monitor form                 |
| `PUT`    | `/monitors/{monitor}`                     | `backup.monitors.update`           | Update monitor                    |
| `DELETE` | `/monitors/{monitor}`                     | `backup.monitors.destroy`          | Delete monitor                    |
| `GET`    | `/schedules`                              | `backup.schedules.index`           | List all schedules                |
| `GET`    | `/schedules/backup/create`                | `backup.schedules.backup.create`   | Create backup schedule form       |
| `POST`   | `/schedules/backup`                       | `backup.schedules.backup.store`    | Store backup schedule             |
| `GET`    | `/schedules/backup/{schedule}/edit`       | `backup.schedules.backup.edit`     | Edit backup schedule form         |
| `PUT`    | `/schedules/backup/{schedule}`            | `backup.schedules.backup.update`   | Update backup schedule            |
| `DELETE` | `/schedules/backup/{schedule}`            | `backup.schedules.backup.destroy`  | Delete backup schedule            |
| `GET`    | `/schedules/cleanup/create`               | `backup.schedules.cleanup.create`  | Create cleanup schedule form      |
| `POST`   | `/schedules/cleanup`                      | `backup.schedules.cleanup.store`   | Store cleanup schedule            |
| `GET`    | `/schedules/cleanup/{schedule}/edit`      | `backup.schedules.cleanup.edit`    | Edit cleanup schedule form        |
| `PUT`    | `/schedules/cleanup/{schedule}`           | `backup.schedules.cleanup.update`  | Update cleanup schedule           |
| `DELETE` | `/schedules/cleanup/{schedule}`           | `backup.schedules.cleanup.destroy` | Delete cleanup schedule           |
| `GET`    | `/files/{file}`                           | `backup.file`                      | Download a backup file (signed)   |

### Route Configuration

```php
// config/backup-manager.php
return [
    'routes' => [
        'enabled' => true,
        'all' => [
            'middleware' => ['web'],
            'prefix' => '/backup',
            'as' => 'backup.',
        ],
        'management' => [
            'middleware' => ['auth'],
        ],
        'download' => [
            'middleware' => ['signed'],
        ],
    ],
];
```

You can add additional middleware (e.g. `can:manage-backups`) by extending the `management.middleware` array. Each route group also reads its own `prefix`/`as` pair (`backups`, `perform`, `destinations`, `test-destinations`, `monitors`, `schedules`, `files`), so overriding a prefix changes the URL without renaming routes. See [Configuration](Configuration) for the full key list.

---

## Responder Interfaces

The package defines eight responder contracts. You need to implement each one:

### 1. `BackupsUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface BackupsUiResponder
{
    public function renderBackupsList(BackupsListViewData $data);
}
```

**View Data** — `BackupsListViewData`:

- `$data->backups` — `BackupCollection` of backup records

The list route validates `status` (`all` or a `BackupStatus` value) and `query` parameters before calling the responder, so read them from the request if you want to echo the active filters back to the page.

**Example Implementation:**

```php
use Inertia\Inertia;
use SameOldNick\BackupManager\Contracts\Responders\BackupsUiResponder as Contract;
use SameOldNick\BackupManager\DataTransferObjects\Responders\Backups\BackupsListViewData;

class BackupsUiResponder implements Contract
{
    public function renderBackupsList(BackupsListViewData $data)
    {
        return Inertia::render('admin/backup-manager/index', [
            'tab' => 'backups',
            'action' => 'list',
            'backups' => $data->backups,
        ]);
    }
}
```

> **Pagination**: The controller passes the full collection. If you have a large number of backups, slice it with `forPage()` and wrap it in a `LengthAwarePaginator` in the responder, then handle the paginator props in the front-end. The examples here pass the full collection for simplicity.

### 2. `PerformBackupUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface PerformBackupUiResponder
{
    public function renderInitializeBackup(InitializeBackupViewData $data);
    public function renderStartBackup(StartBackupViewData $data);
    public function renderPerformBackup(PerformBackupViewData $data);
}
```

**Key method** — `renderPerformBackup` renders the page where the backup terminal appears:

```php
public function renderPerformBackup(PerformBackupViewData $data)
{
    if (! $data->lease) {
        return back()->with('error', 'The backup job was not found.');
    }

    $startUrl = url()->temporarySignedRoute('backup.perform.start',
        $data->lease->expiresAt, [
            'type' => $data->type,
            'uuid' => $data->uuid,
        ]);

    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'backups',
        'action' => 'list',
        'performing_backup' => [
            'uuid' => $data->uuid,
            'type' => $data->type,
            'start_url' => $startUrl,
        ],
    ]);
}
```

The `renderInitializeBackup` method typically redirects to a signed URL that triggers `renderPerformBackup`:

```php
public function renderInitializeBackup(InitializeBackupViewData $data)
{
    return redirect()->temporarySignedRoute('backup.perform.show',
        $data->lease->expiresAt, [
            'type' => $data->type,
            'uuid' => $data->uuid,
        ]);
}
```

### 3. `SchedulesUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface SchedulesUiResponder
{
    public function renderSchedulesList(SchedulesListViewData $data);
}
```

**View Data** — `SchedulesListViewData`:

- `$data->backupSchedules` — Collection of backup schedules
- `$data->cleanupSchedules` — Collection of cleanup schedules

```php
public function renderSchedulesList(SchedulesListViewData $data)
{
    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'schedules',
        'action' => 'list',
        'backupSchedules' => $data->backupSchedules,
        'cleanupSchedules' => $data->cleanupSchedules,
    ]);
}
```

### 4. `BackupDestinationsUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface BackupDestinationsUiResponder
{
    public function renderBackupDestinationsList(BackupDestinationsListViewData $data);
    public function renderCreateBackupDestination();
    public function renderStoreBackupDestination(StoreBackupDestinationViewData $data);
    public function renderEditBackupDestination(EditBackupDestinationViewData $data);
    public function renderUpdateBackupDestination(UpdateBackupDestinationViewData $data);
    public function renderDestroyBackupDestination(DestroyBackupDestinationViewData $data);
}
```

Destination connection tests are handled by a separate contract (see 7. `BackupDestinationTestUiResponder`).

Key methods:

```php
public function renderBackupDestinationsList(BackupDestinationsListViewData $data)
{
    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'destinations',
        'action' => 'list',
        'destinations' => $data->backupDestinations,
    ]);
}

public function renderCreateBackupDestination()
{
    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'destinations',
        'action' => 'create',
    ]);
}

public function renderEditBackupDestination(EditBackupDestinationViewData $data)
{
    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'destinations',
        'action' => 'edit',
        'destination' => $data->configuration,
        'enabled' => $data->configuration->isEnabled($data->backupConfig),
    ]);
}

```

### 5. `BackupSchedulesUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface BackupSchedulesUiResponder
{
    public function renderCreateBackupSchedule(CreateBackupScheduleViewData $data);
    public function renderStoreBackupSchedule(StoreBackupScheduleViewData $data);
    public function renderEditBackupSchedule(EditBackupScheduleViewData $data);
    public function renderUpdateBackupSchedule(UpdateBackupScheduleViewData $data);
    public function renderDestroyBackupSchedule(DestroyBackupScheduleViewData $data);
}
```

### 6. `CleanupSchedulesUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface CleanupSchedulesUiResponder
{
    public function renderCreateCleanupSchedule(CreateCleanupScheduleViewData $data);
    public function renderStoreCleanupSchedule(StoreCleanupScheduleViewData $data);
    public function renderEditCleanupSchedule(EditCleanupScheduleViewData $data);
    public function renderUpdateCleanupSchedule(UpdateCleanupScheduleViewData $data);
    public function renderDestroyCleanupSchedule(DestroyCleanupScheduleViewData $data);
}
```

### Schedule view data

The schedule responders receive the data they need to render a form, so you do not have to
re-derive it:

| View data                                                       | Fields                                                                                                                                         |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `CreateBackupScheduleViewData`, `CreateCleanupScheduleViewData` | `configurations` — the destinations that can be attached                                                                                       |
| `EditBackupScheduleViewData`, `EditCleanupScheduleViewData`     | `schedule`, `configurations` — the destinations that can be offered, and `selectedDestinationIds` — the ids currently attached to the schedule |

`configurations` on the edit data contains every active destination plus any attached
destination that has since been deactivated, so a deactivated destination that is still
attached stays visible in the picker instead of being silently detached on the next save.
`selectedDestinationIds` is the set to pre-select; do not derive it by filtering
`configurations` on `is_active`, because active destinations that are not attached would be
pre-selected too.

Backup schedules submit the selection as `destination_ids` on the schedule itself, while the
cleanup schedule create and edit screens submit it as a top-level `destination_ids` field.

### Attaching nothing (or keeping what is there)

A schedule does not have to have any destinations. A schedule with none uses the destinations
configured for the app (`backup.destination.disks`) when it runs, which is also what every
schedule created before destination selection existed does. So an empty selection on the create
screen is valid, and sending `destination_ids: []` on update is how an app clears the selection.

The one distinction to get right on the edit screen is absent vs. empty:

| Form sends                | Effect                                                                        |
| ------------------------- | ----------------------------------------------------------------------------- |
| `destination_ids: []`     | Detaches every destination, falling back to the app's configured destinations |
| `destination_ids` omitted | Leaves the current attachments untouched                                      |

Since the edit screen pre-selects `selectedDestinationIds`, a picked-at-least-one form naturally
sends the current set back, and an untouched form should omit the key entirely.

### 7. `BackupDestinationTestUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface BackupDestinationTestUiResponder
{
    public function renderInitializeBackupDestinationTest(InitializeBackupDestinationTestViewData $data);
    public function renderStartBackupDestinationTest(StartBackupDestinationTestViewData $data);
    public function renderShowBackupDestinationTest(ShowBackupDestinationTestViewData $data);
}
```

**View data**

| View data                                 | Fields                                                       |
| ----------------------------------------- | ------------------------------------------------------------ |
| `InitializeBackupDestinationTestViewData` | `configuration`, `uuid`, `lease`                             |
| `StartBackupDestinationTestViewData`      | `configuration`, `uuid`, `lease`                             |
| `ShowBackupDestinationTestViewData`       | `configuration`, `uuid`, `lease` (nullable), `backupConfig`  |

```php
public function renderInitializeBackupDestinationTest(InitializeBackupDestinationTestViewData $data)
{
    return redirect()->temporarySignedRoute('backup.destinations.test.show', $data->lease->expiresAt, [
        'destination' => $data->configuration,
        'uuid' => $data->uuid,
    ]);
}

public function renderStartBackupDestinationTest(StartBackupDestinationTestViewData $data)
{
    return ['message' => 'Backup destination test started.'];
}

public function renderShowBackupDestinationTest(ShowBackupDestinationTestViewData $data)
{
    if (! $data->lease) {
        return redirect()->route('backup.destinations.index')
            ->with('error', 'The destination test channel lease was not found.');
    }

    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'destinations',
        'action' => 'edit',
        'destination' => $data->configuration,
        'enabled' => $data->configuration->isEnabled($data->backupConfig),
        'test' => [
            'uuid' => $data->uuid,
            'start_url' => url()->temporarySignedRoute('backup.destinations.test.start', $data->lease->expiresAt, [
                'destination' => $data->configuration,
            ]),
        ],
    ]);
}
```

Start returns a JSON body rather than a page: the front-end POSTs the `start_url` with `uuid` in the payload, then subscribes to `test-destination.{uuid}` for progress. See [Real-Time Features](#real-time-features).

### 8. `BackupMonitorsUiResponder`

```php
namespace SameOldNick\BackupManager\Contracts\Responders;

interface BackupMonitorsUiResponder
{
    public function renderBackupMonitorsList(BackupMonitorsListViewData $data);
    public function renderCreateBackupMonitor();
    public function renderStoreBackupMonitor(StoreBackupMonitorViewData $data);
    public function renderEditBackupMonitor(EditBackupMonitorViewData $data);
    public function renderUpdateBackupMonitor(UpdateBackupMonitorViewData $data);
    public function renderDestroyBackupMonitor(DestroyBackupMonitorViewData $data);
}
```

**View data**

| View data                                          | Fields                                                       |
| -------------------------------------------------- | ------------------------------------------------------------ |
| `BackupMonitorsListViewData`                       | `backupMonitors` — monitors, each with `filesystemConfigurations` |
| `StoreBackupMonitorViewData`, `UpdateBackupMonitorViewData`, `EditBackupMonitorViewData` | `backupMonitor` |
| `DestroyBackupMonitorViewData`                     | `id`                                                         |

A monitor has `name`, `is_active` (submitted as `enabled`), `maximum_age_in_days`, `maximum_storage_in_megabytes` and attached destinations (`destination_ids`). A `null` threshold skips that health check.

```php
public function renderBackupMonitorsList(BackupMonitorsListViewData $data)
{
    $request = request();

    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'monitors',
        'action' => 'list',
        'monitors' => $data->backupMonitors->load('filesystemConfigurations'),
        'filters' => [
            'active' => $request->has('active') ? $request->boolean('active') : null,
            'query' => $request->query('query', ''),
        ],
    ]);
}

public function renderEditBackupMonitor(EditBackupMonitorViewData $data)
{
    return Inertia::render('admin/backup-manager/index', [
        'tab' => 'monitors',
        'action' => 'edit',
        'monitor' => $data->backupMonitor->load('filesystemConfigurations'),
    ]);
}
```

`renderCreateBackupMonitor()` and `renderEditBackupMonitor()` receive no destination list, so inject `SameOldNick\BackupManager\Services\BackupDestinationsService` into your responder (the scaffolded stub does this) and pass `getBackupDestinations()` as the destination picker options. `store`, `update` and `destroy` normally redirect back with a flash message.

---

## TypeScript Types

Define these types to match the data your responders send:

```typescript
// types.d.ts

export type TabValue = "backups" | "destinations" | "schedules" | "monitors";

// ===== Backup Types =====

export type BackupStatus =
  | "successful"
  | "failed"
  | "file_not_found"
  | "deleted";

export interface FileMeta {
  size: number;
  last_modified: string;
  mime_type: string;
}

export interface File {
  id: string;
  name: string;
  meta: FileMeta;
  file_exists: boolean;
  created_at: string;
  updated_at: string | null;
}

export interface Backup {
  uuid: string;
  status: BackupStatus;
  error_message?: string;
  created_at: string;
  updated_at: string | null;
  deleted_at: string | null;
  file: File | null;
}

// ===== Destination Types =====

export interface BackupDestination {
  id: number;
  name: string;
  slug: string;
  disk_type: "local" | "ftp" | "sftp";
  is_active: boolean;
  root?: string;
  host?: string;
  port?: number;
  auth_type?: "password" | "key";
  username?: string;
}

// ===== Monitor Types =====

export interface BackupMonitor {
  id: number;
  name: string;
  is_active: boolean;
  maximum_age_in_days: number | null;
  maximum_storage_in_megabytes: number | null;
  filesystem_configurations?: BackupDestination[];
  created_at: string;
  updated_at: string | null;
}

// ===== Schedule Types =====

export interface ScheduleShared {
  id: number;
  name: string;
  cron_expression: string;
  next_run: string | null;
  is_active: boolean;
  created_at: string;
  updated_at: string | null;
}

export interface BackupSchedule extends ScheduleShared {
  type: BackupType;
  destination_ids?: number[];
  filesystem_configurations?: BackupDestination[];
}

export interface CleanupSchedule extends ScheduleShared {
  destination_ids?: number[];
  filesystem_configurations?: BackupDestination[];
}

// Backups page props use discriminated union on `action`:
export type BackupBackupsPageProps =
  | { action: "list"; backups: Backup[] }
  | { action: "list"; backups: undefined; performing_backup: PerformingBackup }
  | { action: "show"; backup: Backup };

export interface PerformingBackup {
  uuid: string;
  type: BackupType;
  start_url: string;
}

export type BackupType = "full" | "files" | "databases";

// Destinations page props:
export type BackupDestinationsPageProps =
  | { action: "list"; destinations: BackupDestination[] }
  | { action: "create" }
  | {
      action: "edit";
      destination: BackupDestination;
      enabled: boolean;
      test?: { uuid: string; start_url: string };
    };

// Monitors page props:
export type BackupMonitorsPageProps =
  | {
      action: "list";
      monitors: BackupMonitor[];
      filters: { active: boolean | null; query: string };
    }
  | { action: "create"; destinations: BackupDestination[] }
  | {
      action: "edit";
      monitor: BackupMonitor;
      destinations: BackupDestination[];
    };

// Schedules page props:
export type BackupSchedulesPageProps =
  | {
      action: "list";
      backupSchedules: BackupSchedule[];
      cleanupSchedules: CleanupSchedule[];
    }
  | { action: "create:backup"; destinations: BackupDestination[] }
  | { action: "create:cleanup" }
  | {
      action: "edit:backup";
      schedule: BackupSchedule;
      destinations: BackupDestination[];
    }
  | { action: "edit:cleanup"; schedule: CleanupSchedule };
```

---

## React Component Structure

Here's the recommended file structure:

```
resources/js/pages/admin/backup-manager/
├── index.tsx                          # Main page (tabbed layout)
├── types.d.ts                         # All TypeScript types
├── tabs/
│   ├── backups.tsx                    # Backups tab dispatcher
│   ├── destinations.tsx               # Destinations tab dispatcher
│   ├── schedules.tsx                  # Schedules tab dispatcher
│   └── monitors.tsx                   # Monitors tab dispatcher
├── hooks/
│   ├── use-job.ts                     # WebSocket job monitoring
│   ├── use-process.ts                 # WebSocket process monitoring
│   └── use-xterm.ts                   # xterm.js terminal integration
├── components/
│   ├── shared/
│   │   ├── section-container.tsx      # Page section wrapper
│   │   └── table-container.tsx        # Table wrapper
│   ├── backups/
│   │   ├── constants.ts               # Backup type/status labels
│   │   ├── container.tsx              # Backup list with filters + run actions
│   │   ├── table.tsx                  # Backup table rows
│   │   ├── details/
│   │   │   └── details.tsx            # Backup detail modal
│   │   └── run/
│   │       ├── confirm.tsx            # Confirm backup run dialog
│   │       ├── modal.tsx              # Backup progress modal
│   │       └── terminal.tsx           # xterm.js terminal in modal
│   ├── destinations/
│   │   ├── actions/
│   │   │   ├── constants.ts           # Zod validation schemas
│   │   │   ├── list/
│   │   │   │   ├── container.tsx      # Destination list with filters
│   │   │   │   └── table.tsx          # Destination table rows
│   │   │   ├── create/
│   │   │   │   ├── container.tsx      # Create page wrapper
│   │   │   │   └── form.tsx           # Create form
│   │   │   ├── edit/
│   │   │   │   ├── container.tsx      # Edit page wrapper
│   │   │   │   └── form.tsx           # Edit form
│   │   │   └── test/
│   │   │       └── modal.tsx          # Connection test progress modal
│   │   └── fields/
│   │       ├── main-fields.tsx         # Name, type, enabled fields
│   │       ├── protocol-fields.tsx     # Protocol-specific fields
│   │       ├── local-fields.tsx        # Local root path field
│   │       ├── ftp-fields.tsx          # FTP host/port fields
│   │       ├── sftp-fields.tsx         # SFTP host/port fields
│   │       ├── connection-fields.tsx   # Auth type toggle
│   │       ├── login-fields.tsx        # Username/password fields
│   │       ├── key-fields.tsx          # Private key/passphrase fields
│   │       └── root-field.tsx          # Root path field
│   ├── monitors/
│   │   ├── list/
│   │   │   ├── container.tsx        # Monitor list with active/query filters
│   │   │   └── table.tsx            # Monitor table rows
│   │   └── actions/
│   │       ├── create/
│   │       │   ├── container.tsx
│   │       │   └── form.tsx
│   │       └── edit/
│   │           ├── container.tsx
│   │           └── form.tsx
│   └── schedules/
│       ├── constants.ts               # Zod schemas, cron presets, backup types
│       ├── list/
│       │   ├── container.tsx           # Schedule list with filters
│       │   └── table.tsx              # Combined backup + cleanup schedule table
│       ├── fields/
│       │   ├── backup-schedule-fields.tsx
│       │   ├── cleanup-schedule-fields.tsx
│       │   └── shared/
│       │       ├── destination-selector-field.tsx
│       │       └── cron-expression-field.tsx
│       └── actions/
│           ├── create/
│           │   ├── backup/
│           │   │   ├── container.tsx
│           │   │   └── form.tsx
│           │   └── cleanup/
│           │       ├── container.tsx
│           │       └── form.tsx
│           └── edit/
│               ├── backup/
│               │   ├── container.tsx
│               │   └── form.tsx
│               └── cleanup/
│                   ├── container.tsx
│                   └── form.tsx
```

---

## Main Page: Tabbed Layout

The entry point is a single Inertia page that uses the `tab` prop to determine which tab content to render. All responders render the same page component with different props. Use Inertia's `usePage` hook to read the shared props.

```tsx
// index.tsx
import { Head, Link, router, usePage } from "@inertiajs/react";
import { Bell, ChevronRight } from "lucide-react";
import { Card } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import BackupsTab from "./tabs/backups";
import DestinationsTab from "./tabs/destinations";
import MonitorsTab from "./tabs/monitors";
import SchedulesTab from "./tabs/schedules";
import type { TabValue } from "./types";

const tabRoutes: { value: TabValue; route: () => string; label: string }[] = [
  {
    value: "backups",
    route: () => route("backup.backups.index"),
    label: "Backups",
  },
  {
    value: "destinations",
    route: () => route("backup.destinations.index"),
    label: "Destinations",
  },
  {
    value: "schedules",
    route: () => route("backup.schedules.index"),
    label: "Schedules",
  },
  {
    value: "monitors",
    route: () => route("backup.monitors.index"),
    label: "Monitors",
  },
];

const BackupManager: React.FC = () => {
  const { tab } = usePage<{ tab: TabValue }>().props;

  const handleTabChange = (value: string) => {
    const tabRoute = tabRoutes.find((r) => r.value === value)?.route;
    router.get(
      tabRoute ? tabRoute() : route("backup.backups.index"),
      {},
      { preserveState: true, preserveScroll: true, replace: true },
    );
  };

  return (
    <>
      <Head title="Backup Manager" />

      <div className="flex flex-col gap-4">
        <Card>
          <Tabs
            defaultValue={tab || "backups"}
            value={tab}
            onValueChange={handleTabChange}
          >
            <TabsList>
              <TabsTrigger value="backups">
                <Bell className="h-5 w-5 ltr:mr-2 rtl:ml-2" />
                Backups
              </TabsTrigger>
              <TabsTrigger value="destinations">
                <Bell className="h-5 w-5 ltr:mr-2 rtl:ml-2" />
                Destinations
              </TabsTrigger>
              <TabsTrigger value="schedules">
                <Bell className="h-5 w-5 ltr:mr-2 rtl:ml-2" />
                Schedules
              </TabsTrigger>
              <TabsTrigger value="monitors">
                <Bell className="h-5 w-5 ltr:mr-2 rtl:ml-2" />
                Monitors
              </TabsTrigger>
            </TabsList>
            <TabsContent value="backups">
              <BackupsTab />
            </TabsContent>
            <TabsContent value="destinations">
              <DestinationsTab />
            </TabsContent>
            <TabsContent value="schedules">
              <SchedulesTab />
            </TabsContent>
            <TabsContent value="monitors">
              <MonitorsTab />
            </TabsContent>
          </Tabs>
        </Card>
      </div>
    </>
  );
};

export default BackupManager;
```

Wrap this page in your application layout using Inertia's standard pattern — either via a layout file or by wrapping the component in your own layout component. Inertia resolves the layout based on your `HandleInertiaRequests` middleware or the `Inertia::render()` call.

Each tab is a **dispatcher component** that reads the `action` prop and renders the appropriate sub-component.

### Tab Dispatcher Pattern

Each tab reads the `action` prop from Inertia's shared page props and renders the appropriate sub-component:

```tsx
// tabs/destinations.tsx
import { usePage } from "@inertiajs/react";
import CreateDestinationContainer from "../components/destinations/actions/create/container";
import EditDestinationContainer from "../components/destinations/actions/edit/container";
import DestinationsListContainer from "../components/destinations/actions/list/container";
import type { BackupDestinationsPageProps } from "../types";

const DestinationsTab: React.FC = () => {
  const { props } = usePage<BackupDestinationsPageProps>();
  const { action } = props;

  return (
    <>
      {action === "list" && <DestinationsListContainer />}
      {action === "create" && <CreateDestinationContainer />}
      {action === "edit" && <EditDestinationContainer />}
    </>
  );
};
```

---

## Backups Tab

The Backups tab has three sub-views driven by the `action` prop and the presence of `performing_backup`:

| Condition                                         | Rendered Component                            |
| ------------------------------------------------- | --------------------------------------------- |
| `action === 'list'` + `backups` defined           | Backup list table with filters                |
| `action === 'list'` + `performing_backup` defined | Backup list with the backup-in-progress modal |
| `action === 'show'`                               | Backup detail modal                           |

### Backup List Container

This is the most complex component. It handles:

- Backup data from the server
- Filtering by status (All, Successful, Failed, Deleted)
- Text search with debounced Inertia reload
- "Perform Backup" dropdown to trigger backup runs
- Backup run confirmation dialog → initialize → progress modal

```tsx
// Key flow for performing a backup:
const showConfirmModal = useCallback((type: BackupType) => {
  setBackupStep({ step: "confirm", type });
}, []);

const handleRunClick = useCallback(async (type: BackupType) => {
  try {
    router.post(
      route("backup.perform.initialize"),
      { type },
      { preserveState: true },
    );
  } catch {
    setBackupStep(undefined);
    console.error("Failed to start backup.");
  }
}, []);
```

The component conditionally renders:

1. `BackupRunConfirm` — a dialog asking the user to confirm the backup type
2. `BackupRunModal` — the modal with an xterm.js terminal showing real-time progress

### Backup Run Modal

When `performingBackup` is present, a modal opens showing the backup in progress:

```tsx
// components/backups/run/modal.tsx
<Dialog open={isOpen} onOpenChange={handleRunModalOpenChange}>
  <DialogContent
    className="sm:max-w-4xl"
    closeable={false}
    onInteractOutside={(e) => e.preventDefault()}
    onEscapeKeyDown={(e) => e.preventDefault()}
  >
    <DialogHeader>
      <DialogTitle>{backupTypeLabels[type]}</DialogTitle>
      <DialogDescription>
        Running a backup may take a while. Monitor progress in real-time through
        the terminal below.
      </DialogDescription>
    </DialogHeader>

    <BackupRunTerminal uuid={uuid} type={type} startUrl={startUrl} />

    <DialogFooter>
      <Button variant="outline" onClick={handleRequestClose}>
        Close
      </Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

**Important**: The modal prevents closing via escape key or outside click while the backup is running. A confirmation dialog appears if the user tries to close.

### Backup Detail Modal

Shows full metadata for a backup record: UUID, timestamps, file info (name, size, MIME type), and error messages when present.

---

## Destinations Tab

The Destinations tab has three sub-views:

| `action` | Rendered Component                                   |
| -------- | ---------------------------------------------------- |
| `list`   | Destination list table with search and status filter |
| `create` | Create destination form                              |
| `edit`   | Edit destination form (+ test connection modal)      |

### Destination Form

The form supports three storage types via Zod validation:

| Type    | Required Fields                                                                                      |
| ------- | ---------------------------------------------------------------------------------------------------- |
| `local` | `root` (path)                                                                                        |
| `ftp`   | `host`, `port`, `username`, `password`                                                               |
| `sftp`  | `host`, `port`, auth type (`password` → `username`/`password` or `key` → `private_key`/`passphrase`) |

```typescript
// Validation schema (Zod):
export const destinationBaseObject = z
  .object({
    enabled: z.boolean(),
    name: z.string().min(1).max(255),
    type: z.enum(["local", "ftp", "sftp"]),
    host: z.string().optional(),
    port: z.number().optional(),
    auth_type: z.enum(["password", "key"]).optional(),
    root: z.string().optional(),
    username: z.string().optional(),
    password: z.string().optional(),
    confirm_password: z.string().optional(),
    private_key: z.string().optional(),
    passphrase: z.string().optional(),
  })
  .superRefine((data, ctx) => {
    // Conditional validation based on type
    if (data.type === "local" && !data.root) {
      ctx.addIssue({
        code: "custom",
        message: "Root path required",
        path: ["root"],
      });
    }
    // ... etc
  });
```

### Connection Testing

The edit page supports testing the destination connection:

1. `POST /destinations/{destination}/test/initialize` — the responder redirects to a signed `backup.destinations.test.show` URL
2. The edit page renders with `test: { uuid, start_url }`, and the modal POSTs `start_url` with that `uuid` in the body
3. The backend broadcasts job status updates over `test-destination.{uuid}`, which the modal subscribes to while it shows progress

If the responder cannot find a channel lease, redirect back to the destination list with an error instead of rendering a test modal.

---

## Schedules Tab

The Schedules tab has five sub-views:

| `action`         | Rendered Component                       |
| ---------------- | ---------------------------------------- |
| `list`           | Combined backup + cleanup schedule table |
| `create:backup`  | Create backup schedule form              |
| `create:cleanup` | Create cleanup schedule form             |
| `edit:backup`    | Edit backup schedule form                |
| `edit:cleanup`   | Edit cleanup schedule form               |

### Schedule List

The list combines backup schedules and cleanup schedules in one table, separated by section headers. Each row shows:

- Checkbox for bulk selection
- Schedule name
- Cron expression (with human-readable next run time)
- Next run date (parsed from cron)
- Active/inactive toggle
- Edit/delete actions

### Backup Schedule Form

Fields:

- **Name** — identifier for the schedule
- **Type** — Files Backup, Database Backup, or Full Backup
- **Destinations** — multi-select of configured destinations
- **Active** — enable/disable toggle
- **Cron Expression** — cron expression field with presets (hourly, daily, weekly, monthly, custom)

### Cleanup Schedule Form

Simpler than backup schedules — just:

- **Name**
- **Active** toggle
- **Cron Expression**
- **Destinations** — multi-select of the destinations the cleanup should prune

---

## Monitors Tab

The Monitors tab lists the database-backed monitors and lets the user create, edit and delete them:

| `action` | Rendered Component                              |
| -------- | ----------------------------------------------- |
| `list`   | Monitor list table with `active` / `query` filters |
| `create` | Create monitor form                             |
| `edit`   | Edit monitor form                               |

### Monitor Form

Fields:

- **Name**
- **Enabled** — submitted as `enabled`, stored as `is_active`
- **Destinations** — multi-select of configured destinations (`destination_ids`)
- **Maximum age (days)** — optional; maps to `MaximumAgeInDays`
- **Maximum storage (MB)** — optional; maps to `MaximumStorageInMegabytes`

Leave a threshold empty to skip that health check for the monitor.

### Filters

The list link supports `?active=1|0` and `?query=...`; the responder receives them as `filters.active` and `filters.query` (see `renderBackupMonitorsList()` above).

---

## Real-Time Features

The backup run and destination test features use Laravel Reverb for real-time communication. The backend broadcasts events on WebSocket channels.

### Backup Run Flow

1. User clicks "Perform Backup" → confirmation dialog
2. Frontend POSTs to `backup.perform.initialize`
3. Backend creates a lease and redirects to a signed URL
4. Frontend renders the `BackupRunModal` with the signed `start_url`
5. Frontend POSTs to `start_url` to begin the backup
6. Backend broadcasts on channel `backups.{uuid}`:
   - `.job-status` — `pending` → `started` → `completed` / `failed`
   - `.process-status` — `begin` → `complete`
   - `.process-output` — streaming terminal output lines
7. Frontend renders output in xterm.js terminal

### Destination Test Flow

1. User clicks "Test connection" → the modal POSTs to `backup.destinations.test.initialize`
2. Backend opens a lease and redirects to the signed `backup.destinations.test.show` URL
3. The edit page renders with `test: { uuid, start_url }`
4. Frontend POSTs `start_url` with `{ uuid }` in the body
5. Backend dispatches the test job and broadcasts on `test-destination.{uuid}` using the same `.job-status`, `.process-status` and `.process-output` events as a backup run

### Channel Events

**Job Status Notification:**

```typescript
{
    date_time: string;    // ISO timestamp
    status: 'pending' | 'started' | 'completed' | 'failed';
    extra?: {
        exception?: string;
    };
}
```

**Process Status Notification:**

```typescript
{
  date_time: string;
  status: "begin" | "complete";
}
```

**Process Output Notification:**

```typescript
{
  date_time: string;
  message: string; // A line of terminal output
  newline: boolean; // Whether a newline follows
}
```

---

## Hooks

### `useJob`

Listens for job status updates on a WebSocket channel.

```typescript
// hooks/use-job.ts
import { useEcho } from "@laravel/echo-react";
import { useCallback, useState } from "react";

export type JobStatus = "pending" | "started" | "completed" | "failed";

export interface UseJobOptions {
  channel: string; // e.g., "backups.{uuid}"
}

const useJob = ({ channel }: UseJobOptions) => {
  const [jobStatus, setJobStatus] = useState<JobStatus>("pending");
  const [jobStartedAt, setJobStartedAt] = useState<Date | null>(null);
  const [jobFinishedAt, setJobFinishedAt] = useState<Date | null>(null);
  const [jobLiveStartedAt, setJobLiveStartedAt] = useState<Date | null>(null);

  const jobStatusSubscription = useEcho(
    channel,
    ".job-status",
    (e: { date_time: string; status: JobStatus }) => {
      setJobStatus(e.status);
      // Track timing...
    },
  );

  const unsubscribe = useCallback(() => {
    jobStatusSubscription.leave();
  }, [jobStatusSubscription]);

  return {
    jobStatus,
    jobStartedAt,
    jobFinishedAt,
    jobLiveStartedAt,
    unsubscribe,
  };
};
```

### `useProcess`

Listens for process status and streaming output.

```typescript
// hooks/use-process.ts
export interface UseProcessOptions {
  channel: string;
  onProcessOutput?: (output: string, newline: boolean) => void;
}

const useProcess = ({ channel, onProcessOutput }: UseProcessOptions) => {
  const [processStatus, setProcessStatus] = useState<
    "idle" | "begin" | "complete"
  >("idle");

  const processStatusSubscription = useEcho(
    channel,
    ".process-status",
    (e: { date_time: string; status: "begin" | "complete" }) => {
      setProcessStatus(e.status);
    },
  );

  const processOutputSubscription = useEcho(
    channel,
    ".process-output",
    (e: { date_time: string; message: string; newline: boolean }) => {
      onProcessOutput?.(e.message, e.newline);
    },
  );

  // ... unsubscribe
};
```

### `useXterm`

Manages an xterm.js terminal instance. The terminal is initialized when the container ref is available and disposed on unmount.

```typescript
// hooks/use-xterm.ts
import { Terminal } from "@xterm/xterm";

const useXterm = ({
  containerRef,
}: {
  containerRef: React.RefObject<HTMLElement | null>;
}) => {
  const terminalRef = useRef<Terminal | null>(null);

  const initializeTerminal = useCallback(
    (options?, addons = []) => {
      if (!containerRef?.current) return;
      const terminal = new Terminal(options);
      addons.forEach((addon) => terminal.loadAddon(addon));
      terminal.open(containerRef.current);
      terminalRef.current = terminal;
    },
    [containerRef],
  );

  const disposeTerminal = useCallback(() => {
    terminalRef.current?.dispose();
    terminalRef.current = null;
  }, []);

  return {
    getTerminal: () => terminalRef.current,
    initializeTerminal,
    disposeTerminal,
  };
};
```

### Wiring It All Together in the Terminal Component

```tsx
// components/backups/run/terminal.tsx
import { router } from "@inertiajs/react";
import { useEffect, useRef, useState } from "react";

const BackupRunTerminal = ({
  uuid,
  type,
  startUrl,
}: {
  uuid: string;
  type: BackupType;
  startUrl: string;
}) => {
  const outputRef = useRef<HTMLDivElement>(null);
  const [startError, setStartError] = useState<string | null>(null);

  const { getTerminal, initializeTerminal, disposeTerminal } = useXterm({
    containerRef: outputRef,
  });

  const {
    jobStatus,
    jobStartedAt,
    jobFinishedAt,
    unsubscribe: jobUnsubscribe,
  } = useJob({ channel: `backups.${uuid}` });

  const { processStatus, unsubscribe: processUnsubscribe } = useProcess({
    channel: `backups.${uuid}`,
    onProcessOutput: (nextOutput, newline) => {
      const terminal = getTerminal();
      if (!terminal) return;
      nextOutput.split(/\n/).forEach((line, i, lines) => {
        if (i !== lines.length - 1 || newline) {
          terminal.writeln(line);
        } else {
          terminal.write(line);
        }
      });
    },
  });

  useEffect(() => {
    initializeTerminal();
    return () => {
      jobUnsubscribe();
      processUnsubscribe();
      disposeTerminal();
    };
  }, []);

  // POST to start the backup
  useEffect(() => {
    router.post(
      startUrl,
      {},
      {
        onError: (errors) =>
          setStartError(errors?.message || "Failed to start backup."),
      },
    );
  }, [startUrl]);

  // ... render status message, duration timer, and terminal output div
};
```

---

## Shared Components

### `SectionContainer`

A consistent page section wrapper with optional title, description, and header actions:

```tsx
interface BackupSectionContainerProps {
  title?: string;
  description?: string;
  children: React.ReactNode;
  className?: string;
  headerActions?: React.ReactNode;
}
```

### `TableContainer`

A simple wrapper that provides consistent overflow and background styling for tables:

```tsx
const BackupTableContainer: React.FC<React.HTMLAttributes<HTMLDivElement>> = ({
  children,
  className,
  ...props
}) => (
  <div
    className={cn("overflow-hidden bg-white dark:bg-slate-900", className)}
    {...props}
  >
    {children}
  </div>
);
```

---

## Adding Filtering & Pagination

The examples above pass full collections for simplicity. If you need client-side filtering, you can add it with local state:

```tsx
const [search, setSearch] = useState("");
const filtered = backups.filter((b) =>
  b.file?.name?.toLowerCase().includes(search.toLowerCase()),
);
```

For server-side pagination, build a `LengthAwarePaginator` from the collection (or from your own query) in the responder and handle the paginator props in your component using Inertia's built-in support.

---

## Constants & Labels

### Backup Types

```typescript
export type BackupType = "full" | "files" | "databases";

export const backupTypeLabels: Record<BackupType, string> = {
  full: "Full Backup",
  files: "File Backup",
  databases: "Database Backup",
};
```

### Backup Status

```typescript
export const backupStatusLabels: Record<BackupStatus, string> = {
  successful: "Successful",
  failed: "Failed",
  file_not_found: "File Not Found",
  deleted: "Deleted",
};
```

### Destination Protocols

```typescript
export const protocols = {
  local: "Local",
  ftp: "FTP",
  sftp: "SFTP",
};

export const authTypes = {
  password: "Password",
  key: "Key",
};
```

### Schedule Types

```typescript
export const backupTypes: Record<BackupType, string> = {
  full: "Full Backup",
  files: "Files Backup",
  databases: "Database Backup",
};

export const cronPresets = {
  hourly: { label: "Hourly", value: "0 * * * *" },
  daily: { label: "Daily", value: "0 0 * * *" },
  weekly: { label: "Weekly", value: "0 0 * * 0" },
  monthly: { label: "Monthly", value: "0 0 1 * *" },
};
```

---

## Dependencies

Your React frontend will need these packages:

```json
{
  "@inertiajs/react": "^3.0",
  "@laravel/echo-react": "^1.0",
  "@xterm/xterm": "^5.0",
  "cron-parser": "^4.0",
  "date-fns": "^3.0",
  "laravel-echo": "^1.0",
  "pusher-js": "^8.0",
  "zod": "^3.0",
  "react-hook-form": "^7.0"
}
```

- **`@xterm/xterm`** — Terminal emulator for real-time backup output
- **`cron-parser`** — Parse and display next run times from cron expressions
- **`@laravel/echo-react`** — React hook for Laravel Echo WebSocket subscriptions
- **`zod`** + **`react-hook-form`** — Form validation and management
- **`date-fns`** — Date formatting and duration calculation

---

## Summary

1. **Implement the eight responder interfaces** — each maps a View Data DTO to Inertia props
2. **Build a single tabbed page** — all responders render the same component with `tab` + `action` props
3. **Use discriminated unions** — the `action` prop determines which sub-component renders
4. **Add filtering and pagination as needed** — the examples pass full collections; add client-side filtering or build a paginator in the responder if desired
5. **Real-time features** — use `useEcho` to subscribe to `backups.{uuid}` and `test-destination.{uuid}` for job status, process status, and streaming output
6. **xterm.js** — render backup output in a terminal emulator for a professional feel
