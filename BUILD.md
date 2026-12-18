# Reproduce the ARM64 preview

The signed APK is ready to install from GitHub Releases. Publication and installation do not download another app. Rebuilding the preview from the change sources requires the pinned upstream binary. The included archive contains the HMZray modifications and does not contain the full upstream Android project.

The files under `hmzray/` describe the changes to the ARM64 APK of [PattNG 2.4.6-P83](https://github.com/patterniha/PattNG/releases/tag/2.4.6-P83). The upstream Android source for this particular build is [tag 2.4.6-P83](https://github.com/patterniha/PattNG/tree/2.4.6-P83). The scripts use offsets specific to this one binary and reject other inputs. Network engines are retained from the pinned input.

Extract HMZray-changes-source.zip into a clean directory. Run these commands from the extracted directory on Linux with Python 3.12 or 3.13, the Python cryptography module, curl and OpenSSL.

```sh
set -eu
cd hmzray
mkdir -p upload
curl --fail --location --retry 3 --output upload/PattNG_2.4.6-P83_arm64-v8a.apk https://github.com/patterniha/PattNG/releases/download/2.4.6-P83/PattNG_2.4.6-P83_arm64-v8a.apk
echo '59c7e4f127241b7ef2a71341055e3d847be041d75ffd0787feda9543b7e77b55  upload/PattNG_2.4.6-P83_arm64-v8a.apk' | sha256sum -c -
cd reb
python3 -B reproduce.py
python3 -B validate_output.py
cd ../out
cp ../artifacts/hmzray-changes.zip .
sha256sum -c ../artifacts/SHA256SUMS
```

The expected result is `hmzray/out/HMZray.apk`. The reference package contains the edition's original change sources as `assets/hmzray-changes.zip`. Those sources also appear in the extracted archive. The public signature block in `artifacts/apk-v2.block` restores the signature on the exact same bytes. It cannot sign changed code. The scripts reject unexpected hashes or certificates.

## Files and tests

- `reb/personalize.py` changes the package identity, resource strings, shortcuts and guide.
- `reb/mobile.py` changes mobile UI actions, themes, links and the Android startup profile.
- `reb/render.py` renders the original vector artwork with Inkscape. Committed PNGs keep the release reproducible across rendering environments.
- `reb/validate_output.py` checks the APK v2 signature and content hashes with OpenSSL, detects a test mutation, and checks permissions, DEX integrity, resource IDs, package identity and native libraries.
- The APK signing certificate SHA-256 is `af57a95f8c27b3db62c882e91d9bb88f643295b82169f0eb4beee5737a09ede6`.

Device tests are pending. Suggested checks include a fresh install next to PattNG, QR import of a test profile, light and dark themes, Persian text, connecting to a test server and opening the Telegram link.

## Independent builds

For a modified local build, install Inkscape and run `python3 render.py` followed by `python3 build.py` from `hmzray/reb` with the original input in `hmzray/upload`. Each such test build generates a fresh, disposable signing key. The original preview key was not retained. The next independently signed release will require users to back up profiles before replacing the preview. For future releases set up a durable, private signing key outside the repository. Never commit signing keys or private profiles.

