# datenwerk

A small SQLite database utility built on the
[zeichenwerk](https://github.com/tekugo/zeichenwerk) TUI framework.
Lists tables, runs ad-hoc SQL from a built-in editor, and displays
results in a table widget.

## Install

```sh
go install github.com/tekugo/datenwerk@latest
```

## Run

Point it at a `test.db` in the current directory (a sample DB ships
with this repo for quick local testing):

```sh
datenwerk
```

Keys:

| Key      | Action                |
|----------|-----------------------|
| `Ctrl-R` | Execute the editor's SQL against the database |
| `Ctrl-D` | Open the runtime inspector (zeichenwerk built-in) |
| `Ctrl-Q` | Quit                  |
| `Esc`    | Close the current popup |

## Status

Early — extracted from `cmd/dbu` in the zeichenwerk monorepo as a
standalone tool. API and shape may change without notice.

## License

MIT — same as the upstream zeichenwerk library.
