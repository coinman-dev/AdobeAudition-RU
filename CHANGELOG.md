# Changelog

## 1.1.0 — 2026-12-02

Translation updated for Adobe Audition 2027 (27.0.0.67).

- About 200 strings added in Audition 2027 were translated in the style and terminology of the existing translation: effect descriptions in the Effects browser, the new UXP *Adobe Audition Portal* and *Audition Learn* panels, *Audio Leveling* (formerly *Volume Rider*), Content Credentials messages, script warning, beta features. On 27.0.0.67 the translation covers every interface string.
- Strings of Audition 2026 stay in the package, so 26.x keeps its full translation.
- `AuApplication.dll` 27.0.0.67: the patch location is found by the same byte pattern; the original and patched hashes are recorded in the tests.
- The tests use the newest installed Audition (2027, then 2026) when `-AuditionPath` is not given.
- README: builds that put Russian text into another language's folder (for example `dict\de_DE`) are left untouched; the script adds a separate `ru_RU`.
- The script is unchanged.

## 1.0.0 — 2026-09-23

First stable release. The script and the translation are the same as in 0.1.3-beta. Install, language switch, removal and the menu in the Audition folder were verified on a real Audition 26.5 installation, including the one-line install (`irm | iex`) with Avast running.

## 0.1.3-beta — 2026-09-23

- Installation puts the Russian language menu into the Audition folder: `AdobeAudition-RU\AdobeAudition-RU.cmd` and a copy of `Install-AuditionRU.ps1`. Double-click it later to switch the language, update or remove the Russian language, without downloading the script again. The copy configures the Audition in whose folder it is. Both files are recorded in `state.json` and removed with the Russian language.
- The copy is taken from the running script itself, also when it runs via `irm | iex` without a file.
- If the administrator window closes right away, the first window now waits for a key so that the antivirus note can be read.
- The translation is unchanged.

## 0.1.2-beta — 2026-09-23

- Fixed: Avast blocked `powershell.exe` as `IDP.HELU.PSE91` (*detected in the command line*) when the script restarted itself with administrator rights. The restart used `-EncodedCommand`, which antivirus heuristics treat as a sign of malware. The script now restarts with a plain `-File <script> <parameters>` command.
- If the administrator window closes right away with an error, the first window says that an antivirus may have blocked it and suggests running the command in PowerShell opened as administrator.
- README: new *Antivirus* section.
- The tests start Windows PowerShell with the restart command and check that every parameter arrives unchanged.
- The translation is unchanged.

## 0.1.1-beta — 2026-09-23

- Fixed: `irm … | iex` failed in Windows PowerShell 5.1 with *Unexpected token* and *Unexpected attribute 'CmdletBinding'*. PowerShell reads a file downloaded from GitHub Releases as Latin-1 (5.1) or UTF-8 (7.4) and does not skip the UTF-8 BOM, so the script header was no longer a comment. The release now ships a plain ASCII copy of `Install-AuditionRU.ps1`: text in other alphabets is written as character codes. The copy works with `irm | iex` and as a downloaded file in Windows PowerShell 5.1 and PowerShell 7.
- `tools\New-Release.ps1` builds this copy and checks that its code and strings match the source. The tests run the copy the way `irm | iex` does and check the Russian messages.
- The translation is unchanged.

## 0.1.0-beta — 2026-09-23

First public beta. Translation made for Adobe Audition 26.5.0.82, works with 2026 (26.0) and later. Install, language switch and full restore were verified on a real Audition 26.5 installation; 1.0.0 follows after a clean-install check.

- `Install-AuditionRU.ps1`: install, switch the interface language, restore, status; RU/EN messages; self-elevation; works via `irm | iex`.
- Real `ru_RU` language: dictionaries `dict\ru_RU`, help `HelpCfg\ru_RU`, `installedLanguages` in `AMT\application.xml`.
- `AuApplication.dll`: 2-byte patch of the built-in language list in `app::SetLocalePref`, found by export and byte pattern; original kept in `AdobeAudition-RU\backup`.
- Dictionaries are built for the installed version: missing strings fall back to English, coverage is reported; strings that exist only in the code (*Sign In…*, *Manage My Account…*) are translated too.
- Downloads from GitHub Releases with SHA256 verification of the package and every file; verified cache in `%TEMP%\AdobeAudition-RU`; offline fallback.
- Nothing is deleted: replaced files go to `AdobeAudition-RU\backup` and are restored on removal. Files that are still in use (for example a DLL held by a hung Audition process) are replaced by renaming and cleaned up on the next run.
- Translation: about 5,000 new strings; the 2023 community translation fully reviewed (about 3,750 corrections); consistent menu, panel and command names; unique menu mnemonics.
- Optional Learn panel translation (`-LearnPanel`); enables CEP `PlayerDebugMode`, without which Adobe rejects the modified signed panel.
