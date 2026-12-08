# PHP binaries

A fork of [NativePHP php-bin](https://github.com/NativePHP/php-bin) that builds static PHP binaries with
[`static-php-cli`](https://static-php.dev) for two tools. Each one has its own workflow and its own releases, and
neither touches the other's.

| | Micro SAPI | Desktop (CLI SAPI) |
|---|---|---|
| For | [PHPacker](https://github.com/phpacker/phpacker) (`phpacker.json`: `"repository": "coyotito-mx/php-bin"`) | NativePHP Desktop apps (`NATIVEPHP_PHP_BINARY_PATH`) |
| Workflow | `build-php-micro.yml` | `build-php-desktop.yml` |
| PHP | 8.4 and 8.5 | 8.5 |
| Platforms | macOS arm64 (macOS 15 or later) | macOS arm64 (macOS 15 or later) |
| Extensions | [`php-extensions.txt`](php-extensions.txt) | [`desktop/php-extensions.txt`](desktop/php-extensions.txt): NativePHP's defaults plus `posix` and `pcntl` |
| Output | `bin/<os>/<arch>/php-<version>.zip` (`micro.sfx`) and `bin/versions.json`, committed to `main` | `php-8.5.zip` (the `php` binary) and its `.sha256`, attached to the release |
| Release | `v0.0.x`, marked as latest | `desktop-php-<version>`, never latest |

## How they run

Both run on the first three days of every month (desktop at 00:00 UTC, micro at 03:00 UTC) and by hand from the
Actions tab. Each one first reads the latest PHP releases from php.net and stops if it has already built them, so a
month without new PHP versions publishes nothing, and days 2 and 3 only build if day 1 failed (GitHub sometimes has
no macOS runner free). Each run also enables its own workflow again, so GitHub does not disable the
schedule after 60 days without commits.

- **Micro SAPI.** Builds every PHP version for macOS arm64 on macOS 15 and runs each binary there, with a script
  appended as PHPacker does. Then it commits the binaries to `bin/`
  through one pull request that it merges itself (`main` only takes pull requests) and publishes the next `v0.0.x` as
  the latest release. PHPacker downloads the source of the latest release and takes the zips in `bin/`. If one build or
  test fails, nothing is committed or published.
- **Desktop.** Builds PHP 8.5, runs it on macOS 15 arm64 to check its version and that it has `posix` and `pcntl`, and
  publishes `desktop-php-<version>` with the binary and its SHA-256 (also in the release notes). An app downloads
  `php-8.5.zip` from the release it pins, checks the SHA-256 and places it at `<binary path>/mac/arm64/php-8.5.zip`. To
  build the same PHP version again (for example, after changing the extensions), delete its release and tag first; any
  app pinned to the old checksum will need the new one.

Desktop releases must never be marked as latest: PHPacker would download them instead of the micro SAPI ones.

## Credits

- [Marcel Pociot](https://github.com/mpociot)
- [Simon Hamp](https://github.com/simonhamp)
- [Willem Leuverink](https://github.com/gwleuverink)
- [All Contributors](../../contributors)

## License

This repository is simply a redistribution of PHP. As such its use and further distribution is subject to the various
license agreements found in [the licenses](license-files/)
