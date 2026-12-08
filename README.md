# Skilled_signatures

Signature files (search patterns) for the **Skilled** plugin for Blade & Soul NEO
(HelloKitty external conditions `skilled` / `skilltab`).

After a game update only `signatures.json` changes. Skilled checks this repository
once per game start and takes a newer file automatically. It becomes active on the
next game start. You do not need a new DLL.

## Channels (branches)

| Branch   | For whom                                   |
|----------|--------------------------------------------|
| `stable` | everyone (default)                         |
| `test`   | testers only (`<update channel="test" />`) |

## Files

| File                  | Content                                              |
|-----------------------|------------------------------------------------------|
| `signatures.json`     | search patterns, `version` = `YYYY-MM-DD.N`, `clients` = game client versions it is made for |
| `signatures.json.sig` | ECDSA P-256 signature (SHA-256) of `signatures.json` |

## Safety

- Skilled only accepts a file whose digital signature matches the public key built into the DLL.
- The file's `version` must be newer than the one in use.
- The file must list the running game client.
- Otherwise the current file stays active and `skilled.log` names the reason.
- The previous file is kept in `Documents\BnS\Skilled\backup\`, with date and time.
- The signing key never leaves the maintainer's PC. Editing files here without it has no effect on users.

## Settings (Documents\BnS\Skilled\Skilled_Settings.xml)

```xml
<update enabled="true" channel="stable" />
```

## Public key

SHA-256 fingerprint of the public key built into Skilled.dll (BCRYPT_ECCPUBLIC_BLOB):

`EFEF12EB6FD15F271154D37BA3988DCADA789A1D9ED838A632AD341E4E43B6E3`

