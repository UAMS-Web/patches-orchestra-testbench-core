# uams-web/patches-orchestra-testbench-core

Patches that UAMS-Web repositories apply to [`orchestra/testbench-core`](https://github.com/orchestral/testbench-core) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

This package pins `orchestra/testbench-core` to exactly `11.6.2` and carries no patch against it. That release names the service and package manifests per parallel worker (`orchestral/testbench-core#449`) for a suite that requires `orchestra/pest-plugin-testbench`, which sets `LARAVEL_PARALLEL_TESTING` when `--parallel` or `-p` is passed. The `laravel/framework` patch is written against `v13.42.0`; the package requires `^13.42.0`, and the patch fails to apply if a later release changes the code it touches.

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


- **`laravel-facade-stub-rename.patch`** (`laravel/framework`): Stop parallel workers failing on a real-time facade stub. `AliasLoader::ensureFacadeExists()` writes each stub to a temporary file and renames it over the shared `storage/framework/cache/facade-{hash}.php`; on Windows the rename fails when another worker has the destination open, failing whichever test resolved the facade. Every worker writes identical content, so the patch deletes its temporary file and uses the stub that now exists, and throws only if there is none.

Each description names the ticket that tracks its retirement, where there is one.

## Versioning and verifying

How a change to the package is numbered is on the wiki's [Versioning](https://github.com/UAMS-Web/patches-orchestra-testbench-core/wiki/Versioning) page, and how to apply the set to its upstream releases by hand is [Verifying the patch set](https://github.com/UAMS-Web/patches-orchestra-testbench-core/wiki/Verifying-the-patch-set).

## License

MIT, see [`LICENSE`](LICENSE). The patches modify `orchestra/testbench-core`, which is also MIT licensed.
