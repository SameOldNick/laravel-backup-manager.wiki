Welcome to the Laravel Backup Manager wiki!

A database-driven backup management package for Laravel. It centralizes backup and cleanup schedules, stores storage destinations and backup monitors in the database, and extends [Spatie Backup](https://github.com/spatie/laravel-backup) for production workflows.

## Requirements

- PHP 8.4+
- Laravel 12 or 13
- [spatie/laravel-backup](https://github.com/spatie/laravel-backup)

## Pages

| Page | Contents |
| ---- | -------- |
| [Configuration](Configuration) | Package config (`routes`, `channel_leases`, `jobs`, `scheduler`) and the Spatie backup config |
| [Routes](Routes) | Every registered route, route group config keys and broadcasting channels |
| [CLI Commands](CLI-Commands) | `backup-manager:install` options and the responders it scaffolds |
| [Building React UI](Building-React-UI) | Implementing the eight responder contracts with Inertia and React |
| [Troubleshooting](Troubleshooting) | Fixing queue timeouts and schedules that never run |

The package does not ship front-end components. Use the scaffolded responders as a starting point, or see the [demo repository](https://github.com/SameOldNick/laravel-backup-manager-demo) for a working frontend.
