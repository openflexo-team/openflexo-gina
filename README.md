# openflexo-gina — GINA technology adapter

**Status:** Retired <!-- same as TA-CATALOG.md --> — removed from the platform in 3.0 (2026-11-27). The user interface of a VirtualModel is now a `.fib` /
`.inspector` stored in its `.fml` directory; this repository is kept for the 2.99 branches.

Let a VirtualModel federate a GINA user interface component (.fib), up to 2.99.

| | |
|---|---|
| Technology | GINA user interface components (.fib) |
| Libraries | none |
| Family | `DOC` · `—` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `GINAFIBComponentResourceFactory` (.fib) |
| Test resource center | `http://openflexo.org/gina-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `FIBComponentModelSlot` | `FIBComponent` | `FIBComponentRole` | `ConfigureGINAFIBComponent` | — |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `gina-ta` | adapter, model slots, resources, domain model, dictionaries |
| `gina-ta-ui` | controller, icons, module views, inspectors |
| `gina-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-gina:gina-ta:cleanTest :openflexo-gina:gina-ta:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`GINATA-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`GINATA-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-gina/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
