# PHPacker binaries

This is a fork of [NativePHP php-bin](https://github.com/NativePHP/php-bin) targeting the [micro SAPI](https://github.com/easysoft/phpmicro)

## Installation

You can install the package via Composer:

```shell
composer require phpacker/php-bin
```

## Building

PHPacker uses [`static-php-cli`](https://static-php.dev) to build minimal, statically-linked, self-contained PHP
executables for each platform. This fork specifically outputs binaries targeting the micro SAPI.

They are automatically built weekly to get the latest versions of PHP near enough as soon as they become available.

[Check here](https://github.com/phpacker/php-bin/blob/main/php-extensions.txt) for the definitive list of
extensions that are compiled in.

## Desktop binaries

Besides the micro SAPI builds, `build-php-desktop.yml` builds the PHP command line binary (CLI SAPI) that NativePHP
Desktop apps bundle through `NATIVEPHP_PHP_BINARY_PATH`. It does not touch `bin/` nor the micro SAPI workflow.

- Only macOS on Apple silicon (arm64), macOS 15 or later, and PHP 8.5.
- The extensions in [`desktop/php-extensions.txt`](desktop/php-extensions.txt): NativePHP's defaults plus `posix` and
  `pcntl`.
- It runs on the first day of every month and by hand. It reads the latest PHP 8.5 release from php.net and, if it has
  no release yet, builds it and publishes the release `desktop-php-<version>` with `php-8.5.zip` (the binary, named
  `php`, as NativePHP expects), `php-8.5.zip.sha256` (also in the release notes), `licenses.zip`,
  `build-extensions.json` and `build-libraries.json`.
- These releases are never marked as latest, so PHPacker keeps getting the micro SAPI ones.
- To build the same PHP version again (for example, after changing the extensions), delete its release and tag first.
  Any app pinned to the old checksum will need the new one.

An app downloads `php-8.5.zip` from the release it pins, checks its SHA-256 and places it at
`<binary path>/mac/arm64/php-8.5.zip`.

## Credits

- [Marcel Pociot](https://github.com/mpociot)
- [Simon Hamp](https://github.com/simonhamp)
- [Willem Leuverink](https://github.com/gwleuverink)
- [All Contributors](../../contributors)

## License

This repository is simply a redistribution of PHP. As such its use and further distribution is subject to the various
license agreements found in [the licenses](license-files/)
