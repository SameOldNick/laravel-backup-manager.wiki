All routes are prefixed with `/backup` and namespaced under `backup.` by default. See [Configuration](Configuration) to customize the prefix, the name prefix, the middleware and the prefix of each route group.

## Route Groups

| Group      | Middleware     | Purpose                                                        |
| ---------- | -------------- | -------------------------------------------------------------- |
| Management | `web` + `auth` | CRUD operations, running backups, viewing schedules and monitors |
| Download   | `signed`       | Secure file downloads with signed URLs                         |

### Route Group Configuration

Each group reads its own key from `config/backup-manager.php` → `routes`, so you can change a prefix without touching the others:

| Key                         | Default                                     |
| --------------------------- | ------------------------------------------- |
| `routes.all`                | `prefix: /backup`, `as: backup.`, `web`     |
| `routes.management`         | `auth` middleware                           |
| `routes.download`           | `signed` middleware                         |
| `routes.backups`            | `prefix: /backups`, `as: backups.`          |
| `routes.perform`            | `prefix: /perform`, `as: perform.`          |
| `routes.destinations`       | `prefix: /destinations`, `as: destinations.` |
| `routes.test-destinations`  | `prefix: /{destination}/test`, `as: test.`  |
| `routes.monitors`           | `prefix: /monitors`, `as: monitors.`        |
| `routes.schedules`          | `prefix: /schedules`, `as: schedules.`      |
| `routes.files`              | `prefix: /files`                            |

## Backups

| Method | URI                          | Name                      | Controller                              | Description                                      |
| ------ | ---------------------------- | ------------------------- | --------------------------------------- | ------------------------------------------------ |
| `GET`  | `/backups`                   | `backup.backups.index`    | `BackupController@index`                | List all backups                                 |
| `GET`  | `/backups/{backup}/download` | `backup.backups.download` | `BackupController@generateDownloadLink` | Generate a signed download link for a backup zip |

## Performing Backups

| Method | URI                      | Name                        | Middleware | Controller                           | Description                                          |
| ------ | ------------------------ | --------------------------- | ---------- | ------------------------------------ | ---------------------------------------------------- |
| `POST` | `/perform`               | `backup.perform.initialize` | —          | `PerformBackupController@initialize` | Initialize a backup run, returns a UUID              |
| `POST` | `/perform/start`         | `backup.perform.start`      | `signed`   | `PerformBackupController@start`      | Start the backup job (signed to prevent CSRF replay) |
| `GET`  | `/perform/{type}/{uuid}` | `backup.perform.show`       | `signed`   | `PerformBackupController@show`       | Poll for backup run status                           |

The `{type}` parameter accepts: `full`, `files`, `databases`. The `initialize` and `start` endpoints also accept the legacy `only_files` and `only_databases` aliases in the request body, but the `show` URL only routes the three current values.

### Backup Flow

1. `POST /perform` — sends `type` (`full`, `files` or `databases`), initializes a channel lease and returns a redirect to a signed URL
2. `POST /perform/start` — dispatches the backup job and opens a broadcasting channel; the signed URL expects `type` and `uuid` in the request body
3. `GET /perform/{type}/{uuid}` — called by the front-end to check completion status and start the run

Starting the same run twice returns `409`; a lease that does not belong to the current user returns `403`, and a missing lease returns `404`.

## Destinations

| Method   | URI                                       | Name                              | Controller                                    | Description                   |
| -------- | ----------------------------------------- | --------------------------------- | --------------------------------------------- | ----------------------------- |
| `GET`    | `/destinations`                           | `backup.destinations.index`       | `BackupDestinationsController@index`          | List all storage destinations |
| `GET`    | `/destinations/create`                    | `backup.destinations.create`      | `BackupDestinationsController@create`         | Show create form              |
| `POST`   | `/destinations`                           | `backup.destinations.store`       | `BackupDestinationsController@store`          | Store a new destination       |
| `GET`    | `/destinations/{destination}`             | `backup.destinations.show`        | `BackupDestinationsController@show`           | Show a single destination     |
| `PUT`    | `/destinations/{destination}`             | `backup.destinations.update`      | `BackupDestinationsController@update`         | Update a destination          |
| `DELETE` | `/destinations/{destination}`             | `backup.destinations.destroy`     | `BackupDestinationsController@destroy`        | Delete a destination          |
| `POST`   | `/destinations/{destination}/test/initialize` | `backup.destinations.test.initialize` | `BackupDestinationTestController@initialize` | Open a test lease and redirect to a signed URL |
| `POST`   | `/destinations/{destination}/test/start`      | `backup.destinations.test.start`      | `BackupDestinationTestController@start`      | Dispatch the test job (signed)                 |
| `GET`    | `/destinations/{destination}/test/{uuid}`     | `backup.destinations.test.show`       | `BackupDestinationTestController@show`       | Render the test result page (signed)           |

### Destination Test Flow

1. `POST /destinations/{destination}/test/initialize` — opens a lease on the `test-destination.{uuid}` channel and redirects to a signed result URL
2. `GET /destinations/{destination}/test/{uuid}` — renders the edit screen with the test UUID and a signed `start_url`
3. `POST /destinations/{destination}/test/start` — sends `uuid` in the request body, dispatches the test job, and returns `{ "message": "..." }`

Starting the same test twice returns `409`; an unauthorized lease returns `403`, and a missing lease returns `404`.

## Backup Monitors

| Method   | URI                      | Name                    | Controller                       | Description               |
| -------- | ------------------------ | ----------------------- | -------------------------------- | ------------------------- |
| `GET`    | `/monitors`              | `backup.monitors.index` | `BackupMonitorController@index`  | List all backup monitors  |
| `GET`    | `/monitors/create`       | `backup.monitors.create`| `BackupMonitorController@create` | Show create form          |
| `POST`   | `/monitors`              | `backup.monitors.store` | `BackupMonitorController@store`  | Store a new monitor       |
| `GET`    | `/monitors/{monitor}/edit` | `backup.monitors.edit`| `BackupMonitorController@edit`   | Show edit form            |
| `PUT`    | `/monitors/{monitor}`    | `backup.monitors.update`| `BackupMonitorController@update` | Update a monitor          |
| `DELETE` | `/monitors/{monitor}`    | `backup.monitors.destroy`| `BackupMonitorController@destroy`| Delete a monitor          |

The monitor index accepts `active` (boolean) and `query` (name search) query parameters. Monitor forms submit `name`, `enabled`, `maximum_age_in_days`, `maximum_storage_in_megabytes` and `destination_ids`.

## Schedules

| Method | URI          | Name                     | Controller                 | Description                           |
| ------ | ------------ | ------------------------ | -------------------------- | ------------------------------------- |
| `GET`  | `/schedules` | `backup.schedules.index` | `ScheduleController@index` | View all backup and cleanup schedules |

### Backup Schedules

| Method   | URI                                 | Name                              | Controller                         | Description                 |
| -------- | ----------------------------------- | --------------------------------- | ---------------------------------- | --------------------------- |
| `GET`    | `/schedules/backup/create`          | `backup.schedules.backup.create`  | `BackupScheduleController@create`  | Show create form            |
| `POST`   | `/schedules/backup`                 | `backup.schedules.backup.store`   | `BackupScheduleController@store`   | Store a new backup schedule |
| `GET`    | `/schedules/backup/{schedule}/edit` | `backup.schedules.backup.edit`    | `BackupScheduleController@edit`    | Show edit form              |
| `PUT`    | `/schedules/backup/{schedule}`      | `backup.schedules.backup.update`  | `BackupScheduleController@update`  | Update a backup schedule    |
| `DELETE` | `/schedules/backup/{schedule}`      | `backup.schedules.backup.destroy` | `BackupScheduleController@destroy` | Delete a backup schedule    |

### Cleanup Schedules

| Method   | URI                                  | Name                               | Controller                          | Description                  |
| -------- | ------------------------------------ | ---------------------------------- | ----------------------------------- | ---------------------------- |
| `GET`    | `/schedules/cleanup/create`          | `backup.schedules.cleanup.create`  | `CleanupScheduleController@create`  | Show create form             |
| `POST`   | `/schedules/cleanup`                 | `backup.schedules.cleanup.store`   | `CleanupScheduleController@store`   | Store a new cleanup schedule |
| `GET`    | `/schedules/cleanup/{schedule}/edit` | `backup.schedules.cleanup.edit`    | `CleanupScheduleController@edit`    | Show edit form               |
| `PUT`    | `/schedules/cleanup/{schedule}`      | `backup.schedules.cleanup.update`  | `CleanupScheduleController@update`  | Update a cleanup schedule    |
| `DELETE` | `/schedules/cleanup/{schedule}`      | `backup.schedules.cleanup.destroy` | `CleanupScheduleController@destroy` | Delete a cleanup schedule    |

## File Downloads

| Method | URI             | Name          | Middleware | Controller                      | Description                        |
| ------ | --------------- | ------------- | ---------- | ------------------------------- | ---------------------------------- |
| `GET`  | `/files/{file}` | `backup.file` | `signed`   | `BackupFileController@retrieve` | Download an individual backup file |

## Broadcasting

| Channel                  | Purpose                                                    |
| ------------------------ | ---------------------------------------------------------- |
| `backups.{uuid}`         | Real-time backup run progress (private channel)            |
| `test-destination.{uuid}`| Real-time destination test progress (private channel)      |

Both channels broadcast the same notifications:

| Event              | Payload                                                            |
| ------------------ | ------------------------------------------------------------------ |
| `.job-status`      | `date_time`, `status` (`pending`, `started`, `completed`, `failed`), optional `extra.exception` |
| `.process-status`  | `date_time`, `status` (`begin`, `complete`)                        |
| `.process-output`  | `date_time`, `message`, `newline`                                  |

Channel names come from the `channel_leases` config: `perform_backup.prefix` (`backups`) and `test_backup_destination.prefix` (`test-destination`). Leases are stored in the application cache by `ChannelAccessManager` and stay valid for the configured `ttl` (180 minutes by default), so a cache store shared by all servers is required when broadcasting from a queue worker on another host.

The channel authenticators are registered at runtime, so they keep working when routes are cached with `php artisan optimize`.
