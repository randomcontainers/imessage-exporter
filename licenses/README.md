# Extra license files

Every crate that imessage-exporter is built from ships its own license text, so `crates/` holds no texts, only `native-covered`.

`crates/native-covered` lists the crates with a `links` key whose native code the image's license files cover. The build stops when the binary records any other crate that builds or links native code (one with a `links` key), and when it no longer records a crate listed there.

| Files | Source |
|---|---|
| `crates/native-covered` | written for this repository: imessage-database turns on rusqlite's `bundled` feature, so libsqlite3-sys compiles the SQLite amalgamation it ships, `sqlite3/sqlite3.c`, into the binary. SQLite's authors disclaim copyright to it and give a blessing in place of a license. The build copies that notice from the top of `sqlite3.c` into the image as `licenses/COPYING.sqlite3.c`, and the image's license label has `blessing` for it |
