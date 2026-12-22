<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# tempfile

**Temporary files and directories**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Creates files and directories with names that cannot be guessed and are never already in use, in the system's temporary directory or in one the program chooses.

## Features

- Names made from a prefix and 64 random bits from the system
- An existing path is never opened or reused
- Files are returned open and ready for writing

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add tempfile
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `tempfile.temporary` | `ملفات_مؤقتة.مؤقت` | Creating temporary files and directories |

## Notes

- Nothing is deleted automatically; the program removes what it creates.

## License

[MIT](../../LICENSE)
