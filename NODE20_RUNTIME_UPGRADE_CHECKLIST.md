# Embedded Runtime Upgrade Checklist (iOS-only, `>=20.19.4`)

Target strategy: use `nodejs-mobile` branch `update22-9-0` (`22.9.0`, satisfies `>=20.19.4`) as the runtime source, then repack this plugin.

## 0) Branching

- [x] Create working branch in app repo: `codex/node20-runtime-upgrade`
- [x] Create working branch in plugin repo: `codex/node20-runtime-upgrade`
- [x] Create working branch in runtime repo: `codex/node20-runtime-upgrade` (from `update22-9-0`)

## 1) Plugin Version Gates (iOS)

- [x] Update iOS native-module build script to allow Node major `>=20`
- [x] Update iOS native-module sign script to allow Node major `>=20`

## 2) Runtime Artifact Production (from `nodejs-mobile`, iOS)

- [x] Build iOS device framework (`arm64`)
- [x] Build iOS simulator framework (`arm64`)
- [x] Build iOS simulator framework (`x86_64`)
- [x] Combine iOS frameworks into `NodeMobile.xcframework`
- [x] Generate/sync iOS `libnode` headers

## 3) Artifact Sync into Plugin (iOS)

- [x] Replace `ios/NodeMobile.xcframework/**`
- [x] Replace `ios/libnode/include/node/**`
- [x] Verify `node_version.h` reflects runtime branch version

## 4) Package Metadata + Release Prep

- [x] Bump plugin package version for runtime upgrade release
- [x] Update changelog entry with runtime source branch/commit
- [x] Document supported runtime version and caveats

## 5) Validation (iOS)

- [x] Build iOS app integration
- [x] Verify runtime reports expected `process.version`
- [x] Verify native module rebuild flow still works (iOS)
- [x] Sanity test RN bridge messaging and lifecycle (`pause`/`resume`)

## 6) Publish

- [ ] Commit runtime artifact update
- [ ] Tag pre-release for internal validation
- [ ] Final tag/release publish
