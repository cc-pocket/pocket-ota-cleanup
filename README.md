# pocket-ota-cleanup

Daily cloud cleanup for the `ota.poolcode.top` OTA buckets (runs on GitHub Actions, independent of any local machine).

- Schedule: 04:30 Asia/Shanghai (`30 20 * * *` UTC)
- Keeps the latest 2 APKs in the Hong Kong bucket `pocket-ota-hk-1327013026` (always protecting the APK referenced by the live `version.json`)
- Empties the Shanghai staging bucket `pocket-ota-cn-1327013026`

Secrets required (repository secrets): `COS_SECRET_ID`, `COS_SECRET_KEY`.

The COS credentials only need read/delete permission on these two buckets.

Manual run: Actions → OTA cleanup → Run workflow.
