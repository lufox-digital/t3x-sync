<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Netresearch DTT GmbH -->
# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases before the switch keep their original format below.

## [Unreleased]

## [2.0.1] - 2026-12-09

### Changed

- References to reusable workflows, container images, Renovate presets and the GitHub API name the renamed organisation `lufox-digital`.

- The extension icon is a blue Lufox tile `#2563EB` instead of a teal one. The module group icon, which nr_textdb shares, shows the white Lufox head on the blue tile, titled "Lufox Digital GmbH", instead of the Netresearch logo.

- The backend module group that nr_sync shares with nr_textdb 3.x is labelled "Lufox" instead of "Netresearch". Its identifier `netresearch_module` and the module paths stay unchanged, so group permissions and bookmarks keep working. TYPO3 13.4 keeps the group definition of the extension that loads last, so an installation with nr_textdb 3.0.0 can still show "Netresearch" until it runs an nr_textdb release that carries the new label.

- The `@author` and `@see` lines in the file headers of the unit tests name `lufox.de`.

- `scripts/verify-harness.sh` is re-synced with `verify-harness.sh` from agent-harness-skill v1.11.2. The CaptainHook check reads `composer.json` as JSON and counts a permitted `captainhook/hook-installer` unless `composer.lock` or the installed-package list lacks it, the platform comes from `PLATFORM`, then from the CI variables (`GITHUB_ACTIONS`, `GITLAB_CI`), then from the origin remote's host, then from the CI configuration in the repository, and is GitHub when none of these names one, and the shipped-checkpoint check finds the runner in GitLab `include: local` files and `.gitea/workflows` but not in comments.

- `scripts/verify-harness.sh` is re-synced with the agent-harness skill's current `verify-harness.sh`. Level 3 now also reports a missing `.harness/checkpoints.yml` (a warning, or a failure when a CI job runs `run-shipped-checkpoints`) and counts an enabled `captainhook/hook-installer` plugin as git-hook auto-setup.

- `Resources/AGENTS.md` states that the non-English XLIFF files are edited by hand in this repository, with English as the source, instead of saying they come from Crowdin and must not be edited by hand. The README no longer shows the Crowdin badge, and the repository no longer sends push and pull request events to Crowdin.

- `ext_emconf.php` names the company Lufox Digital GmbH in `author_company` and gives the authors' `lufox.de` addresses in `author_email`; `composer.json` lists the individual authors Sebastian Mendel and Rico Sonntag with `lufox.de` email addresses and `https://www.lufox.de/` as homepage. Before, `ext_emconf.php` named Netresearch DTT GmbH, and both files used `netresearch.de` addresses.

- The extension title is "Content Synchronization": `ext_emconf.php` names it as `title` instead of "Netresearch - TYPO3 synchronization", and the `composer.json` description, from which TER and TYPO3 v14 take the name, starts with "Content Synchronization - ". The description in both files reads "Backend module that synchronizes content from a production system to one or more target systems."

### Fixed

- The sync module lock message is empty when the extension configuration sets no `syncModuleLockedMessage`, instead of failing with a TypeError.

- A sync without URLs finishes without writing a URL file, instead of stopping with "count(): Argument #1 must be of type Countable|array, null given".

- `FlashMessageTrait::addMessage()` accepts an integer severity, as its signature says, instead of failing with a TypeError; an integer that is no severity raises a ValueError.

- `StorageService::getDefaultStorage()` throws a RuntimeException (code 1760900001) that names the cause when neither the configured storage nor TYPO3's default storage exists, instead of failing with a TypeError.

- The clear-cache service and the sync import scheduler task log through a NullLogger when they have no logger (created outside the DI container, or a task restored from the scheduler), instead of stopping with "Call to a member function debug() on null".

- The additional fields of the sync import scheduler task store `''` for a path field missing from the submitted form, instead of failing with a TypeError.

- `TranslateViewHelper` substitutes only integer and string values of `data`. The placeholder of a value of another type stays in the label, instead of becoming "Array" with an "Array to string conversion" warning.

- The sync modules check the types of request and module data: an `id` parameter that is an array selects page 0 instead of page 1, a `target` that is no string is converted like a cast when it is a scalar and becomes `''` otherwise, instead of ending in a TypeError, module data entries that are no strings are ignored for the table list, the clear-cache entries and the dump file, and `ModifyMenuItemsEvent` receives only `MenuItem` objects.

- A page that was deleted after it was put on the sync list is left out of the sync, instead of stopping the sync with a TypeError.

- Removing an entry from the sync list without a `delete` entry, or for an area the list does not hold, changes nothing, instead of failing with a TypeError or a warning.

- The sync list keeps only scalar values with string keys per entry; nested arrays from the session or the form are no longer stored.

- A TCA control field whose value is no string is ignored, so no DELETE condition is built for it, instead of failing with a TypeError. A `tstamp` control field that is no string makes the table count as one without a timestamp field.

- A `lock` request for a target system the area does not know changes nothing, instead of stopping the request with a TypeError.

- Mistyped values in the area configuration are normalised instead of ending in a TypeError: `name` and `description` are converted like a cast (`'5'` for `5`) and become `''` for a value that is no scalar, `id` becomes an integer (`0` for a value that is no scalar), `doctype` and `not_doctype` keep only integers and numeric strings (a `not_doctype` string excludes no doktype), `files_to_sync` keeps only strings, a list value that is no array gives an empty list, `system` entries that are no array are skipped, and a system without `name`, `directory` or `url-path` gets `''` for them.

- The dump writes a NULL column value as SQL `NULL`, instead of stopping with a TypeError.

- A TCA `foreign_table` or `MM` value that is no string is ignored when the dump collects reference tables, instead of stopping the dump with "Illegal offset type" (an array) or adding a bogus reference table (an integer).

- In the dump step, an `Error` that is not an `Exception` now propagates instead of being swallowed, and the step no longer returns from a `finally` block, which PHP 8.6 deprecates. A missing dump file is handled as before.

# 2.0.0

## BREAKING

- 24dfd1c Requires TYPO3 13.4; TYPO3 12.4 is no longer supported
- 05b3aed Dumps that contain `be_users`, `fe_users` or `tx_scheduler_task` are written only to a file storage that is not public; set the extension setting `storageUid` to such a storage to keep using the backend users and scheduler modules
- ba96643 The FTP notification uses FTP over TLS; set `'tls' => false` in the `notify` array of the area configuration for a server without TLS
- 3c0f4e7 The frontend endpoint `?nr-sync-clear-cache` clears caches only for a logged-in backend administrator and answers every other request with 403

## FEATURE

- 05b3aed Extension setting `storageUid` selects the file storage for dump files and URL lists
- 6e64c47 PSR-14 events `BeforeSyncEvent`, `AfterSyncEvent`, `ModifyMenuItemsEvent`, `ModifyTableListEvent`
- 991e17b Translations for 30 languages, XLIFF 1.2

## BUGFIX

- 12180df, 04ad51d Only administrators lock and unlock target systems
- 6a0f4e0 A submitted sync form starts no sync while the sync module is locked
- fa885ca, da34fbe `mysqldump` and `mysql` read the database credentials from a temporary option file instead of the command line
- cd07020, 4490a4b The clear-cache endpoint follows TYPO3's frontend backend-user checks (MFA, `IPmaskList`, `lockSSL`, `adminOnly`) and accepts no login form fields
- ba96643 The FTP notification deletes its temporary trigger file
- db74456 Close 3 SAST findings at the source

## MISC

- 7155b30 The release workflow runs on unprefixed version tags
- Internal ticket keys removed from this changelog; unused `gitlab-domains` setting and `scripts/clean-lock.sh` removed
- CI moved to the shared TYPO3 extension workflows, dependency updates through Renovate, AGENTS.md and security assurance documentation

## Contributors

- Sebastian Mendel

# 1.0.7

## MISC

- a121608 Update dev tools
- e7734b1 DOC: remove hint about alpha state

## Contributors

- Rico Sonntag
- Sebastian Mendel

# 1.0.6

## MISC

- 4e39dac Fix extension configuration settings type
- fd334ef Fix phpstan-baseline command

## Contributors

- Rico Sonntag

# 1.0.5

## MISC

- fe4ae4a Update ext_emconf.php

## Contributors

- Rico Sonntag

# 1.0.4

## MISC

- 580d25c Fix extension configuration
- dcbc477 Update README and CI configuration

## Contributors

- Rico Sonntag

# 1.0.3

## MISC

- ab61081 Add CI test for PHP 81
- d5fe51a Apply php-cs-fixer rules
- 89d9bd0 Remove usage of vhs viewhelpers, fix various phpstan issues
- 06d2693 Use fully qualified reference of methods
- e99a415 Add a default area configuration to prevent exception on freshly installed versions
- 8305a10 Fix PHP 8.1 issues with already implemented PHP 8.2 features
- 6790e64 Add missing php ftp-extension dependency
- 2d56fde Add missing php zlib-extension dependency

## Contributors

- Rico Sonntag

# 1.0.2

## MISC

- 603bb10 Reorder modules to prevent that the first module loaded is a modules which only admins can access. This will lead to the beaviour that a user which is not an admin cant access the sync module at all even if he has permissons to it.

## Contributors

- Axel Seemann

# 1.0.1

## MISC

- 1b76223 Update rector configuration
- 9379f80 Update phpstan configuration

## Contributors

- Rico Sonntag

# 1.0.0

## MISC

- 6ff986f Apply codestyle fixes.
- 4297c0a Overtake encoding header fix to prevent problems with encoding in several cases.
- 453b005 Fixed the generation of sql files by consistently quoting all the identifiers. Also fix querys for ddeleting references to not delete references which should not be touched.
- 95db816 Fix TYPO3-issue #103388, set custom btn class
- 7acc978 Apply phpstan, rector, cgl rules
- 9b5c1a2 Add SyncImport scheduler task
- 3e56327 Add minor adjustments
- 990e973 Add event/eventlistener to trigger FAL sync
- c5a38c6 Rework extension
- 6cdcea0 Fix deprecated ViewInterface
- 9132a6d Fix backend module registration
- 85cc125 Update modules
- 20eed6c Remove obsolete AbstractService usage
- 6a9e5f5 Remove ObjectManger usage
- 1e71727 Update backend URI viewhelper
- 7c36359 TYPO3 v12 adjustments
- eaeff27 Require TYPO3 v12

## Contributors

- Axel Seemann
- Rico Sonntag

# 0.11.4

## MISC

- 26f8335 add sys_file as table which should synced with INSERT INTO REPLACE - avoid PRIMARY KEY 1 exists error message during sync, if some other files has been index in sys_file already

## Contributors

- Tobias.Hein

# 0.11.3

## MISC

- 553f107 Refactor empty check
- 0a7505d Skip insert mm delete lines for sys_file_references due to the table has a deleted marker ans do it's not neccessary anymore.
- 86e7927 Rework sync modules
- 084f737 Search only content elements which list_types begins with news. So we ensure only pages with news plugins are found.
- 4852c69 Fix .gitlab-ci.yml

## Contributors

- Axel Seemann
- Rico Sonntag
- Thomas Schöne

# 0.11.2

## MISC

- 62954ca Exclude zip archive from versioning
- 6fd2cfd Fix README
- 9c6a3ac Convert readme to markdown.
- 554f584 Use correct nr-sync backend mobule icon

## Contributors

- Axel Seemann
- Sebastian Koschel

# 0.11.1

## MISC

- a5478a3 Update readme.
- 71f6e25 Rename readme from .md to .rst

## Contributors

- Axel Seemann

# 0.11.0

## MISC

- 1eeb437 Create syncs for pages which contains news plugins.
- 7b351bb Remove sys_file_storage from fal sync. Due to we want to manage this for each environent separately.
- 4f54382 change accesslevel for textDB sync from 100 (admins only) to 50 - make it possible for non admins to sync textdb stuff
- 341ee67 Remove restrictions for determing page translations. So also disabled pages could be synced if necessary.
- 138e16d Make sync of redirects possible.
- 4b412e4 Add some common syncs
- f3cd98a Do not use deprecated methods
- a9e94c7 Determine Translations of a page on sync.,
- 3bf2628 rename signaling ftp user
- 16d9e58 Fix clearcache url.
- 54b9af0 Added missing extension-key in composer.json
- 1ee17a8 Updated logo
- 4b96d8e fix return type for getFunctionObject in Classes/Controller/SyncModuleController.php - avoid fatal error
- ad644b8 Fixed small bug with backend user
- 5b24577 More code cleanup, removed obsolete/duplicate methods, changed method visiblities, added use statements
- 067dd85 Removed obsolete sync entries
- b6658a9 Cleanup
- 07dc594 Cleanup
- 9853032 Refactored eID script to middleware
- aef15a8 Refactored CLI command
- 6c19335 More refactoring
- 24c7bc1 Moved HTML to templates
- e23abcc Refactoring
- e716bd0 Updated composer.json
- 7344186 Update .gitlab-ci.yml
- 811a5ac Update .gitlab-ci.yml
- 988e997 Update .gitlab-ci.yml
- 2103b34 .gitlab-ci.yml hinzufügen
- e007bbf use typo3 querybuilder instead of global db
- a77b07a add hook for content sync
- 56e748a add menu hook
- 621c72c add menu hook
- 28d6060 Version: 0.10.2
- afb6fa9 change notification target host.
- df6f088 Version: 0.10.1
- 5ba24cb Change process how to create clear Cache files
- d94d8d7 Version: 0.9.1
- 8b8eed2 Implement QueryBuilder method to return QueryBuilder without restrictions from enablefields in TCA.
- 9d4bff2 add service registration and eID call for clearcache service - make it possible to clear caches via URL curl in TYPO3 v8
- 7b5ee16 fix recursive single pages with content sync
- 4796692 refactor module functions into classes
- e734c9a add option to hide sync targets from stats and tools - hide never emptied archive sync target
- 731837f set proper file permission - allows deleting files by external sync job
- 6ee3327 fix context check
- 37397f6 fix sync button beeing disabled in wrong case
- 60ef365 tweak sync target lock button naming
- 52c70b1 tweak sync target stats display - reduce message box count
- 1335128 die not exit sync stats if one sync target system has no files - fixes not all sync target stats are displayed if one has no waiting files
- ecb1535 drop dead/superfluous code
- 76cf0da some translations
- 9e40ddb configure signal file behaviour by TYPO3_CONTEXT
- cf1fd25 set proper file permission - allows deleting files by external sync job
- f52e9db use real existing file as signal file source
- ca33530 be more verbose on FTP errors (signal files)
- af9610e confgiure and enable signal file targets
- 33be6a7 continue refactoring
- 2aecbab continue refactoring
- 3d7738e continue refactoring
- a6661ec continue refactoring
- 7a75cda Initial commit

## Contributors

- Axel Kummer
- Axel Seemann
- Rico Sonntag
- Sebastian Mendel
- Thomas Schöne
- Tobias.Hein

