## Requirements

- PHP 8.4+
- Laravel 12 or 13 (`illuminate/contracts: ^12.0||^13.0`)
- [spatie/laravel-backup](https://github.com/spatie/laravel-backup)

Laravel 11 is no longer supported as of `v4.0.0`; applications that cannot upgrade Laravel yet should stay on the `3.x` releases.

## Package Config (`config/backup-manager.php`)

Published via `php artisan vendor:publish --tag=backup-manager-config` (add `--force` to overwrite an existing file). The same publish tags include `backup-manager-migrations` for the package migrations and `backup-manager-translations` for the translations.

The package merges its defaults in `register()`, so an unpublished config file still works — but re-publish it after upgrading so new keys become available.

### Routes

All routes are grouped under a common prefix and middleware stack.

| Key                            | Type     | Default      | Description                                                 |
| ------------------------------ | -------- | ------------ | ----------------------------------------------------------- |
| `routes.enabled`               | `bool`   | `true`       | Enable or disable all backup manager web routes             |
| `routes.all.middleware`        | `array`  | `['web']`    | Middleware applied to every route group                     |
| `routes.all.prefix`            | `string` | `'/backup'`  | URL prefix for all routes                                   |
| `routes.all.as`                | `string` | `'backup.'`  | Route name prefix                                           |
| `routes.management.middleware` | `array`  | `['auth']`   | Extra middleware for management routes (CRUD, perform)      |
| `routes.download.middleware`   | `array`  | `['signed']` | Middleware for file download routes                         |
| `routes.backups`               | `array`  | `prefix: /backups`, `as: backups.`            | Backup list and signed download links |
| `routes.perform`               | `array`  | `prefix: /perform`, `as: perform.`            | Backup run initialization, start and status |
| `routes.destinations`          | `array`  | `prefix: /destinations`, `as: destinations.`  | Destination CRUD |
| `routes.test-destinations`     | `array`  | `prefix: /{destination}/test`, `as: test.`    | Destination connection tests |
| `routes.monitors`              | `array`  | `prefix: /monitors`, `as: monitors.`          | Backup monitor CRUD |
| `routes.schedules`             | `array`  | `prefix: /schedules`, `as: schedules.`        | Backup and cleanup schedules |
| `routes.files`                 | `array`  | `prefix: /files`                              | Signed backup file downloads |

See [Routes](Routes) for the routes each group registers.

### Routes Example

```php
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

### Channel Leases

Real-time broadcasting is authorized with short-lived leases instead of a permanently open channel. Each lease is stored in the application cache, so use a cache store that every server and queue worker shares.

| Key                                  | Default                  | Description                                              |
| ------------------------------------ | ------------------------ | -------------------------------------------------------- |
| `channel_leases.perform_backup.prefix` | `backups`              | Channel name prefix; the UUID is appended                |
| `channel_leases.perform_backup.ttl`    | `180` (minutes)         | How long a backup channel lease stays valid              |
| `channel_leases.test_backup_destination.prefix` | `test-destination` | Channel name prefix for destination tests      |
| `channel_leases.test_backup_destination.ttl`    | `180` (minutes)    | How long a destination test lease stays valid   |

### Database Dumper Extenders

Maps a Spatie database driver to the class used to extend `Spatie\DbDumper`. The package ships a MySQL extender:

```php
'db_dumper_extenders' => [
    'mysql' => SameOldNick\BackupManager\DbDumper\MySqlPHP::class,
],
```

### Jobs

Every backup and cleanup job is dispatched with these options. A `null` value leaves the option unset, so the job uses the queue connection's default.

| Key                        | Environment variable               | Default | Description                                    |
| -------------------------- | ---------------------------------- | ------- | ---------------------------------------------- |
| `jobs.backup.connection`   | `BACKUP_QUEUE_CONNECTION`          | `null`  | Queue connection the backup job is sent to     |
| `jobs.backup.queue`        | `BACKUP_QUEUE_NAME`                | `null`  | Queue the backup job is sent to                |
| `jobs.backup.group`        | `BACKUP_QUEUE_GROUP`               | `null`  | Job group                                      |
| `jobs.backup.delay`        | `BACKUP_QUEUE_DELAY`               | `null`  | Delay in seconds before the job runs           |
| `jobs.backup.middleware`   | `BACKUP_QUEUE_MIDDLEWARE`          | `null`  | Middleware the job is dispatched through       |
| `jobs.backup.after_commit` | `BACKUP_QUEUE_AFTER_COMMIT`        | `null`  | Dispatch only after database transactions commit |
| `jobs.cleanup.*`           | `CLEANUP_QUEUE_*` equivalents      | `null`  | Same options for the cleanup job               |

### Scheduler

`backup_schedules` and `cleanup_schedules` rows are registered on Laravel's scheduler. Registration settings live in the `scheduler` section.

| Key                           | Environment variable          | Default | Description                                                          |
| ----------------------------- | ----------------------------- | ------- | -------------------------------------------------------------------- |
| `scheduler.error_ttl`         | `BACKUP_SCHEDULER_ERROR_TTL`  | `900`   | Seconds before the same registration failure is logged and dispatched again; `0` disables throttling |

`error_ttl` only throttles reporting. A failing schedule does not stop the other schedules from registering, and every failure dispatches `SameOldNick\BackupManager\Events\ScheduleRegistrationFailed`.

#### Event Attributes

`scheduler.attributes` is keyed by schedule type (`backup` and `cleanup`), so each type can be configured independently:

| Key                                           | Environment variable                                    | Default |
| --------------------------------------------- | ------------------------------------------------------- | ------- |
| `attributes.on_one_server.backup`             | `BACKUP_SCHEDULER_BACKUP_ON_ONE_SERVER`                 | `true`  |
| `attributes.on_one_server.cleanup`            | `BACKUP_SCHEDULER_CLEANUP_ON_ONE_SERVER`                | `true`  |
| `attributes.without_overlapping.backup.enabled` | `BACKUP_SCHEDULER_BACKUP_WITHOUT_OVERLAPPING`         | `false` |
| `attributes.without_overlapping.backup.expires_at` | `BACKUP_SCHEDULER_BACKUP_EXPIRES_AT`                | `1440`  |
| `attributes.without_overlapping.backup.release_on_termination_signals` | `BACKUP_SCHEDULER_BACKUP_RELEASE_ON_TERMINATION_SIGNALS` | `true` |
| `attributes.without_overlapping.cleanup.*`    | `BACKUP_SCHEDULER_CLEANUP_*` equivalents                | `false` / `1440` / `true` |
| `attributes.user.backup` / `.cleanup`         | `BACKUP_SCHEDULER_BACKUP_USER` / `..._CLEANUP_USER`     | `null`  |
| `attributes.environments.backup` / `.cleanup` | `BACKUP_SCHEDULER_BACKUP_ENVIRONMENTS` / `..._CLEANUP_ENVIRONMENTS` | `null` |
| `attributes.even_in_maintenance_mode.*`       | `BACKUP_SCHEDULER_BACKUP_EVEN_IN_MAINTENANCE_MODE` / `..._CLEANUP_EVEN_IN_MAINTENANCE_MODE` | `false` |
| `attributes.even_when_paused.*`               | `BACKUP_SCHEDULER_BACKUP_EVEN_WHEN_PAUSED` / `..._CLEANUP_EVEN_WHEN_PAUSED` | `false` |
| `attributes.timezone.*`                       | `BACKUP_SCHEDULER_BACKUP_TIMEZONE` / `..._CLEANUP_TIMEZONE` | `null` |
| `attributes.when.*`                           | — (set a callable in the config file)                   | `null`  |

Notes:

- `on_one_server` and `without_overlapping` use cache locks. Configure a cache store that every server shares, and prefer the `Illuminate\Queue\Middleware\WithoutOverlapping` job middleware for long-running jobs.
- `release_on_termination_signals` only applies on Laravel 13+, which added the option to `withoutOverlapping()`. Laravel 12 accepts and ignores it.
- `even_when_paused` only applies on Laravel 13+, the first version with a pausable scheduler. On Laravel 12 the option is ignored so schedule registration keeps working.
- `environments` accepts a comma-separated environment string (`production,staging`) or an array; values are trimmed and empty entries are dropped.
- `when` takes a closure or invokable class and is resolved through the container with `app()->call()`, so you can type-hint dependencies in it.

## Spatie Backup Config (`config/backup.php`)

This package extends [spatie/laravel-backup](https://spatie.be/docs/laravel-backup) and reads its standard configuration. Most sections are used as-is; the package overrides the following with database-driven values:

- **`destination.disks`** — Replaced with active `FilesystemConfiguration` records from the database. The value in `config/backup.php` is ignored when the database is available.
- **Schedules** — Backup and cleanup schedules are stored in `backup_schedules` and `cleanup_schedules` tables, not in `routes/console.php`.

All other sections in `config/backup.php` apply normally. The package is developed against `spatie/laravel-backup` v10, where the core backup options live under the `backup` key:

### Source

Defines what gets backed up — files and databases.

```php
'backup' => [
    'name' => env('APP_NAME', 'laravel-backup'),

    'source' => [
        'files' => [
            'include' => [base_path()],
            'exclude' => [
                base_path('vendor'),
                base_path('node_modules'),
            ],
            'follow_links' => false,
            'ignore_unreadable_directories' => false,
            'relative_path' => null,
        ],
        'databases' => [
            'mysql',
        ],
    ],
],
```

### Destination

Controls how the zip archive is created and which disks are used. **The `disks` array in this file is overridden at runtime** — active `FilesystemConfiguration` records from the database replace it. The remaining destination settings still apply from the config file.

```php
'backup' => [
    'destination' => [
        'compression_method' => ZipArchive::CM_DEFAULT,
        'compression_level' => 9,
        'filename_prefix' => '',
        'disks' => ['local'],             // ← overridden by database records
        'continue_on_failure' => false,
    ],
],
```

### Database Dump

Controls dump compression, timestamp formatting, filename base, and file extension.

```php
'backup' => [
    'database_dump_compressor' => null,
    'database_dump_file_timestamp_format' => null,
    'database_dump_filename_base' => 'database',
    'database_dump_file_extension' => '',
],
```

### Encryption

```php
'backup' => [
    'password' => env('BACKUP_ARCHIVE_PASSWORD'),
    'encryption' => 'default',  // 'none', 'default', 'aes128', 'aes192', 'aes256'
],
```

### Notifications

Spatie Backup can notify via mail, Slack, etc. on backup/cleanup events:

| Event                                 | Default Channel |
| ------------------------------------- | --------------- |
| `BackupHasFailedNotification`         | `mail`          |
| `BackupWasSuccessfulNotification`     | `mail`          |
| `CleanupHasFailedNotification`        | `mail`          |
| `CleanupWasSuccessfulNotification`    | `mail`          |
| `HealthyBackupWasFoundNotification`   | `mail`          |
| `UnhealthyBackupWasFoundNotification` | `mail`          |

### Monitoring

Spatie's `monitor_backups` list drives `php artisan backup:monitor`. It still applies as-is:

```php
'monitor_backups' => [
    [
        'name' => env('APP_NAME', 'laravel-backup'),
        'disks' => ['local'],
        'health_checks' => [
            \Spatie\Backup\Tasks\Monitor\HealthChecks\MaximumAgeInDays::class => 1,
            \Spatie\Backup\Tasks\Monitor\HealthChecks\MaximumStorageInMegabytes::class => 5000,
        ],
    ],
],
```

In addition, the package stores its own monitors in the `backup_monitors` table. A monitor records:

| Field                         | Description                                                    |
| ----------------------------- | -------------------------------------------------------------- |
| `name`                        | Monitor name                                                   |
| `is_active`                   | Exposed as `enabled` on the form and by `isEnabled()`          |
| `maximum_age_in_days`         | Maps to `MaximumAgeInDays`; `null` skips the check             |
| `maximum_storage_in_megabytes`| Maps to `MaximumStorageInMegabytes`; `null` skips the check    |
| `filesystemConfigurations`    | Destinations the monitor applies to                            |

These monitors are managed through the `backup.monitors.*` routes (see [Routes](Routes)) and are not written back into `config/backup.php`; keep `monitor_backups` in sync if you also run `backup:monitor` from the scheduler.

### Cleanup

Controls how old backups are pruned:

```php
'cleanup' => [
    'strategy' => \Spatie\Backup\Tasks\Cleanup\Strategies\DefaultStrategy::class,
    'default_strategy' => [
        'keep_all_backups_for_days' => 7,
        'keep_daily_backups_for_days' => 16,
        'keep_weekly_backups_for_weeks' => 8,
        'keep_monthly_backups_for_months' => 4,
        'keep_yearly_backups_for_years' => 2,
        'delete_oldest_backups_when_using_more_megabytes_than' => 5000,
    ],
],
```

> See the [Spatie Backup documentation](https://spatie.be/docs/laravel-backup) for all available options.
