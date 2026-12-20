# WinSystemHarden (Free)

Free Windows hardening tool with one-click rollback.

WinSystemHarden applies 34 hardening rules drawn from public baselines such as the CIS Benchmarks and NSA guidance. It blocks inbound traffic on high-risk ports, turns off services you probably don't need, and switches on defenses Windows leaves off. If anything breaks, roll it back by batch.

## ✨ Key Features

- **34 hardening rules** across Network (11), Service (6), System (8) and Account (9).
- **Three plans**: Standard (20 rules), Deep (all 34), Custom (pick your own).
- **One-click hardening**: apply every selected rule in a single run.
- **Rollback by batch**: revert a batch and everything applied after it.
- **Interrupted runs are recoverable**: if the app closes, crashes, or the machine reboots mid-batch, the next launch detects it and lets you resume or roll back.
- **Proxy check at startup**: on a domain-joined machine, or one with a proxy or WPAD configured, the plan bar warns you before anything is applied.
- **No permission changes.** This build does not touch file or registry ACLs at all.
- **No account, no telemetry.** The only network call is the manual Check Update button, which fetches a version string.
- **Free, no license key.**

Fourteen of the 34 rules are Deep-plan only and are marked in orange in the UI. They are the ones that can break older equipment or cut off access: SMBv1, Windows Script Host, administrative shares, WPAD auto-proxy discovery, NetBIOS, and NTLMv2 or SMB signing against older file servers. Read the label before enabling them.

## 📥 Download

Get the latest build, V1.5.2, from the [Releases](https://github.com/nissesec-team/winsystemharden/releases/latest) page.

The installer is a standard Windows wizard. There is no silent install, so you can see exactly what gets changed before it runs.

Requirements: Windows 10 or 11. .NET Framework 4.8 ships with both, nothing else to install.

## ⬆️ Upgrading

**From V1.5.1.** Install over the top. Settings and history in `%ProgramData%\WinSystemHarden` are untouched. Machines that already ran the old Standard plan keep what they have; the new plan only changes what a fresh run applies.

**From V1.5.** Uninstall V1.5 first, then install the current build. The installer separates 32-bit and 64-bit now, so it goes to `Program Files` while V1.5 went to `Program Files (x86)`. Installing over the old copy would keep the old location.

**From V1.4.** Install over the old version. Settings and history stay in `%ProgramData%\WinSystemHarden`, and that does not change when you uninstall or upgrade.

V1.4 applied four file-permission rules that later builds removed. If any of them are still in place on your machine, the app reverts them on first launch. Routine repairs are written to the log; anything that could not be repaired is reported once in a dialog, with the commands to run by hand. Launch the app once after installing and that step is done.

## 🔐 Security

Every release lists the SHA-256 of its installer on the [release page](https://github.com/nissesec-team/winsystemharden/releases/latest). If the hash you compute doesn't match the value shown there, don't run the file.

```powershell
Get-FileHash .\WinSystemHarden_Setup_V1.5.2.exe -Algorithm SHA256
```

For V1.5.2 it should read:

```
B552C2B24F904631B79F8C16AD6897728B8817B4FA5EC58712BE05E8729C610D
```

## ⚖️ License & Source

Proprietary, free to use. The source code is not public.

The files GitHub shows under "Source code" in Releases are default repository snapshots containing only this README. The application itself is distributed as an executable.

© 2026 Nisse-Sec Team. All rights reserved.
