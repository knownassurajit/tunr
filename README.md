# Tunr

Minimalist Android instrument tuner and metronome (`com.knownassurajit.tunr_tool.app`). 100% offline: microphone audio is processed in RAM and never stored or uploaded.

## Layout

```text
.github/workflows/   CI, signed Play release, listing sync, GitHub Pages
app/                 Android application module
docker + compose     Local CI image (JDK 17 + Android SDK 36)
fastlane/            Play Console metadata and upload lanes
keystore/            Local release JKS only (gitignored except README)
store/               Play questionnaire, what's new, marketing art
docs/                Privacy policy (GitHub Pages) + APP_STATE.md / RESEARCH.md engineering notes
```

## Development

```bash
./gradlew testDebugUnitTest assembleDebug
```

Containerized equivalent:

```bash
docker compose run --rm ci
```

## Production bundle

Copy `keystore.properties.example` to `keystore.properties`, or export `TUNR_KEYSTORE_*` and `TUNR_VERSION_*`. Then:

```bash
./gradlew bundleRelease
# or
docker compose run --rm release
```

## GitHub Actions

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `CI/CD Pipeline` | pushes to `master`/`develop`, pull requests to either branch, or manual | tests and lint; debug APK pre-release on `develop`; signed APK/AAB and GitHub Release on `master`, with optional Play upload |
| `Play store listing` | manual | Fastlane listing sync in the `internal` environment |
| `GitHub Pages` | changes under `docs/`, `PRIVACY_POLICY.md`, or this workflow on `main`/`master`, or manual | publishes `docs/`, including the privacy policy |

Required repository secrets for a signed release (Settings → Secrets and variables → Actions):

- `TUNR_KEYSTORE_BASE64`
- `TUNR_KEYSTORE_PASSWORD`
- `TUNR_KEY_ALIAS`
- `TUNR_KEY_PASSWORD`

Play publishing is optional. The release workflow uploads to the Play internal track when `PLAY_CONSOLE_JSON` or `PLAY_SERVICE_ACCOUNT_JSON` is configured. The separate listing workflow uses `PLAY_SERVICE_ACCOUNT_JSON` and the GitHub `internal` environment; other Play tracks and environments are not configured by these workflows.

Play Developer API: create a Google Cloud service account, enable the Android Publisher API, and invite the account as a Play Console user with Release to production / Release to testing.

## Privacy

Public policy: https://knownassurajit.github.io/tunr/legal/privacy/
