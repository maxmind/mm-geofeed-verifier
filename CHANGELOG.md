## CHANGELOG

## 5.0.1

- `Options.HideFilePathsInErrorMessages` now also removes the file path from the
  underlying error when `ProcessGeofeed` cannot open or read the geofeed, or
  cannot open the City or ISP database. Previously, the path still appeared in
  the error message. When the option is on, the error no longer wraps an
  `*fs.PathError`. It still matches errors such as `fs.ErrNotExist`. Reported by
  xzsxhcs. GitHub #269.

## 5.0.0 (2026-11-12)

- Updated `github.com/oschwald/maxminddb-golang/v2` from v2.1.0 to v2.9.0. This
  fixes a denial of service from a crafted database,
  [GHSA-hj94-g986-h9r7](https://github.com/maxmind/MaxMind-DB-Reader-python/security/advisories/GHSA-hj94-g986-h9r7).
- The release binaries are built with the current Go release. The 3.1.0 binaries
  used Go 1.23.2, which has known standard-library vulnerabilities. Version
  4.0.0 had no binaries.
- The macOS binaries now require macOS 13 Ventura or later, and the Linux
  binaries require Linux kernel 3.2 or later.
- The Linux amd64 binary is now statically linked. The 3.1.0 binary required
  glibc 2.34 or later.
- Breaking: `CheckResult.SampleInvalidRows` is now
  `map[RowInvalidity]InvalidRow` rather than `map[RowInvalidity]string`. The
  preformatted sample strings are gone; the same information is available as
  data on `InvalidRow`: `Line`, `Type`, `Fields` (the row's own fields, not a
  rejoined string), a curated and display-safe `Reason`, and internal
  engineer-facing `Diagnostic` text. `InvalidRow.String()` renders
  `line <Line>: <Diagnostic>`, which resembles the old string but reports the
  row's line in the file, counting comment lines, where the old string counted
  only data rows.
- Breaking: `UnableToFindCityRecord` and `UnableToFindISPRecord` are removed. A
  database that can't be opened, or a lookup against it that fails, is a problem
  with the database, not with the geofeed, so `ProcessGeofeed` now returns an
  error wrapping the new `ErrDatabaseLookup` rather than recording the row as
  invalid. Consumers should treat it as operational and leave the geofeed's
  state unchanged.
- Breaking: the `RowInvalidity` values are renumbered. The new
  `UnknownInvalidity` is the zero value, and the removal of
  `UnableToFindCityRecord` and `UnableToFindISPRecord` moves
  `InvalidRegionCode`. Code that stores the integer values must convert them.
- Breaking: the module path is now `github.com/maxmind/mm-geofeed-verifier/v5`.
  Update imports accordingly.
- Breaking: `ProcessGeofeed` returns `(Result, error)`. `Result` replaces
  `CheckResult` and absorbs the diff lines and ASN counts that used to be
  separate return values, as `Diffs` and `ASNCounts`. `NewCheckResult` is
  removed; `ProcessGeofeed` is the only thing that builds a `Result`.
- Breaking: a geofeed that fails verification is no longer reported as an error.
  `Result.Failure` names the reason -- `FailureNotUTF8`, `FailureEmpty`,
  `FailureInvalidRows` or `FailureUnreadableCSV` -- and is `FailureNone` when
  the geofeed passed. `ProcessGeofeed` returns a non-nil error only when
  verification could not be performed at all: the file was unreadable, or an
  MMDB was unusable (`ErrDatabaseLookup`). So `ErrNotUTF8`, `ErrEmptyGeofeed`
  and `ErrInvalidGeofeed` are removed. A file that cannot be parsed as CSV,
  which previously produced an error carrying no sentinel at all and so was
  indistinguishable from an operational fault, is now `FailureUnreadableCSV`.
- `Result.FailureDiagnostic` carries internal, engineer-facing text about
  `Result.Failure`, in the same spirit as `InvalidRow.Diagnostic`: unstable, not
  to be parsed, and not to be shown to a geofeed's owner. It reports where the
  CSV parser gave up for a `FailureUnreadableCSV`, and is empty for the failure
  reasons that have no particulars to add. It honors
  `Options.HideFilePathsInErrorMessages`.
- `FailureReason.Description` returns a plain sentence naming the failure, safe
  to show someone who is not an engineer, where `String` returns the constant's
  own name. The wording is a default rather than a contract: it can change, so
  it must not be parsed. The command-line program reports it instead of the
  constant name, and appends `Result.FailureDiagnostic` when set, so an
  unparseable geofeed again names the line and column the parser gave up at.
- Breaking: lines holding only whitespace are skipped, as comment lines already
  are. Previously such a line parsed as a single empty field, counted toward
  `Result.Total`, and was reported as a `FewerFieldsThanExpected` invalid row
  whose `Fields` held one empty string.
- Fix: the command-line program no longer garbles its diff output when a geofeed
  field, such as a city, region or postal code, contains a `%`. The diff text is
  now printed as it is.
- Breaking: the command-line program's `-db` flag now defaults to an empty
  string rather than `/usr/local/share/GeoIP/GeoIP2-City.mmdb`, and `-db` is no
  longer required. Without `-db`, the program only validates the geofeed's
  format and prints how many rows it validated. Scripts that relied on the old
  default path must now pass `-db`. If `-isp` is given without `-db`, the
  program prints a notice that `-isp` is ignored.
- The City database is now optional in `ProcessGeofeed`, as the ISP database
  already was. When the City database filename is empty, `ProcessGeofeed` opens
  no database, ignores the ISP database, and checks only the geofeed's format.
  `Result.Diffs` and `Result.ASNCounts` are then empty. A non-empty filename
  that cannot be opened is still an error.
- Breaking: the minimum supported Go version is now 1.26. Version 4 required Go
  1.24.

## 4.0.0 (2026-02-16)

- Require that geofeeds be encoded as valid UTF-8.

## 3.1.0 (2024-11-05)

- Empty geofeeds will now be considered invalid, unless the (new) EmptyOK option
  is passed to ProcessGeofeed (e.g. via the new `empty-ok` flag).

## 3.0.0 (2024-08-14)

- Update interface of ProcessGeofeed in the verifier package, adding a new
  struct to hold verification options. This will make it easier to add/remove
  options in the future.
- Add an option to ProcessGeofeed to reduce the verbosity of error messages,
  toggling whether file paths are included.

## 2.4.0 (2023-07-13)

- Update files to comply with major release version 2
- Automate version fetching from git release tag
- Do not fail immediately on invalid row, but return custom error along with
  stats and examples of rows that are not compliant with RFC 8805 standard

## 2.3.0 (2023-07-05)

- Compare subdivisions in corrections to most specific, instead of least
  specific, subdivision in MMDB file
- Add optional 'lax' mode that does not require country prefix for ISO-3166 code

## 2.2.0 (2023-03-21)

- Update to Go version 1.18
- Moved ProcessGeofeed to `verify` sub-package to allow the use of this code as
  a library
- add version argument
- optionally include ISP/ASN information in output

## 2.1.0 (2021-06-16)

- Fix handling of extra fields (reported by Raiko Wielk)
- Compare correction postal code (if it exists) against MMDB postal code
- Only print fields that actually differ between correction and MMDB record;
  previously if any one field had a difference we printed all fields

## 2.0.0 (2021-01-27)

- Can now better handle files with a leading BOM
- Argument names changed for less typing

## 1.0.0 (2020-05-04)

- Initial Release
