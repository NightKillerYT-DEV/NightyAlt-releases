# Releasing (for the maintainer)

This repo only holds the README, the legal documents (LICENSE, TERMS.md, PRIVACY.md, THIRD_PARTY_NOTICES.md) and the
release files. The code is in the private repo. When a document changes in the code repo, copy it here too.

## 1. Build (in the private code repo)

```powershell
npm install
npm test
npm run build
npm run sign
```

The files land in the code repo's `dist\` folder:

- `dist\NightyAlt-<version>-setup.exe`
- `dist\NightyAlt-<version>-portable.exe`
- `dist\signatures.json` (signatures of both exes; needs the release key in `.keys\update-signing-private.pem`)

## 2. Publish (on github.com)

1. Open this repo -> **Releases** -> **Draft a new release**.
2. **Tag**: `v<version>`, for example `v0.1.0` (create the tag on publish). Always a `v` followed by the version
   in the code's `package.json`. The app compares versions using this tag.
3. **Title**: `NightyAlt <version>`.
4. **Notes**: copy the version's part of the code repo's `CHANGELOG.md`.
5. Upload the **two exes and `signatures.json`** (all three, with these exact names - the app's
   "Verify a download" looks for `signatures.json` and the file names inside it).
6. Publish. Do not mark it as a pre-release (the app's update check only sees the latest full release).

Pushing a tag `v<version>` in the code repo does all of this automatically (`.github/workflows/release.yml`),
once the secrets `NIGHTYALT_SIGNING_KEY` and `RELEASES_TOKEN` are set there.

## 3. Check

- NightyAlt -> Settings -> About -> **Check now** shows the new version on an older install.
- **Verify a download** on a downloaded exe says "Signature OK".
