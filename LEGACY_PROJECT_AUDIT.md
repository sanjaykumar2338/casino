# Legacy Casino Project Audit — First Pass

Audit date: 2026-08-25  
Workspace: `/Applications/XAMPP/xamppfiles/htdocs/fiverr/casino`  
Supplied archive: `casino_FLA.rar`

## Executive finding

The supplied archive is **not the PHP/MySQL casino website described in the brief**. It is a flat collection of 30 Adobe Flash authoring source files (`.fla`). It contains no PHP, HTML, JavaScript, CSS, SQL, compiled SWF, Java, configuration, README, admin area, or directory hierarchy.

Consequently, the PHP compatibility audit, database import, front-end/back-office inspection, and local application startup cannot be performed from this archive. Creating a PHP/MySQL container now would require guessing both the stack and the absent application architecture.

## 1. Extraction result

- Status: **PASS**
- Original archive preserved unchanged: **yes**
- Archive SHA-256: `d944204f94e614dbe29d9b9ed14d610f4130da145fedfbc8fb7883942b6b85c1`
- Extraction path: `casino_FLA_extracted/`
- Files: **30**
- Directories: **1** (the extraction root; no directories inside the archive)
- Exact extracted bytes: **43,845,632 bytes**
- Disk-usage display: **42 MiB** (`du -sh`)
- Archive paths were checked before extraction: all were relative, with no `..` traversal components.

Important tree:

```text
.
├── casino_FLA.rar                 # original, unchanged
├── casino_FLA_extracted/          # 30 top-level FLA sources
│   ├── GO_BANANAS_SOURCE.fla
│   ├── GRAB_IT_SOURCE.fla
│   ├── HOT_STREAK_SOURCE.fla
│   ├── JS_GS_3RS_JACKPOT_KILLER.fla
│   ├── KENO_MASTER_SOURCE.fla
│   ├── MAGIC_MONEY_SOURCE.fla
│   ├── SOURCE_JS_GS_*.fla         # 23 files
│   ├── SOURCE_TRIPLE_CHANCE_HILO.fla
│   └── SUPER_CASH_CRANE_SOURCE.fla
└── LEGACY_PROJECT_AUDIT.md
```

## 2. File inventory

| Type | Count | Finding |
|---|---:|---|
| `.fla` | 30 | Legacy Adobe Flash authoring sources |
| `.php`, `.inc` | 0 | Missing |
| `.html`, `.htm` | 0 | Missing |
| `.js`, `.css` | 0 | Missing |
| `.swf` | 0 | No browser-ready game binaries |
| `.jar`, `.class` | 0 | No Java artifacts |
| images/assets | 0 standalone | Assets may be embedded inside FLA containers |
| `.sql` / DB dumps | 0 | Missing |
| `.htaccess` / config | 0 | Missing |
| README/install docs | 0 | Missing |
| admin/payment/auth files | 0 | Missing |

Every FLA begins with the OLE Compound File signature `d0 cf 11 e0 a1 b1 1a e1`; the system `file` utility identifies each as `Composite Document File V2 Document`. These are binary authoring documents, not directly executable browser games.

## 3. Technology summary

- PHP requirement: **undetermined — no PHP source supplied**
- Database: **undetermined — no configuration or SQL supplied**
- Web server: **undetermined — no website files supplied**
- Flash dependency: **confirmed for all 30 supplied game sources**
- Java/Applet dependency: **not found in the supplied files**
- Docker: **not installed on this host**; no container definition was created because the required application is absent.
- Exact Flash/ActionScript publication version: **undetermined** from safe static identification alone. A compatible Flash authoring tool or specialist FLA parser is needed to open/publish and inspect timelines and embedded ActionScript.

The README claims from the brief (PHP 4, MySQL, `register_globals`, `suPHP_ConfigPath`, and default admin credentials) cannot be verified against this archive.

## 4. PHP compatibility audit

**NOT TESTED / NOT APPLICABLE TO CURRENT CONTENTS.** There are zero PHP or include files, so searches for `mysql_*`, `ereg`, `split`, old constructors, short tags, `each`, `create_function`, `$HTTP_*_VARS`, session registration functions, magic-quotes assumptions, and request-created globals all have a source-file count of zero. This does not prove the missing website is compatible; it proves its source was not supplied.

## 5. Database summary

- SQL dump located: **no**
- `dbcon.php`: **not present**
- `includes/config.php`: **not present**
- Database name/host/credentials/prefix: **unknown**
- Tables: **0 available to inspect**
- Import status: **NOT TESTED — no dump and no application configuration**
- Important schemas: **unknown**

No local database or credentials were created.

## 6. Front-end and back-office summaries

### Player-facing site

**Unknown.** Registration, login, accounts, balances, rewards, transactions, jackpots, leaderboards, tournaments, game launch, and score submission cannot be traced without the absent website/server source and compiled game outputs.

### Admin/back office

**Unknown.** No `/admin` directory or admin source exists in the archive. The alleged `admin / admin` credentials were not tested and are not verified by supplied source.

## 7. Game inventory and classification

All games are classified **unknown pending authoring/runtime inspection**. They are not runnable as supplied because browsers cannot load FLA authoring documents. A plausible recovery path is: open each FLA in a compatible isolated authoring environment, inspect ActionScript and external references, publish to SWF, then test the SWF in Ruffle. Ruffle compatibility cannot be promised until the ActionScript/SWF version and dependencies are known.

| # | Game/source | Likely family | Current classification |
|---:|---|---|---|
| 1 | Go Bananas | Casino/arcade | FLA only; publish and inspect |
| 2 | Grab It | Casino/arcade | FLA only; publish and inspect |
| 3 | Hot Streak | Casino/slot | FLA only; publish and inspect |
| 4 | Jackpot Killer | 3-reel slot | FLA only; publish and inspect |
| 5 | Keno Master | Keno | FLA only; publish and inspect |
| 6 | Magic Money | Casino/slot | FLA only; publish and inspect |
| 7 | Aristocrat | 3-reel slot | FLA only; publish and inspect |
| 8 | Big Money | 3-reel slot | FLA only; publish and inspect |
| 9 | Cats and Dogs | 3-reel slot | FLA only; publish and inspect |
| 10 | Fruity Machine | 3-reel slot | FLA only; publish and inspect |
| 11 | Ghost Train | 3-reel slot | FLA only; publish and inspect |
| 12 | Grand Slam | 3-reel slot | FLA only; publish and inspect |
| 13 | Halloween | 3-reel slot | FLA only; publish and inspect |
| 14 | Ibiza | 3-reel slot | FLA only; publish and inspect |
| 15 | Reach the Planet | 3-reel slot | FLA only; publish and inspect |
| 16 | Smileys | 3-reel slot | FLA only; publish and inspect |
| 17 | The Race | 3-reel slot | FLA only; publish and inspect |
| 18 | Toys Factory | 3-reel slot | FLA only; publish and inspect |
| 19 | Wild West | 3-reel slot | FLA only; publish and inspect |
| 20 | Fruit Party | 5-reel slot | FLA only; publish and inspect |
| 21 | American Roulette | Table game | FLA only; publish and inspect |
| 22 | Blackjack | Table game | FLA only; publish and inspect |
| 23 | Gold Rush | Casino/slot | FLA only; publish and inspect |
| 24 | Lady Luck | Casino/slot | FLA only; publish and inspect |
| 25 | Love Story | Casino/slot | FLA only; publish and inspect |
| 26 | Olympic Games | Casino/arcade | FLA only; publish and inspect |
| 27 | Raceday | Racing/betting-themed | FLA only; publish and inspect |
| 28 | Super 24 | Casino/card-themed | FLA only; publish and inspect |
| 29 | Triple Chance Hi-Lo | Hi-lo/card game | FLA only; publish and inspect |
| 30 | Super Cash Crane | Casino/arcade | FLA only; publish and inspect |

The family labels are inferred from filenames only, not verified gameplay behavior. No game is currently classifiable as modern-browser runnable, server-side PHP, or Java/Applet based on supplied artifacts.

## 8. Security findings

- The supplied set contains no standalone PHP, shell, executable, mail, upload, remote-include, payment, or credential files.
- No server-side code was executed.
- FLA files are proprietary binary containers. A filename/inventory/signature scan is not equivalent to a complete embedded ActionScript security review.
- Any future FLA opening/publishing and SWF execution should occur in an offline disposable VM. Published SWFs must be checked for network calls (`getURL`, `loadVariables`, sockets), filesystem/plugin assumptions, and hard-coded endpoints before launch.
- Do not connect recovered games to real payments, accounts, customer data, or a public network.
- There is no evidence of a backdoor in the accessible inventory, but the absent website cannot be cleared and embedded FLA logic remains unreviewed.

## 9. Exact blockers

### Missing-file blockers

- Entire PHP website source is absent.
- SQL dump is absent.
- `/admin`, configuration, authentication, payment, and session files are absent.
- Compiled SWF files and HTML launch wrappers are absent.
- README/install documentation referenced by the brief is absent.

### Environment blockers

- Docker is not installed.
- No compatible Flash authoring/decompilation tool was found locally.
- Modern browsers do not run FLA files or the retired Flash plugin.

### Database blockers

- No dump, schema, database name, or credentials exist to import/test.

### Application-code blockers

- No application code exists to inspect or execute.

### Game-runtime blockers

- Only authoring sources are present; games must first be inspected and published to SWF.
- ActionScript version, external assets/endpoints, game-server protocol, and Ruffle compatibility remain unknown.

## 10. Local runtime status

| Component | Status | Reason |
|---|---|---|
| Database | NOT TESTED | SQL/config absent |
| Homepage | FAIL | Website files absent |
| User login | NOT TESTED | Authentication source absent |
| Admin login | NOT TESTED | Admin source absent |
| Game listing | FAIL | Front-end source absent |
| Individual game launch | FAIL | No SWF or launch wrapper; FLA is authoring source |
| Scoring | NOT TESTED | Client/server logic unavailable for inspection |
| Back office | NOT TESTED | Admin source absent |

## 11. Files changed or created

- `casino_FLA_extracted/` — created as requested; contains byte-for-byte extracted archive members. No extracted source file was edited.
- `LEGACY_PROJECT_AUDIT.md` — created to record this first-pass audit.
- `casino_FLA.rar` — **not modified**.

This workspace is not a Git repository, so no `.gitignore`, commit, or push action was taken.

## 12. Next recommended action

Request the **separate website/server archive** and database dump from the client or source provider. It should contain the expected PHP tree, `/admin`, `dbcon.php`, `includes/config.php`, `.htaccess`, README, and SQL file. Preserve that archive separately and repeat the static security/inventory pass before runtime work.

In parallel, if immediate visual review of games is the priority, process **one representative FLA** (for example Blackjack or a 3-reel game) in an offline disposable Windows VM with a historically compatible Macromedia/Adobe Flash authoring version. First inspect embedded ActionScript and external references; then publish a SWF and test it with Ruffle. That is the smallest evidence-producing step toward determining whether this game collection is recoverable.

## SQL Database Analysis

This section supersedes the earlier statements that no database dump was available. `SQL-data.sql` was supplied after the first-pass audit and was analyzed on 2026-08-25. The original file was not modified.

### 1. Database summary

- Static analysis: **PASS**
- File: `SQL-data.sql` (759,683 bytes; 5,696 lines)
- SHA-256 before and after analysis: `ad6bb57a5f0c4e2cc4b01810accf3171ca01cd516f43af34c9e5ffb2b50e4fce`
- Exporter: phpMyAdmin 2.11.0
- Export timestamp: 2008-03-18 19:36
- Source server: MySQL 5.0.45
- Source PHP: PHP 5.2.3
- Commented database name: `fxgro3_casdemo`
- `CREATE DATABASE` / `USE` statements: none; the database name is metadata only
- Storage engine: MyISAM for all 37 tables
- Character set: latin1 for all 37 tables
- Explicit collation: none; MySQL's database/server default latin1 collation would apply
- Tables: **37**
- Data rows: **4,864** across 29 nonempty tables; 8 tables are empty
- Inserts: 4,864 single-row `INSERT` statements
- Indexes: **15**, all primary keys; no secondary or unique indexes
- Foreign keys: **0** (also unsupported as enforced relationships by MyISAM)
- Triggers, procedures, and functions in dump: **0**
- Views/events: **0**

The dump begins with `SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO"`. It is an application data/schema snapshot rather than a complete server backup.

### 2. Table inventory

Row counts below were verified after import; MyISAM reports exact row counts.

| Area | Tables (rows) |
|---|---|
| Blackjack state | `game_blackjack_asztal1` (5), `asztal2` (3), `asztal3` (0), `asztal4` (0), `asztal5` (3), `asztal6` (3), `asztal7` (3), `asztal8` (3), `asztal9` (3), `asztal10` (4) |
| Horse/raceday state | `game_horse_bet` (4), `game_horse_race` (4) |
| Access/accounts | `jsgamingcenter_admins` (1), `operators` (1), `users` (3), `userdetailshistory` (2), `loginkeys` (4) |
| Games/activity | `games` (30), `gameplays` (4,763) |
| Funds/payment configuration | `bank` (1), `bank_accounts` (0), `credit_cards` (0), `deposits` (0), `depositsettings` (1), `withdrawals` (1), `withdrawalsettings` (1), `profitpurse` (1), `coupons` (1) |
| Verification/security | `identity_verification_data` (0), `fraudprev` (1) |
| Site/configuration | `settings` (1), `setup` (1), `version` (1), `emails` (3), `traffic` (12) |
| Language | `languages` (0), `languages_phrases` (0) |

No dedicated jackpot, tournament, prize/reward, advertisement, referral, or session table exists. “Jackpot” appears as part of the Jackpot Killer game/activity name rather than a jackpot pool schema. Coupons and affiliate percentage settings are present, but no separate reward/referral ledger exists.

Important columns:

- `jsgamingcenter_users`: login/password, cash/cashin/cashout/promotional cash, confirmation/status, contact/address/demographic fields, security question/answer, card-related fields, registration/last IP, identity-verification flag.
- `jsgamingcenter_gameplays`: date/time, user, balance, bet/won/lost, game name, result text.
- `jsgamingcenter_games`: ID, name/description, categories, placement, preview path, dimensions, status, SWF location, base directory.
- `game_blackjack_asztal*`: player/game ID, card position, card identifier, card value.
- `game_horse_bet` / `game_horse_race`: user ID, race/bet selection, odds-like chance, wager/win, and eight race times.
- Deposit/withdrawal settings name historical providers including PayPal, 2Checkout, Authorize.Net, Moneybookers, e-gold, NetPay, StormPay, Neteller, bank transfer, and coupons. This is evidence of intended integration, not evidence that working gateway code was supplied.

### 3. Important table relationships

There are no declared foreign keys. The likely logical relationships are inferred from column names and data shape:

- `users.login` ↔ `gameplays.user`, `deposits.user`, `withdrawals.user`, `bank_accounts.username`, `credit_cards.username`, `identity_verification_data.user`, and `userdetailshistory.login`.
- `games.name` ↔ `gameplays.gamename`, but the values use different capitalization/display variants and no game ID is stored in gameplay rows.
- `game_horse_bet.userID` / `game_horse_race.userID` likely identify a player or transient game session; there is no enforced reference.
- Blackjack `ID` is repeated across table/card rows and likely represents a player or round/session identifier; the dump alone cannot establish which.
- `loginkeys` stores a type, username, password, and key, but no relational link or expiry field.
- `languages_phrases.language_id` logically points to `languages.language_id`; both tables are empty and the relationship is unenforced.

The absence of foreign keys, secondary indexes, transaction-safe storage, and stable game-ID references means consistency was enforced by the missing application code, if at all.

### 4. Historical-data assessment

The dump contains real-looking historical operational data, not only defaults:

- 3 current user rows and 2 user-history rows
- 1 administrator, 1 operator, and 4 login-key rows
- 4,763 gameplay records across 28 distinct played game names
- populated Blackjack and horse/raceday transient-state tables
- 1 withdrawal row, traffic history, configuration, email templates, and financial summary/settings rows

Potentially identifying and financial fields include usernames, email/name/address/contact details, dates of birth, security answers, IP addresses, card/bank fields, verification blobs, gateway settings, balances, wagers, results, and withdrawal details. Empty bank-account, credit-card, deposit, and identity-blob tables reduce—but do not eliminate—the sensitivity of the dump.

Password values in administrator, operator, login-key, user, and user-history records are short and do not match common hexadecimal or bcrypt hash formats. They are therefore **likely plaintext or equivalently reversible application values**. No credential value is reproduced here. Treat every historical credential as compromised and never reuse it.

### 5. Game/database mapping

All **30 of 30** database catalog entries have a high-confidence filename match among the 30 FLA sources. Matching uses normalized game names and the SWF/base-directory stem recorded in `jsgamingcenter_games`.

| DB ID / Database game | FLA source | Confidence | Catalog clue |
|---|---|---|---|
| 1 Big Money Slots | `SOURCE_JS_GS_3RS_BIG_MONEY.fla` | High | `JS_GS_3RS_BIG_MONEY.swf` |
| 2 Raceday | `SOURCE_JS_GS_RACEDAY.fla` | High | `JS_GS_RACEDAY.swf` |
| 3 Triple Chance Hi-Lo | `SOURCE_TRIPLE_CHANCE_HILO.fla` | High | `JS_GS_TRIPLE_CHANCE_HILO.swf` |
| 4 American Roulette | `SOURCE_JS_GS_AMERICAN_ROULETTE.fla` | High | `JS_GS_AMERICAN_ROULETTE.swf` |
| 5 Wild West | `SOURCE_JS_GS_3RS_WILD_WEST.fla` | High | `JS_GS_3RS_WILD_WEST.swf` |
| 6 Go Bananas! | `GO_BANANAS_SOURCE.fla` | High | `JS_GS_GO_BANANAS.swf` |
| 7 Super Cash Crane | `SUPER_CASH_CRANE_SOURCE.fla` | High | `JS_GS_SUPER_CASH_CRANE.swf` |
| 8 Keno Master | `KENO_MASTER_SOURCE.fla` | High | `JS_GS_KENO_MASTER.swf` |
| 9 Lady Luck | `SOURCE_JS_GS_LADY_LUCK.fla` | High | `JS_GS_LADY_LUCK.swf` |
| 10 Ibiza Slots | `SOURCE_JS_GS_3RS_IBIZA.fla` | High | `JS_GS_3RS_IBIZA.swf` |
| 11 Smileys | `SOURCE_JS_GS_3RS_SMILEYS.fla` | High | `JS_GS_3RS_SMILEYS.swf` |
| 13 Toys Factory Slots | `SOURCE_JS_GS_3RS_TOYS_FACTORY.fla` | High | matching SWF stem |
| 14 Fruity Slots | `SOURCE_JS_GS_3RS_FRUITY_MACHINE.fla` | High | matching SWF stem |
| 15 Ghost Train Slots | `SOURCE_JS_GS_3RS_GHOST_TRAIN.fla` | High | matching SWF stem |
| 16 Gold Rush | `SOURCE_JS_GS_GOLD_RUSH.fla` | High | DB omits `3RS` in SWF stem; name exact |
| 18 Grand Slam | `SOURCE_JS_GS_3RS_GRAND_SLAM.fla` | High | matching SWF stem |
| 20 Blackjack | `SOURCE_JS_GS_BLACKJACK.fla` | High | `JS_GS_BLACKJACK.swf` plus 10 state tables |
| 21 Hot Streak | `HOT_STREAK_SOURCE.fla` | High | `JS_GS_HOT_STREAK.swf` |
| 22 Love Story | `SOURCE_JS_GS_LOVE_STORY.fla` | High | `JS_GS_LOVE_STORY.swf` |
| 23 Fruit Party | `SOURCE_JS_GS_5RS_FRUIT_PARTY.FLA` | High | `JS_GS_5RS_FRUIT_PARTY.swf` |
| 24 Halloween Slots | `SOURCE_JS_GS_3RS_HALLOWEEN.fla` | High | matching SWF stem |
| 25 Cats and Dogs Slots | `SOURCE_JS_GS_3RS_CATS_AND_DOGS.fla` | High | matching SWF stem |
| 26 “Aristrocrat” Slots | `SOURCE_JS_GS_3RS_ARISTOCRAT.fla` | High | DB display-name typo; path matches |
| 27 “Reach the planer” | `SOURCE_JS_GS_3RS_REACH_THE_PLANET.fla` | High | DB display-name typo; path matches |
| 28 The Race | `SOURCE_JS_GS_3RS_THE_RACE.fla` | High | matching SWF stem |
| 29 Jackpot Killer | `JS_GS_3RS_JACKPOT_KILLER.fla` | High | matching SWF stem |
| 30 Olympic Games | `SOURCE_JS_GS_OLYMPIC_GAMES.fla` | High | matching SWF stem |
| 31 Grab It | `GRAB_IT_SOURCE.fla` | High | `JS_GS_GRAB_IT.swf` |
| 32 Super 24 | `SOURCE_JS_GS_SUPER_24.fla` | High | expected SWF is unusually `JS_GS_SUPER24.swf` |
| 33 Magic Money | `MAGIC_MONEY_SOURCE.fla` | High | `JS_GS_MAGIC_MONEY.swf` |

IDs 12, 17, and 19 are absent from the catalog, explaining why 30 records span IDs 1–33. Twenty-eight catalog games occur in gameplay history; Smileys and Go Bananas have no gameplay rows in this snapshot.

### 6. Backend endpoint clues

- The catalog provides 30 relative SWF paths under `resources/games_flash/<game>/` and 29 preview GIF paths (Fruit Party's preview is blank).
- It provides expected stage dimensions, usually 640×480, with exceptions including 700×400, 745×560, 800×600, and Olympic Games at 640×481.
- The dump contains only one application-like PHP reference: a templated account activation link resembling `activate.php?s=1&email=...`. The only other `.php` occurrence is phpMyAdmin export metadata.
- No `/admin` path, score-submit endpoint, game-launch PHP path, API route, session table, server hostname, concrete production domain, or Flash game-server URL is present.
- Domain-like text uses a `$maindomain` template placeholder rather than a recoverable real host.
- No compiled SWF, preview image, PHP handler, HTML wrapper, or game configuration file is present in the workspace; the database merely names their expected locations.

The high frequency of login/game words comes mainly from gameplay/account data and game names, not endpoint definitions. Database rows cannot reveal the request parameters, response format, authentication/session mechanism, or atomic balance-update rules that the missing PHP implemented.

### 7. FLA ↔ backend dependencies still requiring inspection

Each FLA must be opened with a compatible Flash authoring tool or converted to an inspectable form, then searched for:

- ActionScript version and publish target
- `loadVariables`, `LoadVars`, `XML`, `getURL`, `ExternalInterface`, socket/XMLSocket, and shared-object usage
- hard-coded `.php` URLs, relative endpoint names, query/body variable names, and response delimiters
- login/session keys and whether credentials are sent from Flash
- starting balance, wager debit, win credit, result logging, and jackpot calls
- game-specific calls for Blackjack tables and Raceday/horse tables
- local/offline demo modes, embedded RNG/game logic, missing fonts/audio/images, and runtime-loaded assets

Likely server responsibilities, based on schema, include user validation, balance reads/writes, wager/result logging, Blackjack hand state, and Raceday betting/results. This is an inference from tables, not proof of the Flash protocol.

### 8. Security findings

- Historical credentials appear unhashed and must be considered exposed.
- The schema stores extensive personal, financial, security-answer, IP, identity-document, and gameplay information with no visible field-level encryption.
- Card and bank-number fields are plain varchar/char columns; their current dedicated tables are empty, but equivalent fields also exist in user/history schemas.
- MyISAM provides no transactions or enforced foreign keys, making balance and wagering updates vulnerable to partial writes and race conditions.
- Several money/date/time values are varchar fields; this weakens validation and ordering guarantees.
- Login/account tables lack unique constraints, and several tables lack any primary key.
- `loginkeys` includes credential material but no expiry or primary key.
- Historical payment providers/configuration must never be connected or reused.
- No recovered Flash or backend code has yet been cleared for remote calls, client-side trust, SQL injection, authentication bypass, or predictable game outcomes.

The test database remains local to XAMPP and must not be exposed publicly. No personal values were copied into this report or command output.

### 9. Import compatibility

- Import status: **PASS**
- Target: local-only database `legacy_casino_audit_20260825`
- Target server: MariaDB 10.4.28 (XAMPP, local Unix socket)
- Tables imported: 37/37
- Rows imported: 4,864/4,864
- Import warnings: 0
- Import errors: 0
- Original SQL edits required: none

The MySQL 5.0 syntax, MyISAM engine, latin1 charset, display-width integers, old `default` spelling, and `NO_AUTO_VALUE_ON_ZERO` mode were accepted by MariaDB 10.4.28. For newer MySQL releases, integer display widths may warn as deprecated/removed syntax, and MyISAM remains inappropriate for transactional money operations even where accepted. Character conversion must not be attempted without checking the original latin1 byte semantics.

An unrelated local-server maintenance issue was encountered while querying MariaDB routine metadata: the XAMPP `mysql.proc` system-table layout predates the running server and recommends `mysql_upgrade`. This did **not** affect the dump import, and no system-table upgrade was run because it would modify the user's wider XAMPP installation. Static inspection confirms the dump defines no routines.

### 10. Missing components and recovery classification

Recovery classification: **C — Partial recovery**.

Evidence supporting recovery:

- all 30 named games have FLA authoring sources;
- all 30 map to catalog metadata and expected SWF paths;
- the complete historical relational schema and representative operational data import successfully;
- gameplay history confirms that at least 28 games were used by the original platform.

Evidence preventing classification B or A:

- no compiled SWFs, preview assets, HTML launchers, PHP frontend, admin backend, or game endpoint implementations;
- embedded ActionScript, publication version, external dependencies, and endpoint protocol remain uninspected;
- database schema does not define business rules, authentication logic, response formats, game fairness/RNG, or safe balance-update behavior;
- original Flash authoring/runtime and modern Ruffle compatibility are unproven.

#### Are the 30 FLA sources plus SQL enough to run one representative game?

**Not as supplied.** They are enough to identify and plan a representative recovery attempt, but not enough to launch a game today. An FLA is not a browser/runtime artifact, and the SQL does not replace the missing server protocol.

The minimum evidence-based path is:

1. Use an offline disposable VM with a compatible Macromedia/Adobe Flash authoring version to open one FLA (Blackjack is useful for backend discovery; a simple scratch/slot title may be easier for a visual-only demo).
2. Inspect/export all embedded ActionScript and publish settings before running it.
3. Identify every external asset and network/backend call and its exact request/response variables.
4. Publish the source to its intended SWF version, without changing game logic.
5. Test the SWF offline in the matching historical standalone Flash projector/player, then test with Ruffle.
6. If it is self-contained or has a demo mode, create only a static local HTML wrapper for evaluation.
7. If it requires backend calls, the missing PHP must be recovered or a narrowly scoped, non-money, local mock must eventually be specified from the ActionScript protocol. That implementation is not justified until the protocol is known and was not created in this pass.

Thus a representative **visual/offline** game may be recoverable from the FLA alone, but a database-connected authentic gameplay session cannot currently be reproduced.

## Representative Game Recovery Test

Test date: 2026-08-25

### Selected game

`SOURCE_JS_GS_SUPER_24.fla` was selected because it has a high-confidence database mapping, is only 399,872 bytes, has no dedicated server-state table, and is a less complex recovery candidate than Blackjack or Raceday. A byte-identical working copy was created at `recovery_test/super-24/SOURCE_JS_GS_SUPER_24_working.fla`; the original was not modified. Both hashes are `f3fb76108aa3230a983da8b6e122c010415734dfbae712afc664dbb2ad29e172`.

### Inspection findings

- The source is a valid legacy binary OLE/Compound Document FLA dated 2007-04-08, not a ZIP/XFL document.
- It contains 124 streams: one `Contents`, one `Page 1`, and 122 symbol streams.
- There are no supplied external `.as`, image, audio, configuration, preview, or SWF files.
- Extracting and scanning every container stream exposed internal Flash document class names but no readable ActionScript, URL, endpoint, PHP/ASP/CGI path, SWF dependency, or balance/score/jackpot/login/session term.
- Because old binary FLA script records use a proprietary encoding, a negative plain-string scan does not prove the game is self-contained.

### ActionScript and Flash target

- ActionScript version: **UNKNOWN**
- Document class: **UNKNOWN**
- Flash Player target: **UNKNOWN**
- Database stage dimensions: **640×480**
- Frame rate: **UNKNOWN**

No compatible Adobe Flash/Animate application is installed. Adobe documents that Animate can open older binary FLA documents, but warns that legacy AS1/AS2 instance code can be lost or become incompatible when conversion defaults to AS3. The file was therefore not resaved or converted speculatively.

### Publish and runtime results

| Test | Status | Evidence |
|---|---|---|
| Publish unchanged SWF | **FAIL** | Compatible authoring/compiler application unavailable |
| Generated SWF | **none** | Expected catalog name is `JS_GS_SUPER24.swf`, but the binary is absent |
| Historical standalone Flash | **NOT TESTED** | No SWF and no standalone player installed |
| Ruffle | **NOT TESTED** | No SWF and no Ruffle installation available |

No unknown external domain was contacted.

### Backend dependency and endpoints

Classification: **UNKNOWN**. The source could not be inspected/published sufficiently to distinguish self-contained, partial, or full dependency. No external endpoint was recoverable from the safe binary scan, but embedded frame/instance code remains opaque.

The next inspection must explicitly cover `LoadVars`, XML, `getURL`, `loadMovie`, `fscommand`, `LocalConnection`, `SharedObject`, sockets, URLs, PHP/ASP/CGI paths, initialization variables, credits/balance, score/results, and jackpots inside all frame, button, and movie-clip scripts.

### SQL relationships

- Game ID: 32
- Catalog display name: Super 24
- Expected SWF: `resources/games_flash/JS_GS_SUPER_24/JS_GS_SUPER24.swf`
- Expected base directory: `resources/games_flash/JS_GS_SUPER_24/`
- Stage: 640×480
- Status: enabled (`1`)
- Historical gameplay records: 24
- Dedicated game table: none
- Backend endpoint/protocol in SQL: none

### Blockers and next action

The client cannot play this game locally yet. The exact next step is to open the working copy in a disposable offline Windows VM with Adobe Animate or a compatible historical Flash Professional version. Before saving, record its original ActionScript version, Player target, stage/frame rate, external paths, and all frame/instance code. Then publish without behavior changes, capture compiler output, and test the resulting SWF first in an offline standalone player and then Ruffle. Do not build a mock backend until actual request/response calls are extracted.

Detailed notes are in `recovery_test/super-24/RECOVERY_NOTES.md`.

### Legacy environment continuation check

On 2026-08-25 the host and user application directories were checked for a usable offline legacy environment. No VirtualBox, VMware, Parallels, UTM, QEMU, VM definition, Flash Professional/Animate, standalone Flash Player, SWF compiler/decompiler, or Ruffle runtime was available. Consequently the recovery FLA could not be opened, published, or runtime-tested in this continuation.

The original and recovery-copy hashes were reverified as identical (`f3fb76108aa3230a983da8b6e122c010415734dfbae712afc664dbb2ad29e172`). Neither file was opened or modified, and no placeholder SWF was produced. Backend dependency remains **UNKNOWN**. Operationally, recovery is blocked by missing legacy tooling/VM access; this does not establish that the FLA itself is unrecoverable.
