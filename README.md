# Skilled_signatures

Signed data file for the **Skilled** plugin (Blade & Soul NEO). After a game update, only this file changes; no new DLL is needed.

Skilled only uses `signatures.json` if `signatures.json.sig` matches the key built into Skilled.dll. Otherwise it keeps the file it has.

| Branch   | For whom |
|----------|----------|
| `stable` | everyone (default) |
| `test`   | testers (`<update channel="test" />` in Skilled_Settings.xml) |

Public key fingerprint (SHA-256): `EFEF12EB6FD15F271154D37BA3988DCADA789A1D9ED838A632AD341E4E43B6E3`