# uams-web/patches-orchestra-testbench-core

Patches that UAMS-Web repositories apply to [`orchestra/testbench-core`](https://github.com/orchestral/testbench-core) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

This package pins `orchestra/testbench-core` to exactly `11.6.0`. Every `orchestra/testbench-core` patch is written against that release. The `laravel/framework` patch is written against `v13.42.0`; the package requires `^13.42.0`, and the patch fails to apply if a later release changes the code it touches.

The [wiki](https://github.com/UAMS-Web/patches-orchestra-testbench-core/wiki) holds the reference for the patch set, versioning, verification and troubleshooting.

## Install

This package is read from GitHub with a `vcs` repository, not from Packagist. The consumer's root `composer.json` lists it (Composer reads `repositories` only from the root project):

```json
"repositories": [
  { "type": "vcs", "url": "https://github.com/UAMS-Web/patches-orchestra-testbench-core.git" }
]
```

An application requires it in `require` (the plugin applies a dependency's patches only from `packages` in `composer.lock`):

```bash
composer require --no-plugins uams-web/patches-orchestra-testbench-core:^1.0
```

A package that another repository installs (an add-on) requires it with `--dev` and lists the patch files in its own root `patches.json`. The full procedure, including `composer patches-relock` and `composer patches-repatch`, is the `upstream-patch-lifecycle` skill's *Moving a consumer to the package*.

Patch paths are relative to the consumer's root and start `vendor/uams-web/patches-orchestra-testbench-core/patches/`, so a consumer with a non-default `vendor-dir` is not covered.

## Patches

Applied in this order, which is the order in `composer.json`. A later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

- **`testbench-parallel-services-manifest.patch`**: Give each parallel test worker its own service manifest. Every worker boots the same Testbench skeleton and rewrites its `bootstrap/cache/services.php`; on Windows, replacing a file another process has open fails with "Access is denied", failing whichever test was booting. Testbench names the package manifest per worker (`test_{token}_packages.php`), and the second patch below makes that apply under Pest; this names the service manifest the same way (`test_{token}_services.php`) when a parallel run has no `APP_SERVICES_CACHE` of its own. A parallel run is recognised by the worker token (`ParallelTesting::token()`), not by Testbench's `in_parallel_testing()`: Pest skips its own Laravel parallel handler when Testbench is installed, so a package's workers lack `LARAVEL_PARALLEL_TESTING` and `in_parallel_testing()` is false there, unless the suite requires `orchestra/pest-plugin-testbench`, whose `ParallelPlugin` sets the variable when `--parallel` or `-p` is passed. Serial runs keep the default path. A consumer that sets `APP_SERVICES_CACHE` itself keeps its value, so its own override can be removed after this package is adopted. Upstream offer: UAMS-Web/aether-multisite-forms#98.

  When this patch retires: measured on Windows 11 (PHP 8.4.27, Pest 5.3.7, plugin v5.1.0, 12 workers, cold cache, UAMS-Web/patches-orchestra-testbench-core#32), a suite that requires the plugin gets a per-worker `test_{token}_services.php` on `orchestra/testbench-core` 11.6.2 or later and not on 11.6.0, because the release that names the service manifest per worker from `in_parallel_testing()` is 11.6.2 (`orchestral/testbench-core#449`). So this patch retires when consumers require the plugin and this package's `orchestra/testbench-core` pin moves from 11.6.0 to 11.6.2 or later. The plugin needs PHP 8.4, `pestphp/pest` 5 and `orchestra/testbench` 11. Not measured: a real suite, platforms other than Windows 11, the plugin's Pest 4 line, and this patch on 11.6.2.
- **`testbench-parallel-packages-manifest.patch`**: Make Testbench's own per-worker package manifest (`test_{token}_packages.php`) apply under Pest. It is chosen with `in_parallel_testing()`, which is false in the workers of a package suite that does not require `orchestra/pest-plugin-testbench` (see the first patch), so every worker shared `bootstrap/cache/packages.php` and a cold run on Windows could fail with "Access is denied" (`orchestral/testbench-core#447`). The patch chooses the name from the worker token. Serial runs keep the default path.

  When this patch retires: measured in UAMS-Web/patches-orchestra-testbench-core#32 (same platform and versions as above), a suite that requires the plugin gets a per-worker `test_{token}_packages.php` on `orchestra/testbench-core` 11.6.0 and on 11.6.2. So this patch retires when consumers require the plugin; unlike the first patch, it does not wait for the pin to move. Not measured: a real suite, platforms other than Windows 11, and the plugin's Pest 4 line.
- **`laravel-facade-stub-rename.patch`** (`laravel/framework`): Stop parallel workers failing on a real-time facade stub. `AliasLoader::ensureFacadeExists()` writes each stub to a temporary file and renames it over the shared `storage/framework/cache/facade-{hash}.php`; on Windows the rename fails when another worker has the destination open, failing whichever test resolved the facade. Every worker writes identical content, so the patch deletes its temporary file and uses the stub that now exists, and throws only if there is none.

Each description names the ticket that tracks its retirement, where there is one.

## Versioning and verifying

How a change to the package is numbered is on the wiki's [Versioning](https://github.com/UAMS-Web/patches-orchestra-testbench-core/wiki/Versioning) page, and how to apply the set to its upstream releases by hand is [Verifying the patch set](https://github.com/UAMS-Web/patches-orchestra-testbench-core/wiki/Verifying-the-patch-set).

## License

MIT, see [`LICENSE`](LICENSE). The patches modify `orchestra/testbench-core`, which is also MIT licensed.
