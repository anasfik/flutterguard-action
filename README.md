# FlutterGuard APK Scan

Scan a Flutter release APK in CI with the [FlutterGuard](https://github.com/anasfik/FlutterGuard)
CLI and upload a redacted SARIF report to GitHub code scanning.

FlutterGuard reads what ships inside the APK: the manifest, `libapp.so` strings and
symbols, `flutter_assets`, dependency evidence and signing. Reports separate confirmed
artifact facts from leads and inventory; a static match is a lead to review, not proof
of exploitability. Scanning runs locally in your runner — the APK is not uploaded to
FlutterGuard. The SARIF report goes wherever your workflow sends it.

## Usage

```yaml
name: apk-scan
on: [pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  flutterguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anasfik/flutterguard-action@v1
        with:
          apk-path: build/app/outputs/flutter-apk/app-release.apk
```

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `apk-path` | yes | — | APK to scan, relative to your workspace |
| `json-path` | no | `flutterguard-report.json` | JSON report location |
| `sarif-path` | no | `flutterguard-report.sarif` | SARIF report location |
| `fail-on` | no | `confirmed` | Step fails when a confirmed artifact fact is found |
| `flutterguard-ref` | no | default branch | FlutterGuard ref to build the CLI from |

## Notes

- The CLI is built from source on every run (JDK 17, Gradle). There is no prebuilt binary to trust or download.
- `--help` exits with the argument-error code by convention; the scan step documents exit codes 0, 1 and 2 on the site.
- Full guide, limits and install channels: https://flutterguard.dev/cli/

MIT licensed, same as FlutterGuard itself.
