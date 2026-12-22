# Checksums — how we publish, how you verify

Every beta ZIP ships with a SHA-256 checksum in its GitHub release notes
and in Discord #download. Because the beta is unsigned, the checksum +
official download source are your integrity check.

## Verify (Windows PowerShell, 30 seconds)
```powershell
Get-FileHash .\Framewell-v0.1.0-beta.1-win64.zip -Algorithm SHA256
```
Compare the hash to the one in the release notes. They must match exactly.
If they don't: delete the file, re-download from the official release,
and tell us in Discord — do not run it.

## How we generate it (maintainer)
```powershell
Get-FileHash .\Framewell-vX.Y.Z-beta.N-win64.zip -Algorithm SHA256 |
  Select-Object -ExpandProperty Hash
```
Paste into: GitHub release notes + Discord #download pinned message.
Never reuse a checksum across builds; a rebuilt ZIP is a new version.
