The package registers one Artisan command. Run these from an application that requires `sameoldnick/laravel-backup-manager` on PHP 8.4+ and Laravel 12 or 13.

## `backup-manager:install`

Scaffolds stack-specific responder classes and a service provider into the host application so each app owns its UI implementation.

```bash
php artisan backup-manager:install --stack=inertia
```

### Options

| Option                | Description                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `--stack=`            | Responder stack preset: `inertia` or `custom`. If omitted you are prompted interactively; in `--no-interaction` runs the first stack (`inertia`) is used. |
| `--path=`             | Destination directory for generated classes. Defaults to `app/BackupManager`. Accepts paths relative to `base_path()` or absolute paths. |
| `--app-namespace=`    | Root namespace for generated classes. Defaults to the application's namespace (e.g. `App\`).                                             |
| `--force`             | Overwrite existing files without prompting.                                                                                              |
| `--skip-provider`     | Skip generating `App\Providers\BackupManagerServiceProvider`. Use this if you already have one or want to bind interfaces manually.      |
| `--skip-registration` | Skip auto-registering the provider in `bootstrap/providers.php`. You will need to register it manually.                                  |

### What It Generates

The command copies stub files from the package's `resources/stubs/` directory into your application, applying namespace transformations.

#### Inertia Stack (`--stack=inertia`)

Generates Inertia.js responder classes that return page-level props:

| File                                                | Purpose                                                   |
| --------------------------------------------------- | --------------------------------------------------------- |
| `Responders/BackupDestinationsUiResponder.php`      | List, create, edit, and delete storage destinations       |
| `Responders/BackupDestinationTestUiResponder.php`   | Initialize, start, and show destination connection tests  |
| `Responders/BackupMonitorsUiResponder.php`          | Manage backup monitors                                    |
| `Responders/BackupSchedulesUiResponder.php`         | Manage backup schedules                                   |
| `Responders/BackupsUiResponder.php`                 | List and download backups                                 |
| `Responders/PerformBackupUiResponder.php`           | Initialize and monitor backup runs                        |
| `Responders/CleanupSchedulesUiResponder.php`        | Manage cleanup schedules                                  |
| `Responders/SchedulesUiResponder.php`               | View all schedules                                        |

The Inertia responders are working examples: they render Inertia pages with the props a React frontend needs. The destination test responder owns `backup.destinations.test.*`, which is separate from destination CRUD.

#### Custom Stack (`--stack=custom`)

Generates the same eight responder classes with empty method bodies for you to implement.

#### Service Provider

Unless `--skip-provider` is used, generates `App\Providers\BackupManagerServiceProvider` that binds each responder contract to its implementation.

### Namespace Transformation

All stub files use the placeholder namespace `VendorName\`. During scaffolding, this is replaced with your application's namespace (or the value of `--app-namespace`).

```php
// Stub
namespace VendorName\BackupManager\Responders;

// After scaffolding (default)
namespace App\BackupManager\Responders;

// After scaffolding with --app-namespace=Acme\Blog
namespace Acme\Blog\BackupManager\Responders;
```

### Bootstrap Registration

By default, the command appends `App\Providers\BackupManagerServiceProvider::class` to `bootstrap/providers.php`. It will not duplicate an existing entry. Use `--skip-registration` to disable this behavior.

### Example: Custom Path

```bash
php artisan backup-manager:install --stack=inertia --path=app/Http/BackupManager
```

### Example: Non-Interactive

```bash
php artisan backup-manager:install --stack=inertia --force --no-interaction
```
