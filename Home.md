This module houses a diverse set of packages. While they may eventually become standalone modules, this transition depends on our capacity to hadnle such workload which is currently beyond our bandwidth.

## Stability

`go.artefactual.dev/tools` is currently in its experimental stage and has not yet reached version 1, indicating that backward-incompatible changes could potentially occur.

## Changelog

- [v0.9.0](https://github.com/artefactual-labs/gotools/compare/v0.8.0...v0.9.0)
- [v0.8.0](https://github.com/artefactual-labs/gotools/compare/v0.7.0...v0.8.0)
- [v0.7.0](https://github.com/artefactual-labs/gotools/compare/v0.6.0...v0.7.0)
- [v0.6.0](https://github.com/artefactual-labs/gotools/compare/v0.5.0...v0.6.0)
- [v0.5.0](https://github.com/artefactual-labs/gotools/compare/v0.4.0...v0.5.0)
- [v0.4.0](https://github.com/artefactual-labs/gotools/compare/v0.3.0...v0.4.0)
- [v0.3.0](https://github.com/artefactual-labs/gotools/compare/v0.2.0...v0.3.0)
- [v0.2.0](https://github.com/artefactual-labs/gotools/compare/v0.1.0...v0.2.0)
- [v0.1.0](https://github.com/artefactual-labs/gotools/compare/3571cd53cb3120de2aaef7fe4ab3485be55100bd...v0.1.0)

## Packages

Please help us identify new candidates!

| Package                              | Description                                          |
|--------------------------------------|------------------------------------------------------|
| [go.artefactual.dev/tools/log]       | Thin logr/zap wrapper.                               |
| [go.artefactual.dev/tools/ref]       | One-liners to deal with pointers and zero values.    |
| [go.artefactual.dev/tools/mockutil]  | Additional helpers for github.com/uber/mock.         |
| [go.artefactual.dev/tools/bucket]    | Go CDK Blob utils (drivers, test utils...).          |
| go.artefactual.dev/tools/fsutil      | E.g. `fsutil.Move`.                                  |
| go.artefactual.dev/tools/httpmw      | HTTP middlewares, e.g. WriteTimeout.                 |
| go.artefactual.dev/tools/auth        | Authentication and authorization helpers.            |
| go.artefactual.dev/tools/watcher     | Filesystem watcher.                                  |
| go.artefactual.dev/tools/amflow      | Archivematica workflow utils.                        |
| [go.artefactual.dev/tools/temporal]  | Temporal utils (logger wrappers, workflow utils...). |
| go.artefactual.dev/tools/transfer    | Archivematica transfer package creator (ambundler)   |
| go.artefactual.dev/tools/bagit       | BagIt utils.                                         |
| go.artefactual.dev/tools/migrate     | Database migration tools                             |

[go.artefactual.dev/tools/log]: https://pkg.go.dev/go.artefactual.dev/tools/log
[go.artefactual.dev/tools/ref]: https://pkg.go.dev/go.artefactual.dev/tools/ref
[go.artefactual.dev/tools/mockutil]: https://pkg.go.dev/go.artefactual.dev/tools/mockutil
[go.artefactual.dev/tools/bucket]: https://pkg.go.dev/go.artefactual.dev/tools/bucket
[go.artefactual.dev/tools/temporal]: https://pkg.go.dev/go.artefactual.dev/tools/temporal