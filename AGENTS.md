# Encrypted File Store

SportWatch sample for RSA encryption with HUKS and file storage. One page with two buttons: the first creates an RSA key if needed, encrypts a fixed text and writes the result to a file; the second reads the file, decrypts it and shows the text. Swipe right closes the app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.1(19) target, 5.1.0(18) compatible (`build-profile.json5`) |
| System modules | `@ohos.security.huks`, `@system.file`, `@system.app` |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | Button handlers and status texts |
| `entry/src/main/js/MainAbility/crypto/rsa.js` | Key generation, `encryptProcess`, `decryptProcess`, `isKeyItemExist` |
| `entry/src/main/js/MainAbility/store/store.js` | Reads and writes `internal://app/encrptedfiles/encrypted.txt` as an array buffer |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the encryption works

| Setting | Value |
|---|---|
| Key | RSA 1024, alias `RSA_KEY_ALIAS`, kept in HUKS |
| Padding, digest | PKCS1 v1.5, SHA-256 |
| Plain text | Fixed `plainText` constant in `rsa.js` |

- `RSA_KEY_ALIAS` is declared in both `rsa.js` and `index.js`; keep them equal.
- `encryptProcess` and `decryptProcess` return right after the HUKS calls. They depend on the lite runtime running the callbacks synchronously; do not copy this to ArkTS.
- On failure both functions return an error string instead of data, so check the type before storing.
- Encrypt uses init and finish; decrypt uses init, update and finish. Encrypt and decrypt properties must stay the same apart from the purpose.
- RSA 1024 with PKCS1 v1.5 is for demonstration. Do not use it for real secrets.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. This sample also uses the lite version of `@ohos.security.huks`.
- The bundle name is `com.hmosdemos.lite_wearable.sportwatch_howto_do_file_operations`, unlike the repo name; HUKS keys and files belong to it.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
