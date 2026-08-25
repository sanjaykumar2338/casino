# Super 24 Representative Recovery Notes

Test date: 2026-08-25

## Selection

Selected source: `SOURCE_JS_GS_SUPER_24.fla`

Reasons: exact database mapping, small source size (399,872 bytes), no dedicated server-state table, and representative Flash game structure without choosing the larger/specialized Blackjack or Raceday sources.

## Preservation

- Original: `casino_FLA_extracted/SOURCE_JS_GS_SUPER_24.fla`
- Working copy: `recovery_test/super-24/SOURCE_JS_GS_SUPER_24_working.fla`
- Both SHA-256: `f3fb76108aa3230a983da8b6e122c010415734dfbae712afc664dbb2ad29e172`
- Original modification time preserved on working copy: yes

The original was not modified.

## Static FLA inspection

- Format: legacy binary OLE/Compound Document FLA, not the later ZIP/XFL format
- Document date: 2007-04-08 (filesystem metadata; not proof of authoring version)
- OLE streams: 124 total — `Contents`, `Page 1`, and 122 `Symbol *` streams
- Main timeline-like stream: `Page 1` (64,246 bytes)
- Symbol streams: 122
- Standalone companion `.as`, image, sound, font, config, or SWF files: none supplied
- Plain-string scan of every extracted stream exposed only internal class names such as `CDocumentPage`, `CPicPage`, `CPicSprite`, and `CPicButton`.
- No readable endpoint, URL, PHP/ASP/CGI reference, SWF dependency, balance/credit, score, jackpot, login, session, or socket string was exposed by this limited binary scan.

The lack of readable strings is **not evidence of no dependencies**. The proprietary binary FLA encoding requires a compatible Flash authoring environment to expose frame/instance scripts and publish settings reliably.

## ActionScript and publish status

- ActionScript version: **UNKNOWN**
- Document class: **UNKNOWN**
- Flash Player target: **UNKNOWN**
- Stage size from database catalog: **640×480**
- Frame rate: **UNKNOWN**
- Publish: **FAIL — no compatible Flash/Animate authoring application is installed**
- Generated SWF: **none**
- Compiler/publish warnings: not available because compilation could not start

No AS1/AS2/AS3 claim is made from filename/date inference. Adobe documents that older binary FLA files can be opened by Animate, but also warns about legacy AS1/AS2 conversion behavior. The working copy must be opened without resaving the only recoverable source and its original publish/script settings must be recorded before publishing.

## Runtime tests

- Historical standalone Flash: **NOT TESTED — no SWF and no standalone player installed**
- Ruffle: **NOT TESTED — no SWF and no Ruffle installation available**
- Network access: none attempted

## SQL relationship

Database game ID 32 maps to this source with high confidence:

- Display name: Super 24
- Expected SWF: `resources/games_flash/JS_GS_SUPER_24/JS_GS_SUPER24.swf`
- Expected base directory: `resources/games_flash/JS_GS_SUPER_24/`
- Stage size: 640×480
- Catalog status: enabled (`1`)
- Historical gameplay records: 24
- Dedicated Super 24 table: none

The database supplies no Super 24 PHP endpoint, request parameters, response format, user/session protocol, or stable game-ID reference in gameplay rows.

## Backend classification

**UNKNOWN.** The FLA is structurally valid and the historical database proves the game was cataloged and played, but neither its embedded ActionScript nor a published SWF could be inspected. It is therefore not yet possible to distinguish self-contained play from partial/full backend dependence.

## Exact next step

Open the working copy in a disposable offline Windows VM using Adobe Animate or a historically compatible Flash Professional release. Before saving or converting:

1. record document properties, stage size, frame rate, Flash Player target, and ActionScript version;
2. export/search all frame, button, and movie-clip instance scripts;
3. record external library/classpath and linked/runtime-loaded assets;
4. search for every network/API listed in the recovery brief;
5. publish an unchanged SWF to the original target and capture compiler output;
6. test the SWF offline in a standalone player, then Ruffle.

Do not allow the VM network access and do not accept a conversion that silently changes the document to AS3.

## Legacy environment continuation check — 2026-08-25

A follow-up attempt was made to continue in a legacy authoring environment. No such environment is installed or attached to this host:

- no VirtualBox, VMware, Parallels, UTM, or QEMU executable/application;
- no discoverable `.vbox`, `.vmx`, or `.utm` VM definition under the user directory;
- no Adobe Flash Professional or Adobe Animate application;
- no standalone Flash Player/projector/debugger;
- no Ruffle runtime;
- no FFDec/JPEXS or SWF publishing tool.

The recovery copy and original were hash-checked again and remain byte-identical at SHA-256 `f3fb76108aa3230a983da8b6e122c010415734dfbae712afc664dbb2ad29e172`. The FLA was not opened, converted, updated, or saved. No `published/` directory or placeholder SWF was created.

Therefore all previously unknown document settings, scripts, external dependencies, and backend calls remain unknown. Publish, standalone, and Ruffle tests could not begin. A final self-contained/partial/full dependency classification cannot be made honestly; the current operational status is **UNRECOVERABLE WITH THE CURRENT TOOLING**, not evidence that the source itself is unrecoverable.
