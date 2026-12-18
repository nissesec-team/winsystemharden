# WinSystemHarden (Free)

Free Windows hardening tool with one-click rollback. Windows 10 / 11.

WinSystemHarden applies 34 hardening rules drawn from public baselines such as the CIS Benchmarks and NSA guidance. It blocks inbound traffic on high-risk ports, disables SMBv1 and other legacy protocols, turns off services you probably don't need, and switches on defenses Windows leaves off. If anything breaks, roll it back by batch.

## ✨ Key Features

- **34 hardening rules** across Network (11), Service (6), System (8) and Account (9).
- **Three plans**: Standard (24 rules), Deep (all 34), Custom (pick your own).
- **One-click hardening**: apply every selected rule in a single run.
- **Rollback by batch**: revert a batch and everything applied after it.
- **Interrupted runs are recoverable**: if the app closes, crashes, or the machine reboots mid-batch, the next launch detects it and lets you resume or roll back.
- **No permission changes.** V1.5 does not touch file or registry ACLs at all.
- **No account, no telemetry.** The only network call is the manual Check Update button, which fetches a version string.
- **Free, no license key.**

Ten of the 34 rules are Deep-plan only and are marked in orange in the UI. Two of them, NTLMv2 and SMB client signing, can cut off older devices that authenticate over SMB. Read the label before enabling them.

## 📥 Download

Get the latest build from the [Releases](https://github.com/nissesec-team/winsystemharden/releases/latest) page.

The installer is a standard Windows wizard. There is no silent install, so you can see exactly what gets changed before it runs.

Requirements: Windows 10 or 11. .NET Framework 4.8 ships with both, nothing else to install.

## ⬆️ Upgrading from V1.4

Install V1.5 over the old version. Settings and history stay in `%ProgramData%\WinSystemHarden`.

V1.4 applied four file-permission rules that V1.5 removed. If any of them are still in place on your machine, V1.5 reverts them on first launch. Routine repairs are written to the log; anything that could not be repaired is reported once in a dialog, with the commands to run by hand. Launch the app once after installing and that step is done.

## 🔐 Security

Every release lists the SHA-256 of its installer on the [release page](https://github.com/nissesec-team/winsystemharden/releases/latest). If the hash you compute doesn't match the value shown there, don't run the file.

```powershell
Get-FileHash .\WinSystemHarden_Setup_V1.5.exe -Algorithm SHA256


## ⚖️ License & Source

Proprietary, free to use. The source code is not public.

The files GitHub shows under "Source code" in Releases are default repository snapshots containing only this README. The application itself is distributed as an executable.

© 2026 Nisse-Sec Team. All rights reserved.
