Solutions for common issues when using the backup manager.

## Backup Jobs Fail From the Queue Worker Timeout

**Symptom**

A backup job fails — often on larger backups — even though running the backup manually succeeds. The failure typically appears in the queue worker logs as `MaxAttemptsExceededException`, `MaxExceptionsExceededException`, or a job that was terminated mid-run with no PHP exception at all.

**Cause**

Backups are dispatched through Laravel's queue, and Laravel queue workers enforce a **timeout** that kills the process hard when exceeded. Large databases or large file sets routinely run longer than the timeout, so the backup is cut off before it finishes.

**Solution**

Increase the queue worker timeout so that backup jobs can run to completion:

1. Set the worker's `--timeout` in step with `retry_after`. These are two different limits: `--timeout` is how long the worker lets a job run before killing the process, while `retry_after` is how long the queue driver waits before releasing the job back for retry.

   ```bash
   php artisan queue:work --timeout=600
   ```

   > **Important:** `--timeout` must be **less than** `retry_after`, leaving a few seconds of margin. If `--timeout` is _greater_ than `retry_after`, the queue driver releases the job for retry while the original worker is still running it, so the same job executes on two workers at once.

2. Raise `retry_after` in `config/queue.php` for the connection your backups run on. It must be greater than the longest running backup job.

   ```php
   'retry_after' => 660, // 11 minutes
   ```

3. The package dispatches its own `SameOldNick\BackupManager\Jobs\BackupJob` and `CleanupJob` classes, which define no timeout or retry limit of their own — the worker's `--timeout` and the connection's `retry_after` are the only limits. Spatie's `backup.tries`/`retry_delay` and `cleanup.tries`/`retry_delay` settings only apply to Spatie's `backup:run` and `backup:clean` commands, which the scheduler does not use.

### Example: A Worker-Specific Queue

If you run backups on a dedicated queue, apply the longer timeout only to that queue:

```php
// config/queue.php
'backups' => [
    'driver' => 'database',
    'table' => 'jobs',
    'queue' => 'backups',
    'retry_after' => 3600, // 1 hour
],
```

```bash
php artisan queue:work --queue=backups --timeout=3540
```

## Schedules Never Register

**Symptom**

`php artisan schedule:list` does not show a backup or cleanup schedule, or the schedule never runs even though it is active in the database.

**Cause**

A schedule is only registered when it is active and the scheduler can resolve its cron expression and disks. One failing schedule does not stop the others: the failure is logged and `SameOldNick\BackupManager\Events\ScheduleRegistrationFailed` is dispatched with the schedule type, id, name and exception.

Common causes:

- The schedule is inactive (`is_active = false`), so it is never registered.
- The cron expression is invalid and cannot be translated, throwing `InvalidCronExpressionException`.
- The backup schedule has no usable `type`, throwing `InvalidBackupTypeException`.
- Destinations are attached to the schedule but none of them are both active and valid, throwing `NoValidDisksException`. A schedule with no destinations attached is valid — it falls back to the app's configured `backup.destination.disks`.

**Solution**

1. Run `php artisan schedule:list` to confirm the other schedules register, and check the Laravel log for the failure message.
2. Fix the offending schedule (cron expression, type, or attached destinations) in your admin UI or database.
3. While debugging, set `BACKUP_SCHEDULER_ERROR_TTL=0` so repeated failures log immediately. By default the same schedule and exception type is only reported once every `scheduler.error_ttl` seconds (900 by default), so the log can look stale.
4. If you need to react to failures, listen for `SameOldNick\BackupManager\Events\ScheduleRegistrationFailed` instead of parsing logs — it is throttled by the same TTL.

## `even_when_paused` Has No Effect

Laravel 12 has no pausable scheduler, so `evenWhenPaused()` does not exist there. The package only calls it when the scheduled event supports it: on Laravel 12 the option is ignored instead of aborting schedule registration. On Laravel 13+ it applies normally.

## Backup or Cleanup Jobs Fail With `NoValidDisksException`

`NoValidDisksException` is thrown when a run is given an explicitly empty disk list. The scheduler does not dispatch such a run — it skips the schedule and reports a registration failure instead — so this usually comes from calling `PerformBackupService::dispatchBackupJob()` (or a cleanup job) with `disks: []` yourself. Pass `null` to use the app's configured destinations, or a non-empty list of disk names.

## A Destination Test Will Not Start

The destination test endpoints return specific status codes:

| Status | Meaning                                                                 |
| ------ | ----------------------------------------------------------------------- |
| `409`  | A test is already running for that destination and UUID                 |
| `403`  | The channel lease belongs to another user                               |
| `404`  | The channel lease is missing or has expired                             |

Leases live in the application cache, so a queue worker on another host must share the cache store. They expire after `channel_leases.test_backup_destination.ttl` minutes (180 by default). Remember that `POST /destinations/{destination}/test/start` expects `uuid` in the request body.

## Composer Cannot Resolve `laravel/framework` For Laravel 11

Version `4.0.0` dropped Laravel 11 support (`illuminate/contracts: ^12.0||^13.0`). If the application is still on Laravel 11, allow the `3.x` releases of this package, or upgrade Laravel first.
